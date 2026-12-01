## 1. Search — data layer

- [ ] 1.1 Enable `pg_trgm` and add the GIN index on `lower(name)`, created concurrently
- [ ] 1.2 Implement `searchNodes(scope, query, filters, cursor)` where `scope` is always a path prefix or a Data Room id, with the name predicate applied on top
- [ ] 1.3 Derive the scope from the caller: owner → Data Room, recipient → share root path, scoped search → current folder path
- [ ] 1.4 Enforce the minimum query length and return the container folder for each result
- [ ] 1.5 Confirm with `EXPLAIN` that the trigram index is used

## 2. Search — API

- [ ] 2.1 `GET /search` — query, optional folder scope, type filter, sort, cursor pagination
- [ ] 2.2 `GET /public/shares/:token/search` — the same, confined to the shared subtree
- [ ] 2.3 Re-root each result's container within the caller's scope so nothing above it is named
- [ ] 2.4 Return 404 or an empty result for a Data Room the caller cannot read

## 3. Search — interface

- [ ] 3.1 Add the search field to the app shell with debounced input and a visible clear action
- [ ] 3.2 Build the result list: name, type icon, containing folder, updated time, size
- [ ] 3.3 Add type filter and sort controls, reflected in the URL so a search is linkable
- [ ] 3.4 Navigate from a result to the file viewer or the folder contents
- [ ] 3.5 Add empty, loading, error and too-short-query states
- [ ] 3.6 Discard stale responses so a slow earlier request cannot overwrite newer results
- [ ] 3.7 Add search to the shared view, scoped to the share

## 4. Tests

- [ ] 4.1 Jest — search scope construction for owner, recipient and folder-scoped callers
- [ ] 4.2 Jest — minimum query length, case-insensitive infix matching, type filter and sort
- [ ] 4.3 Cypress API — search as owner, recipient, stranger and anonymous, asserting on absent results; scoped search; paging
- [ ] 4.4 Cypress component — search input debounce and result rows
- [ ] 4.5 Cypress e2e — search across a room and open a result

## 5. README and final delivery

- [x] 5.1 Write the design decisions section, drawing on the change design documents
- [x] 5.2 Publish the ERD covering User, RefreshToken, DataRoom, Node, Share and ShareGrant
- [x] 5.3 Write the three "How it scales" answers: subtree size and count, one room with 100,000 files, and viewer/editor roles without remodelling
- [x] 5.4 Write setup instructions: prerequisites, install, environment variables, database migration, running both apps, running Jest and Cypress
- [x] 5.5 Write the note on where and how AI was used
- [x] 5.6 Record both hosted URLs and a short tour of what to try first
- [x] 5.7 State the deliberate cuts: no password reset, no email delivery of invitations, PDF only

## 6. Close out

- [ ] 6.1 Verify the deployed pair end to end: sign in, upload, share publicly, open the link signed out, revoke, search
- [ ] 6.2 Run `pnpm typecheck && pnpm lint && pnpm test && pnpm e2e` clean
- [ ] 6.3 Run `openspec validate --all --strict`
- [ ] 6.4 Archive the change and act on everything the docs-sync hook reports
- [ ] 6.5 Final documentation pass: confirm all three `CLAUDE.md` files, every rule and the README match the shipped system
