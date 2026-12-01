## Why

The brief names versioning as extra credit: when an uploaded file's name collides, keep it as a new version instead of only suffixing. It is worth having because "here is the corrected Q4 report" is the most ordinary event in due diligence, and today the room answers it with `report (1).pdf` next to `report.pdf`. A reviewer then has to guess which one is current, and nothing records that one replaced the other.

Versioning was specified once already, inside `add-search-and-versioning`, which has since been split. That spec was written against a design the code no longer matches. It made the choice at commit, but the name is reserved at intent. It also reused the file's storage key, which a second version cannot do. And it claimed it modified nothing, while the `files` capability says a collision SHALL always suffix. Shipping that spec would recreate the drift `fix-spec-drift` exists to remove, so this change re-specifies versioning against the system as built.

This change is optional, and dropping it leaves the MVP exactly as it is.

## What Changes

- When an upload's name collides with a file in the destination folder, the owner chooses: keep both, which suffixes as today, or save it as a new version of the existing file. The choice is made per file in a batch.
- Add an "Upload new version" action on a file, so a corrected copy can replace a file whatever the new copy is named.
- Keep every version's bytes in a distinct stored object, and expose a file's version history: number, size, upload time, uploader, and which version is current.
- Allow viewing and downloading an earlier version under exactly the same access rules as the file, including through shares and public links.
- Allow the owner to restore an earlier version. Restoring adds to the history and never removes from it.
- Release every version's object when a file, or a folder containing it, is deleted, and sweep abandoned version uploads the same way abandoned file uploads are swept.
- Keep suffixing as the default. An upload that makes no choice behaves exactly as it does today.

## Capabilities

### New Capabilities

- `file-versioning`: version history for a file, created on a name collision or from the file itself, with read access to earlier versions and restore.

### Modified Capabilities

- `files`: _Upload name conflict resolution_ gains an alternative outcome. The owner may store a colliding upload as a new version instead of under a suffixed name. Suffixing remains the default, and every existing scenario is kept.

## Impact

- A new `FileVersion` table, backfilled with one version per existing file, so history is complete rather than starting empty.
- `Node.storageKey` and `Node.sizeBytes` keep describing the current version. Listings, the viewer, content URLs and sharing keep reading the node as they do now.
- Version reads must go through the same access resolver as file reads. A version endpoint that skipped it would be a way round the sharing model.
- File deletion, folder deletion and the upload sweep all gain more keys to collect. Missing any one of them leaks stored bytes nobody can reach.
- New endpoints in the shared contract, a collision prompt in the upload queue, and a history panel in the file viewer.
- This change comes before `add-file-search` in the build order. Search still carries the final README and is archived last.
