## Context

Everything the brief requires is built. This change adds the feature it names as extra credit, under an explicit instruction to time-box it. Search attaches to a structure that already exists — it filters `Node` — so it forces no remodel, and it can be dropped without leaving a hole.

One thing is not optional: search must obey the sharing model. A search endpoint that matches on name and forgets to resolve access would quietly undo the security boundary the previous change established, which is why the design below starts from the permission filter rather than from the matching.

## Goals / Non-Goals

**Goals:**

- Find a file by name in a large room, quickly, without ever returning something the caller cannot open.
- Additive: cutting the feature leaves the MVP exactly as it was.

**Non-Goals:**

- Full-text search of PDF contents. That needs extraction, a job queue and a tsvector pipeline — a change of its own.
- Fuzzy or typo-tolerant matching, search ranking beyond a sensible order, or saved searches.

## Decisions

### Search is a permission filter with a name match bolted on

The query starts from what the caller may read, not from what matches:

- **Owner:** `dataRoomId = :room`.
- **Share recipient:** `path LIKE :shareRoot || '%'` — the shared subtree, expressed as the same prefix predicate used everywhere else.
- **Scoped search:** the same prefix predicate with the current folder's path.

The name predicate is then `ANDed` on. Because the access scope is always a path prefix, there is one shape of query for every caller type, and adding a new caller type cannot accidentally widen it.
_Alternative:_ match first and filter results afterwards — needs an access check per row, breaks pagination (a page of 20 can shrink to 3 after filtering), and leaks existence through timing and result counts.

### Trigram index, not `LIKE '%q%'` on its own

`pg_trgm` with a GIN index on `lower(name)` makes infix matching an index lookup. Substring matching is what users expect — searching `q4` should find `2024-Q4-report.pdf` — and a plain leading-wildcard `LIKE` cannot use a btree, so at 100,000 rows it degrades into a scan.
_Alternatives:_ `tsvector` full-text search (excellent for prose, awkward for filenames, where `2024-Q4-report.pdf` tokenises badly); prefix-only matching on a btree (fast, and it fails the most common way people search); client-side filtering (only correct when the client already holds every row, which is exactly what pagination prevents).
_Caveat:_ trigram indexes want a query of at least three characters, which is why a minimum query length is specified rather than arbitrary.

### Search results carry their container, resolved within scope

Each result reports the folder containing it. For a recipient, that container is re-rooted at the share root — the same re-rooting the shared view already applies to breadcrumbs — so a result can never name a folder above the share.

## Risks / Trade-offs

- **Search is the easiest place to leak.** → The permission prefix is applied in the same repository method that runs the match; there is no code path that matches names without one. The Cypress suite searches as owner, recipient, stranger and anonymous, asserting on what is _absent_.
- **Trigram indexes are large and slow to write.** At MVP scale this is invisible; at millions of rows it costs on every insert. → Noted in the rule; the index is on `lower(name)` only, not on paths or content.
- **The feature is cuttable, and a half-built feature is worse than an absent one.** → It is one self-contained capability that no earlier change references, so dropping it removes a route and an index and nothing else.

## Migration Plan

Enable `pg_trgm` and create the GIN index on `lower(name)` — index creation on an existing table should be concurrent so it does not lock writes.

Rollback drops the index and the extension. No column or row is touched, so every existing read path is unaffected either way.

## Open Questions

- Should folders be searchable alongside files, or files only? Currently both, with a type filter — folders are cheap to include and useful to find.
- Should search be room-wide by default with a "search this folder" toggle, or scoped by default? Leaning room-wide by default, since scoped search is the narrower need.
