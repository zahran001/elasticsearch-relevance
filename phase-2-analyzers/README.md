# Phase 2 — Analyzers (the heart)

**Intuition locked in:** text is transformed into terms at index time *and* query time, by the
**same** analyzer. Relevance is what happens when those two transformations meet. When they meet
cleanly, search works; when they diverge, you get the silent "why didn't this match?" failure.
This is the load-bearing concept of the whole platform — Phases 3–6 all sit on top of it.

See [`requests.http`](requests.http).

## The model: an analyzer is a three-stage pipeline (always this order)

**character filters → tokenizer → token filters**

- **Character filters** act on the raw string *before* tokenization (strip HTML, swap characters). Often none.
- **Tokenizer** — the one **mandatory** stage. Splits the stream into tokens. `standard` splits on
  word boundaries and drops most punctuation.
- **Token filters** transform the token stream *after* splitting — lowercase, stem, drop stop words,
  inject synonyms. Most of the interesting behavior lives here.

The same analyzer runs at index time and query time. If `"Running Fast"` indexes as `[run, fast]`,
then the query `"RUNNING"` must pass through the same pipeline to become `[run]` — and *that's* what
matches. **Index/query symmetry is the whole game.**

## What I did — and the predictions

The discipline that makes this stick: **predict the token stream before running `_analyze`.**

| Input | Analyzer | Predicted tokens |
|-------|----------|------------------|
| "The Cheetahs are Running Fast!" | `standard` | `[the, cheetahs, are, running, fast]` — lowercased, **not** stemmed |
| "The Cheetahs are Running Fast!" | `english` | `[cheetah, run, fast]` — stemmed + stop words `the`/`are` dropped |
| "The Quick Brown Foxes were Jumping" | `english` | `[quick, brown, fox, jump]` |

`standard` matches words literally (lowercased); `english` matches *meanings* — "running", "ran",
"runs" all collapse to `run`, so searching any of them finds documents containing any other.

### Custom analyzer

Built `my_analyzer` = `standard` tokenizer + `[lowercase, my_stops, my_synonyms]`. On "The fast car":
stop filter drops "the", synonym filter expands `fast → {fast, quick, rapid}` and
`car → {car, automobile}`.

Two details that matter:

- **Filter order is pipeline order.** `lowercase` must come **before** the stop filter — otherwise a
  lowercase-only stop list won't catch `"The"`. Order is semantics, not decoration.
- **Synonyms occupy the *same position* as the word they expand** (they're alternatives at that spot,
  not new words after it). That positional detail matters for phrase queries later.

## The deliberate break: the silent no-match

Set up an asymmetry on purpose — index a field with the plain `standard` analyzer (no synonyms) at
**both** index and query time, store a doc containing `"automobile"`, then search for `"car"`:

```
GET /mismatch-lab/_search   →   { "match": { "text": "car" } }   →   ZERO hits, no error
```

The doc says "automobile", the query says "car", and because no synonym knowledge was applied to the
field, the two never became the same term. The synonym definition *existed* in another analyzer — it
was just never applied to this field. **Silent, errorless, zero hits.**

The fix (`mismatch-lab-fixed`): apply a synonym analyzer (`[lowercase, syn_filter]` with
`car, automobile`) to the field, so both collapse to shared terms. Same docs, same query — now it
matches. The *only* difference is whether index-time and query-time analysis produced overlapping terms.

> Advanced lever to remember: synonyms are often applied only at **query** time via `search_analyzer`,
> so you can edit the synonym list without reindexing — costs a little query speed, saves a reindex.

## Self-check (passed)

> Before running `_analyze`, I can predict the output token stream for a given analyzer + input. And
> I can diagnose a no-match-that-should-have-matched as an analyzer problem.

Diagnosis reflex — *"I searched for a word that's definitely in a document and got nothing back"*:
the word in the doc and the word in the query probably didn't analyze to the same term. Check whether
index-time and query-time analysis produce overlapping tokens (mismatched analyzer, an unexpected stop
word, or stemming divergence).

### Reference: default English stop words (`stop` token filter)

`a, an, and, are, as, at, be, but, by, for, if, in, into, is, it, no, not, of, on, or, such, that,
the, their, then, there, these, they, this, to, was, will, with`
