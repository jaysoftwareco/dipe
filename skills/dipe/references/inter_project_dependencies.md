<!--
SPDX-License-Identifier: Apache-2.0
Copyright 2026 jagent (https://jagent.jay.software)
Original Author: jagent (https://jagent.jay.software) — see ../LICENSE and ../NOTICE.
Do not remove this notice or misrepresent the origin of this original Work.
-->

# DIPE Reference — Inter-Project Dependencies (`upstream/` & `downstream/`)

Load this module only when a prompt mentions, declares, imports from, or exports to another DIPE project (`upstream` or `downstream`).

## Folder Layout & Perimeter Isolation

`docs/`, `import/`, and `export/` may contain `upstream/<project_name>/` and/or `downstream/<project_name>/`. **`process/` stays strictly internal.**

- **Canonical project name rule:** Always use the **canonical project name** (e.g., `AuthCore`), never the local working folder name (e.g., `workspace_AuthCore`).
- **Role by DIPE column:**
  - `export/downstream/<project_name>/` — Internally staged, version-logged deliverables for a downstream project. Publish verified outputs to an **external read-only outlet** outside `<project_root>/` (or, only where explicitly permitted under the read-only external audit exception, allow strictly read-only inspection).
  - `import/upstream/<project_name>/` — Read-only upstream deliverables inspected externally through the **Import Airlock** before copying into `import/`. Never mutate after capture; derivatives belong in `process/`.
  - `docs/upstream/<project_name>/` & `docs/downstream/<project_name>/` — Reference purpose docs, requirements, and interface specs.
  - `import/downstream/<project_name>/` & `export/upstream/<project_name>/` — Raw downstream reference fixtures/schemas, or feedback/compatibility outputs staged for publishing upstream via an external outlet.
- **Provenance & filenames inside `docs/upstream|downstream/<project_name>/`:**
  - Include a local `D000_Initiation.md` (linking `../../prompts/P...md`) documenting direction, canonical project name, source working folder name, read-only provenance, and file inventory.
  - Preserve **original source filenames** for verbatim read-only imported snapshots (e.g., `D002_Legacy_Service_Overview.md` or `D004_API_Contract.md`) for 1:1 diffing/re-imports; newly authored local notes use standard `D[NNN]_[Short_Title].md`.
  - Never place an unnumbered `README.md` inside these subfolders.

## Declared Dependencies Registry

- **Canonical location:** `## Declared Dependencies` inside `docs/D001_Project_Purpose.md` (or `docs/D000_Initiation.md` if no separate purpose doc exists). When hosted in `D001`, `docs/D000_Initiation.md` **must** carry a brief `## Declared Dependencies` summary pointer linking to it.
- **7 required fields per entry:**
  1. **Project Name:** Canonical project name (not local working folder name).
  2. **Direction:** `upstream` (supplies inputs/logic) or `downstream` (consumes deliverables/logic).
  3. **Business & Logical Relationship:** Why and how the dependency exists.
  4. **Read-Only Working Folder or Remote Source Location:** Local sibling workspace path (noting working folder name if different) **or** a pinned remote repository / release tag URI, strictly **read-only**.
  5. **Local DIPE Exchange Folders:** Designated `docs/`, `import/`, and `export/` `upstream|downstream/<project_name>/` paths.
  6. **Isolation & Operational Rules:** Never mutate the dependent workspace; snapshot docs read-only into `docs/<direction>/<project>/`; stage downstream outputs in `export/downstream/<project>/`; copy upstream inputs into `import/upstream/<project>/`; decouple internal models from downstream specifics outside adapters/contracts.
  7. **Declared On / Source Request:** Date and link to `prompts/P...md`.

## Applicable `DIPE-D*D` Procedures

- **Declaring/updating a dependency:** `DIPE-DD` (`docs/` registry + `D000` pointer + exchange `D000_Initiation.md` + Final `D` log).
- **Pulling upstream inputs:** `DIPE-DID` (airlock inspection → immutable `import/upstream/<project>/` → Final `D` import review doc & logs).
- **Publishing downstream deliverables:** `DIPE-DED` (`docs/` spec → isolated `export/downstream/<project>/` → external outlet checksum check → Final `D` wrap-up doc & logs).

## Module Verification Checklist

- All `upstream/` and `downstream/` subfolders use canonical project names, and every `docs/upstream|downstream/<project>/` contains `D000_Initiation.md` with no unnumbered `README.md`.
- Every declared dependency contains all 7 required fields and is discoverable from `docs/D000_Initiation.md`.
