# Phase 1 — Mapping deliberately

**Intuition locked in:** the mapping is the schema that decides what's searchable and *how*.
`text` is analyzed (full-text); `keyword` is exact (filter / sort / aggregate). You almost always
want both on the same field via **multi-fields**. What you declare upfront governs everything
downstream — because you **can't change a field's type after indexing without a full reindex**.

Worked corpus: Stack Overflow–style posts (title/body split + metadata that becomes boost signals later).

See [`requests.http`](requests.http).

## The mapping, and why each choice is what it is

```
PUT /posts   →   "dynamic": "strict"
  title       text  + title.keyword (keyword, ignore_above: 256)
  body        text  (no keyword — never sorted/exact-matched)
  tags        keyword
  score       integer
  view_count  integer
  created_at  date
```

- **`dynamic: "strict"`** — the deliberate opposite of Phase 0's guessing. Three settings exist:
  `true` (ES adds unseen fields — the default), `false` (ES stores but won't index/search them), and
  `strict` (ES **rejects** any document with an undeclared field). `strict` turns the silent trap
  into a loud error.
- **`title` = `text` + `keyword` multi-field** — `text` gets analyzed so "fast cars" matches
  "Fast Car"; the analyzed form is useless for sorting/exact-match, so `title.keyword` keeps the
  untouched original. One field, two representations: `title` (full-text) vs `title.keyword` (exact).
  `ignore_above: 256` = don't make keywords out of essay-length strings.
- **`body` = `text` only** — deliberately no keyword. You never sort or exact-match a multi-paragraph
  body, so a keyword version would just waste space. The asymmetry with `title` *is* the lesson: add
  multi-fields where you'll actually use them, not reflexively.
- **`tags` = `keyword`** — tags are exact tokens you filter by, not full-text search. As `text` the
  `english` analyzer might stem `parsing` → `parse` and break exact filters. *The single most common
  real-world mapping decision: do I match this exactly, or search within it?*
- **`score` / `view_count` = `integer`, `created_at` = `date`** — typed for range filters now and
  `function_score` boost signals in Phase 5. Dynamically mapped from number-looking strings, you'd
  lose range math.

## The deliberate break: you can't relabel a mapping

Trying to change `tags` from `keyword` to `text` after indexing → ES **rejects** it.

The reason is physical, not arbitrary. The mapping is not a passive label; it's the **active
instruction manual** used to build the inverted index on disk. When the docs were indexed, `tags`
was already written as verbatim, unanalyzed keyword terms. Changing to `text` would require those
terms to have been tokenized — but the data on disk already isn't. To change a type you must
**reindex into a new index with the corrected mapping**.

> That's why production teams put an **alias** in front of every index from day one — build the
> corrected index behind the scenes and swing the alias over with zero downtime.

Contrast with PostgreSQL, where `ALTER TABLE` can cast a column in place. ES can't retroactively
rebuild an immutable on-disk structure.

## The spec/data split

- **Letting ES guess (dynamic mapping):** convenient for prototyping, but it creates structures you
  may never use (e.g. a `text`+`keyword` pair for every string) — wasting disk and performance.
- **Declaring with intent (`dynamic: strict`):** you take control of the physical layout and
  guarantee predictable search behavior before a single byte hits the engine.

Treating Elasticsearch like a schema-less NoSQL store will inevitably break your search experience.

## Self-check (passed)

> Given a field and a use case (search it? sort on it? filter on it? facet on it?), I can say whether
> it should be `text`, `keyword`, or both — and explain why dynamic mapping is a trap for serious work.

Worked example — an `author` field you want to **full-text search** ("posts by anyone named Smith")
*and* **aggregate exactly** ("count posts per exact author") → `text` with a `keyword` multi-field.
