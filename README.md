# Elasticsearch Relevance Workbench

A hands-on playground for learning Elasticsearch relevance from the ground up.

**The capability being built:** look at any search result and explain *precisely* why it
ranked where it did — then fix it without breaking the others, and *prove* you didn't.

> 📚 **This is an active learning project.** I'm working through Elasticsearch deliberately,
> phase by phase, and investing real time in understanding *why* the engine behaves the way it
> does — not just collecting commands. The repo itself (structure, phase write-ups, and these
> docs) is maintained by **Claude**, working from my hands-on notes as I go.

Two threads run through every phase:

- **See** — can I observe what the engine is doing? (mappings, analyzers, scoring, `_explain`)
- **Measure** — can I tell whether a change actually made things better? (judgment harness, measured tuning)

## Running the stack

Single-node Elasticsearch 9.4 + Kibana via Docker Compose:

```bash
docker compose up -d
```

- Elasticsearch: http://localhost:9200
- Kibana (Dev Tools is the REPL): http://localhost:5601 (give it 30–90s to initialize)

Security is disabled — fine for local learning, never for production.

## How the phases are organized

Each `phase-*/` folder has:

- `README.md` — the intuition the phase locks in, plus the takeaways from doing it
- `requests.http` — every request, in [VS Code REST Client](https://marketplace.visualstudio.com/items?itemName=humao.rest-client)
  format. Run them straight from the editor, or strip the `{{host}}` prefix and paste into Kibana Dev Tools.

## Progress

| Phase | Thread | Core intuition | Status |
|-------|--------|----------------|--------|
| [0 — First contact](phase-0-first-contact/) | See | ES is a REST API over Lucene | ✅ Done |
| [1 — Mapping deliberately](phase-1-mapping/) | See | Mapping is the spec; `text` vs `keyword` | ✅ Done |
| [2 — Analyzers](phase-2-analyzers/) | See | Index/query symmetry; the silent no-match | ✅ Done |
| 3 — Query DSL & scoring | See | `match` vs `term`, filter vs query context, BM25 | ⬜ Next |
| 4 — Judgment harness | Measure | "Better" needs a number (precision@k, nDCG) | ⬜ |
| 5 — Measured tuning | Measure | One-variable-at-a-time against the harness | ⬜ |
| 6 — Lexical vs semantic | Both | `dense_vector` / kNN / hybrid, measured | ⬜ |
| 7 — Boundaries | — | When *not* to reach for Elasticsearch | ⬜ |

**The rule that keeps it honest:** don't advance a phase until its self-check passes.

> Learning notes and worked analysis live in the private Notion database; this repo captures the
> runnable artifacts and the distilled takeaways.
