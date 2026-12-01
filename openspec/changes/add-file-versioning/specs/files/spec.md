## MODIFIED Requirements

### Requirement: Upload name conflict resolution
When an uploaded file's name already exists in the destination folder, the system SHALL store it under a suffixed name that preserves the extension, rather than failing or overwriting, unless the owner chooses to store it as a new version of the existing file. The resolved name MUST be reported to the client and MUST itself be unique.

#### Scenario: First conflict is suffixed
- **WHEN** `report.pdf` is uploaded into a folder that already contains `report.pdf`
- **THEN** the new file is stored as `report (1).pdf` and the existing file is untouched

#### Scenario: Repeated conflicts keep counting
- **WHEN** `report.pdf` is uploaded into a folder containing `report.pdf` and `report (1).pdf`
- **THEN** the new file is stored as `report (2).pdf`

#### Scenario: Conflict ignores case
- **WHEN** `Report.PDF` is uploaded into a folder containing `report.pdf`
- **THEN** the name is treated as a conflict and suffixed

#### Scenario: Simultaneous uploads of one name
- **WHEN** two uploads of `report.pdf` into the same folder commit at the same time
- **THEN** both files exist under distinct names and neither is lost

#### Scenario: User is told what happened
- **WHEN** an upload is stored under a suffixed name
- **THEN** the interface shows the name the file was actually saved as

#### Scenario: Owner stores the upload as a new version
- **WHEN** the owner chooses to store a colliding upload as a new version of the existing file
- **THEN** no suffixed file is created, and the existing file keeps its name with the upload as its current version
