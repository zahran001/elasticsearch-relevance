# Phase 0 — Cluster up & first contact

**Intuition locked in:** Elasticsearch is a REST API over Lucene; everything is an HTTP call
against an index. Kibana Dev Tools is your REPL.

## What I did

1. Brought up single-node ES 9.4 + Kibana via Docker Compose (see [`docker-compose.yml`](../docker-compose.yml)).
2. Indexed four documents by hand into an auto-created `scratch` index (dynamic mapping — ES guesses the types).
3. Ran a `match` query on `body` for `"speed"` and read the response shape: `hits.total.value`,
   `hits.max_score`, and per-document `hits.hits[]._score`.

See [`requests.http`](requests.http).

## The takeaway: a BM25 tie means every scoring input was equal

Searching `body` for `"speed"` returned three docs, and the scores split in a way worth sitting with:

| Doc | Body | `_score` |
|-----|------|----------|
| 3 | "High **speed** rail built for both **speed** and comfort" | `0.473772` |
| 1 | "The cheetah of the road, built for **speed**" | `0.35667494` |
| 4 | "High **speed** MRT gets you there much faster" | `0.35667494` |

BM25 has three forces, and all three are visible here:

- **IDF (inverse document frequency)** — rarer terms count for more. `"speed"` has the same IDF in
  every calculation (it's a property of the term across the index, not of one doc), so it **cancels
  out** and can't separate these three.
- **Term frequency** — doc 3 contains `"speed"` *twice* → it pulls ahead to `0.47`. More occurrences
  = higher score, with diminishing returns.
- **Field-length normalization** — a match in a *shorter* field counts more. Docs 1 and 4 each have
  one `"speed"` and the **same body length (8 tokens)**, so this lever is flat between them.

Same TF, same IDF, same field length → **bit-for-bit identical score**. The tie isn't a rounding
artifact; the engine genuinely had nothing to distinguish them by.

> Experiment to make field-length norm permanent: reindex doc 4 with a shorter body
> (e.g. just `"High speed MRT"`) and watch it jump *above* doc 1 on identical term frequency.

The above is reconstructed from the BM25 model, not the engine's actual arithmetic — `_explain`
(Phase 3) shows the real per-factor numbers.

## A catch worth knowing: document IDs decide insert-vs-overwrite

ES does **not** dedupe by content — only by `_id`:

- `PUT /index/_doc/1` twice → **one** document (the second overwrites the first).
- `POST /index/_doc` twice (auto-generated IDs) → **two** documents with identical content.

Think of `_id` as a primary key: same `_id` = UPDATE, different `_id` = INSERT. For idempotent
ingestion, use a deterministic ID (e.g. hash the content).

## Self-check (passed)

> I can index a doc and search it without copy-pasting, and I can point to where the score lives
> in the response — and explain why two matching docs score differently.
