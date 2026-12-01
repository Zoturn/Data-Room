## 1. Shared contract

- [ ] 1.1 Add `onConflict: "rename" | "version" | "ask"` (default `"rename"`) to `uploadIntentInputSchema`, and an optional `versionId` to `uploadIntentSchema`
- [ ] 1.2 Add `versionUploadIntentInputSchema`, `fileVersionSchema` and the paginated history response
- [ ] 1.3 Jest — schema defaults, rejected values, and history page shape

## 2. Data layer

- [ ] 2.1 Add the `FileVersion` model reusing `UploadState`, with the unique `(nodeId, versionNumber)` and the `nodeId` index
- [ ] 2.2 Write the migration and backfill one committed version 1 per `READY` file from its existing key
- [ ] 2.3 Extend `storageKeyFor` with the `<dataRoomId>/<nodeId>/<versionId>` form
- [ ] 2.4 Implement `reserveVersion` and `setCurrentVersion` — the latter locks the node, numbers the version and writes the mirror in one transaction
- [ ] 2.5 Make `deleteFile` return every distinct key, pending included, and extend `deleteSubtree` the same way
- [ ] 2.6 Teach the upload sweep to expire `PENDING` versions without touching committed ones

## 3. API

- [ ] 3.1 Handle `onConflict` in `createUploadIntent`: `ask` answers 409 with nothing reserved, `version` reserves a pending version, a folder collision refuses
- [ ] 3.2 `POST /files/:id/versions/upload-intent` — owner only, through `requireFile`
- [ ] 3.3 `POST /files/:id/versions/:versionId/commit` — the commit checks extracted from `commitUpload` into one shared helper
- [ ] 3.4 `GET /files/:id/versions` — access-resolved, cursor-paginated, newest first, current marked
- [ ] 3.5 `GET /files/:id/versions/:versionId/content-url` — access check, version belongs to the file, re-stat before signing
- [ ] 3.6 `POST /files/:id/versions/:versionId/restore` — owner only, appends, no-op on the current version
- [ ] 3.7 Public-share reads: `GET /public/shares/:token/files/:nodeId/versions` and its content URL, confined to the share

## 4. Interface

- [ ] 4.1 Send `onConflict: "ask"` from the upload queue and show a per-row keep-both / new-version prompt on 409
- [ ] 4.2 Add "Upload new version" to the file viewer for the owner
- [ ] 4.3 Build the version history panel: number, size, upload time, uploader, current marker, load-more paging
- [ ] 4.4 View and download an earlier version, labelled clearly as not current
- [ ] 4.5 Add restore with a confirmation explaining that history is preserved
- [ ] 4.6 Hide upload-version and restore from read-only and public viewers; show a single-version file without implying anything is missing

## 5. Tests

- [ ] 5.1 Jest — `onConflict` branching: rename default, ask with and without a collision, version onto a file and onto a folder
- [ ] 5.2 Jest — numbering at commit, concurrent commits, mirror agrees after upload, version commit and restore
- [ ] 5.3 Jest — restore appends and is a no-op on the current version
- [ ] 5.4 Jest — released keys on file delete, subtree delete and sweep, including pending and restored versions
- [ ] 5.5 Cypress API — versioned upload, history, earlier-version content URL, restore, and 404 for a recipient, a stranger and anonymous on every write
- [ ] 5.6 Cypress API — version reads through a named share and a public link, and 404 for a version id from another file
- [ ] 5.7 Cypress component — collision prompt rows and the version history panel
- [ ] 5.8 Cypress e2e — upload a colliding file as a new version, view the old one, restore it

## 6. Documentation

- [ ] 6.1 Update `apps/api/.claude/rules/file-upload-storage.md` rules 3, 4 and 11 for the version key, pending versions and the sweep
- [ ] 6.2 Add `add-file-versioning FileVersion` to the header comment in `schema.prisma`
- [ ] 6.3 Update the build-order tables in the root `CLAUDE.md` and the README, with `add-file-versioning` as change 6 and `add-file-search` as 7
- [ ] 6.4 Add `FileVersion` to the README's ERD and describe versioning in its design decisions

## 7. Close out

- [ ] 7.1 Run `pnpm typecheck && pnpm lint && pnpm test && pnpm e2e` clean
- [ ] 7.2 Run `openspec validate --all --strict`
- [ ] 7.3 Archive the change and act on everything the docs-sync hook reports
