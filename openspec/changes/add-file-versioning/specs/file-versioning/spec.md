## ADDED Requirements

### Requirement: Versioning offered on name conflict
When an upload's name collides with an existing file in the destination folder, the owner SHALL be offered the choice of saving it as a new version of that file or keeping both under a suffixed name. The collision MUST be reported before any bytes are sent, and an upload that makes no choice MUST be stored under a suffixed name exactly as before.

#### Scenario: Collision is reported before upload
- **WHEN** the owner starts uploading `report.pdf` into a folder already holding `report.pdf` and asks to be told about collisions
- **THEN** the response is 409 with `code: "NAME_CONFLICT"`, and no reservation or upload URL is created

#### Scenario: Owner chooses to version
- **WHEN** the owner chooses to save the colliding upload as a new version
- **THEN** no second file appears in the folder, and `report.pdf` now shows the newly uploaded content as its current version

#### Scenario: Owner chooses to keep both
- **WHEN** the owner chooses to keep both files
- **THEN** the new upload is stored under a suffixed name and both files exist independently, each with a single version

#### Scenario: Default is unchanged
- **WHEN** an upload collides and the request makes no choice
- **THEN** the file is stored under a suffixed name exactly as before, and no version is added to the existing file

#### Scenario: Choice applies per file in a batch
- **WHEN** several files in one batch collide
- **THEN** the owner decides for each one separately, and files that do not collide upload without a prompt

#### Scenario: A folder cannot receive a version
- **WHEN** the name an upload collides with belongs to a folder
- **THEN** only keeping both is offered, and a request to version it is refused without reserving anything

### Requirement: Uploading a new version of a file
The owner SHALL be able to upload a new version of a specific file from that file's view, whatever the uploaded copy is named. A new version MUST pass the same type and size checks as any upload, and the file MUST stay readable at its current version until the new one is committed.

#### Scenario: New version from the file view
- **WHEN** the owner uploads `report-corrected.pdf` as a new version of `report.pdf`
- **THEN** the file keeps the name `report.pdf` and its current content is that of `report-corrected.pdf`

#### Scenario: File stays readable during the upload
- **WHEN** a new version is still uploading
- **THEN** anyone with access to the file opens the previous current version without error

#### Scenario: Invalid version is rejected
- **WHEN** the bytes uploaded as a new version are not a PDF, or exceed the size limit
- **THEN** the commit is refused, no version is added, and the current version is unchanged

#### Scenario: Abandoned version upload is swept
- **WHEN** a version upload is started and never committed
- **THEN** after the expiry window its reservation and any stored bytes are removed, and it never appears in the history

#### Scenario: Only the owner may add a version
- **WHEN** a user with read-only access requests a version upload
- **THEN** the response is 404 and nothing is reserved

### Requirement: Version history
A file SHALL retain each committed version with its size, content type, upload time and uploader, numbered in ascending order of commit, with exactly one version marked current.

#### Scenario: History lists every version
- **WHEN** the owner opens a file's version history
- **THEN** every committed version is listed newest first on the standard cursor-paginated envelope, with its number, size, upload time and uploader, and the current one is marked

#### Scenario: New version becomes current
- **WHEN** a new version is committed
- **THEN** it becomes the current version and the previous one remains in the history

#### Scenario: Concurrent versions are numbered without gaps or duplicates
- **WHEN** two new versions of the same file commit at the same time
- **THEN** both are kept, they receive distinct consecutive numbers, and the later-numbered one is current

#### Scenario: Single-version file
- **WHEN** a file has only ever been uploaded once
- **THEN** its history shows one version and the interface does not imply anything is missing

### Requirement: Reading an earlier version
A user who may read a file SHALL be able to view its history and view and download any of its versions. Version access MUST follow exactly the same permission rules as the file itself, and a version's content URL MUST be issued only after the same checks as the file's own.

#### Scenario: Owner opens an earlier version
- **WHEN** the owner selects a previous version
- **THEN** that version's content is displayed, clearly labelled as not current

#### Scenario: Recipient may read versions of a shared file
- **WHEN** a user with read access to a shared file, by named share or by public link, opens its history
- **THEN** they can view and download earlier versions of that file

#### Scenario: No access means no versions
- **WHEN** a user without access requests the history or a version of a file
- **THEN** the response is 404 and no content URL is issued

#### Scenario: Stored type is rechecked before signing
- **WHEN** an earlier version's stored object no longer reports a PDF content type
- **THEN** no content URL is issued for it

### Requirement: Restoring a version
The owner SHALL be able to make an earlier version current again. Restoring MUST add a new current version with that version's content and MUST NOT delete or renumber any version.

#### Scenario: Restore makes an old version current
- **WHEN** the owner restores version 2 of a file with four versions
- **THEN** a version 5 is added with the content of version 2, and it is current

#### Scenario: History is preserved
- **WHEN** a version is restored
- **THEN** every previously stored version is still listed and readable under its original number

#### Scenario: Restoring the current version changes nothing
- **WHEN** the owner restores the version that is already current
- **THEN** no version is added and the history is unchanged

#### Scenario: Only the owner may restore
- **WHEN** a user with read-only access attempts to restore a version
- **THEN** the response is 404 and the current version is unchanged

### Requirement: Version storage lifecycle
Each uploaded version SHALL own a distinct stored object, and deleting a file SHALL release the objects of every one of its versions, committed or pending. Releasing MUST follow the same best-effort rule as file deletion: a storage failure never restores the deleted file.

#### Scenario: Versions do not overwrite each other
- **WHEN** a new version of a file is stored
- **THEN** the earlier version's bytes remain intact and independently readable

#### Scenario: Deleting the file removes every version
- **WHEN** a file with several versions is deleted
- **THEN** every version's stored object is released, including that of a version upload still in progress

#### Scenario: Deleting a folder removes versions in its subtree
- **WHEN** a folder is deleted
- **THEN** every version of every file beneath it is released

#### Scenario: A restored object is released once
- **WHEN** a file whose history contains a restored version is deleted
- **THEN** each distinct stored object is released exactly once

#### Scenario: Size reflects the current version
- **WHEN** a folder listing shows a versioned file
- **THEN** the size shown is that of the current version, and folder totals count only current versions
