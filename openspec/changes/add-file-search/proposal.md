## Why

The brief names filename search as extra credit, to be attempted only if time remains: finding a file by name anywhere in the Data Room. It is worth having — a 100,000-file room is unnavigable by clicking. This change is explicitly optional and may be dropped without affecting the MVP.

## What Changes

- Add filename search across a Data Room, scoped to what the caller may actually read, so search can never become a way to discover files a share does not cover.
- Search from a folder as well as from the room root, restricting results to that subtree.
- Add filtering by type and a sort choice, with results paginated on the same cursor envelope as every other list.
- Add a search entry point in the app shell with debounced input, result rows showing each file's containing folder, a path to navigate there, empty and error states, and no results leaking into a shared view beyond its subtree.
- Add a trigram index so filename matching stays an index lookup rather than a scan at six figures of rows.
- Assemble the final README: design decisions, ERD, the three "How it scales" answers, setup instructions, hosted URLs and the note on where AI was used.

## Capabilities

### New Capabilities

- `file-search`: permission-scoped filename search and filtering across a Data Room or a subtree.

### Modified Capabilities

None. Search reads existing nodes through the existing access resolver, and alters no behaviour another capability describes.

## Impact

- A trigram index and the `pg_trgm` extension on the database.
- Search must call the same access resolver as every other read — a search endpoint that queries by name without it would undo the sharing model.
- This change carries the README assembly and the final deployment verification, so it should be archived last even if its feature is cut.
