---
name: dipe
license: Apache-2.0
metadata:
  author: "jagent (https://jagent.jay.software)"
  homepage: "https://jagent.jay.software"
  version: "1.0.0"
description: >-
  Initializes and maintains projects using the DIPE four-folder paradigm (docs,
  import, process, export) crossed with named intent folders (DIPE x Intent 2D
  Matrix) under a single project-root Git repository with agent-enforced
  perimeter/airlock/outlet isolation. Treats docs/ as the ultimate source of
  truth for naming, identities, entities, types, concepts, ideas, assumptions,
  designs, builds, and glossary items, deriving import/, process/, and export/
  repeatably from docs/. Executes closed-loop DIPE-D*D procedures — DIPE-DD
  (DD), DIPE-DID (DID), DIPE-DPD (DPD), and DIPE-DED (DED) — ending in a
  truthful Final D wrap-up and human validation record plus vertical weekly
  Monday-start logs, universal prompt archiving with Stage-0 quick-question
  capture, and selective on-demand loading of references/ modules (glossary
  D002, request archetypes, concern management C[N], inter-project
  upstream/downstream dependencies, and archiving/migration). Use when the user
  invokes dipe, DD/DIPE-DD, DID/DIPE-DID, DPD/DIPE-DPD, DED/DIPE-DED,
  gloss/revise, sanity test, explore/feasibility test, concern management/C[N],
  asks to initialize a DIPE project, or works inside a DIPE-structured project.
---
<!--
SPDX-License-Identifier: Apache-2.0
Copyright 2026 jagent (https://jagent.jay.software)
Original Author: jagent (https://jagent.jay.software) — permanently attached
unless transferred by explicit signed written assignment.
Origin must not be misrepresented; do not claim this original published DIPE
skill as your own work. Modified files must be prominently marked as changed.
See LICENSE, NOTICE, and TRADEMARK.md.
-->

# DIPE Project Organization Paradigm

DIPE organizes a project as a **2D matrix of lifecycle folders (`docs`, `import`, `process`, `export`) crossed with intent folders**, tracked by **one single Git repository at `<project_root>/.git`**. Every change that touches project files runs as a closed-loop **`DIPE-D*D`** workflow anchored in `docs/`.

## 1. Core Philosophy & The DIPE × Intent 2D Matrix

### `docs/` Is the Ultimate Source of Truth

`docs/` is the authoritative root for **naming, identities, entities, types, concepts, ideas, assumptions, designs, builds, specifications, quality standards, and every glossary-worthy item**. `import/`, `process/`, and `export/` are derived from `docs/` and repeatably improved as `docs/` evolves.

### Matrix Purpose

Crossing **logical procedural dependencies** (the four DIPE columns) with **human intent / attention separation** (the intent rows) keeps both dependency order and focus boundaries transparent—so a human can inspect, validate, track, and resume after attention-switching with minimal cognitive load.

### Columns — The Four Lifecycle Folders (Single Root `.git` & Perimeter)

Maintain **one single `<project_root>/.git`** with **zero nested `.git` directories**. Lifecycle isolation is enforced procedurally by the agent. Place a concise `README.md` at the **project root only** (tracked by Git, pointing to `docs/D000_Initiation.md`, `docs/D001_Project_Purpose.md`, and `docs/D002_Master_Index.md`); place **no** unnumbered `README.md` inside any of the four folders or their subfolders.

- **Agent-exclusive mutation perimeter:** Under normal operations, untracked external mutations are cut off at `<project_root>/` (external inputs enter via `import/`, deliverables exit via `export/`). Read-only human IDE browsing, code review, CI checks, and external auditing remain welcome unless direct intervention is strictly necessary to preserve agent agency.
- **`docs/`** — Ultimate source of truth: requirements, specs, export standards, `prompts/`, core triad (`D000`–`D002`), and Final `D` wrap-up/validation records.
- **`import/`** *(External Import Airlock)* — Inspect external assets **outside `<project_root>/` first** (provenance, integrity, license, size, safety), then copy verbatim snapshots into `import/`. **Never modify imported artifacts after capture**; derive changes in `process/`.
- **`process/`** — Novel internal project artifacts (internal tooling, codebase, intermediate datasets, PoCs/MVPs, working inputs for deliverables) derived from `docs/` (+ optional relevant `import/`).
- **`export/`** *(External Export Outlet)* — Isolated staging, checksums, and readiness checks for artifacts exiting project control to external projects or parties. Governed by `docs/` export specs and quality standards to separate internal details from exposed outputs. Publish verified contents to a registered **external outlet** outside `<project_root>/` and verify checksums before and after transfer.

### Rows — Intent Resolution (Meta Root vs. Named `<intent>/` Subfolders)

| Row | Path Pattern | When Used |
| --- | --- | --- |
| **Meta / Unspecified General Intent** | `<folder>/` (no intent subfolder) | Project-wide governance or unspecified general topics. |
| **Named Specific Intent** | `<folder>/<intent>/` | Explicitly named by the user, **or** created when the agent judges complexity justifies separating human attention from existing/meta intents (unless the user directs otherwise). |

Use the **same canonical `<intent>` slug** across `docs/<intent>/`, `import/<intent>/`, `process/<intent>/`, and `export/<intent>/`—creating only the cells actually needed, each starting with `D000_Initiation.md`.

### Reserved System Subfolders (Not Intent Rows)

- `docs/prompts/` — Canonical verbatim prompt archive (`P[YYYYMMDD]_[NN]_[short_title].md`).
- `<folder>/logs/` *(all four folders)* — Append-only vertical weekly logs (`L[NNN]_[YYYYMMDD]_W[WW].md`).
- `<folder>/archive/` *(optional)* — Retired intent folders and data (see [references/archiving_and_migration.md](references/archiving_and_migration.md)).
- `upstream/<project_name>/` & `downstream/<project_name>/` *(in `docs/`, `import/`, `export/`; `process/` stays internal)* — Inter-project exchanges (see [references/inter_project_dependencies.md](references/inter_project_dependencies.md)).

## 2. Selective Loading (Skill & Workspace Optimization)

### 2.1 Load Skill `references/` Modules Only When Triggered or Necessary

Do **not** read every reference file up front. Read only the module matching the task:

| Module | Load When... |
| --- | --- |
| [references/glossary_d002.md](references/glossary_d002.md) | Creating/updating `docs/D002_Master_Index.md`, defining canonical naming/entities/types/concepts/ideas/assumptions/designs/builds, or triggers: `gloss`, `add to glossary`, section keywords, `revise <keyword>`. |
| [references/request_archetypes.md](references/request_archetypes.md) | Triggers: `sanity test` (`san test`, `santest`) or `exploratory feasibility test` (`feasibility test`, `f test`, `explore`). |
| [references/concern_management.md](references/concern_management.md) | Triggers: `concern management`, `outstanding concerns`, `C[N]` triage, or edits inside `docs/concern_management/`. |
| [references/inter_project_dependencies.md](references/inter_project_dependencies.md) | Any mention, declaration, import, or export involving an `upstream/` or `downstream/` project. |
| [references/archiving_and_migration.md](references/archiving_and_migration.md) | Retiring items into `<folder>/archive/` or encountering/migrating a legacy 4-repo DIPE workspace. |

### 2.2 Read Workspace Files Selectively

1. Start with `docs/D000_Initiation.md` (conventions, index, dependency pointer).
2. Read `docs/D001_Project_Purpose.md` only when purpose, business logic, or declared dependencies matter; read `docs/D002_Master_Index.md` only when checking/updating canonical terms, entities, types, concepts, ideas, assumptions, designs, or builds.
3. Scope reads to the **active intent row** (`<folder>/<intent>/`) and the **active `D*D` columns** (`DD` → `docs/`; `DID` → `docs/` + `import/`; `DPD` → `docs/` + optional `import/` + `process/`; `DED` → `docs/` + optional `import/`/`process/` + `export/`). Skip unrelated intents, `archive/`, older `logs/`, and older `prompts/` unless tracing provenance.

## 3. Closed-Loop `DIPE-D*D` Procedures & The Final `D` Standard

### 3.1 Quick Questions & Retroactive Stage-0 Capture

If a user prompt omits procedure keywords (`DIPE`, `DD`, `DID`, `DPD`, `DED`)—such as a quick question—and answering triggers **zero** changes in any DIPE folder, answer directly without creating prompt/log files.

If a **follow-up** responds to that quick answer **or** invokes a procedure keyword / causes DIPE folder edits building on it, treat the starting quick question and quick answer as **Stage 0 (Initial Stage)**: record both verbatim/summarized with the **truthful original timestamp** in the new `docs/prompts/P...md` file **and** inside the procedure's **Final `D`** wrap-up document for complete context.

### 3.2 Final `D` Qualities (Mandatory for `DD`, `DID`, `DPD`, and `DED`)

Every `DIPE-D*D` procedure closes with a truthful **Final `D`** review/wrap-up document in `docs/` (or `docs/<intent>/`) plus vertical weekly log entries in `docs/logs/` and every other touched folder's `logs/`, containing:

1. **Exact Original Request & Timeline:** Verbatim prompt link (`docs/prompts/P...md`) with truthful original timestamp(s), including Stage-0 quick Q&A when applicable.
2. **Agent Determination & Requirements Source:** Chosen `DIPE-D*D` codename, intent row selection (meta vs. `<intent>/`), `docs/` truths/specs referenced, and key decision rationale.
3. **Execution Steps & Resulting Artifacts:** Repeatable steps taken, exact files created/modified, and key metrics/checksums.
4. **Validation Performed & Results:** Automated/manual checks actually run and their pass/fail outputs.
5. **Convenient Human Validation Guide:** Low-friction commands, links, or visual checks so a human can independently verify each step and final result.

### 3.3 The Four `DIPE-D*D` Procedures

| Codename (Short) | Flow | Purpose & Required Closing Actions |
| --- | --- | --- |
| **`DIPE-DD`** (`DD`) | `docs → docs` | Evolve source of truths, requirements, naming/entities/types/concepts/ideas, archetypes, or concerns inside `docs/` (when `DD` is requested or deemed a worthy refinement by the agent). Close with progressive Final `D` logging & validation record. |
| **`DIPE-DID`** (`DID`) | `docs → import → docs` | When `docs/` deems an external artifact necessary: inspect outside `<project_root>/` via Import Airlock, capture an immutable snapshot in `import/` (or `import/<intent>/`), never edit post-import (derivatives go to `process/`). Close with a Final `D` review/validation doc in `docs/` comparing the request doc against the resulting `import/` change + logs. |
| **`DIPE-DPD`** (`DPD`) | `docs (+ import) → process → docs` | Produce novel internal artifacts (tooling, code, intermediate datasets, PoCs/MVPs, deliverable inputs) in `process/` (or `process/<intent>/`) using `docs/` + optional relevant `import/`. Close with a new/updated Final `D` doc in `docs/` recording decisions, requirement sources, and repeatable manual validation steps + logs. |
| **`DIPE-DED`** (`DED`) | `docs (+ import + process) → export → docs` | Produce outbound deliverables exiting project control in `export/` (or `export/<intent>/`) from `docs/` export specs/quality standards (+ optional `import/` and `process/`), strictly isolating internal details from exposed outputs (and publishing to verified External Export Outlet when authorized). Close with a Final `D` wrap-up review & validation doc in `docs/` + logs. |

*(Every procedure ends with `git diff --name-only import/` immutability check and **one atomic commit at `<project_root>`**.)*

## 4. Core Naming, Prompt Archive, Weekly Logs & Initialization

### Legacy 4-Repo Detection Guardrail (Run Before Any Git Command)

- **Single-Repo DIPE (standard):** `<project_root>/.git` exists and zero nested `.git` exist → use project-root Git commands.
- **Legacy 4-Repo DIPE (unmigrated):** No `<project_root>/.git` and nested `.git` exist inside the four folders → **do NOT run `git init` at the root** (creates broken `160000` gitlinks). Use `git -C <folder>` or load [references/archiving_and_migration.md](references/archiving_and_migration.md) to migrate.

### Prompt Archive (`docs/prompts/P[YYYYMMDD]_[NN]_[short_title].md`)

Archive **every** request that modifies any DIPE folder (including maintenance, archiving, and migration prompts). `[NN]` is a 2-digit daily sequence starting at `00`; `[short_title]` is lowercase `snake_case`.

```markdown
# P[YYYYMMDD]_[NN] — <Human-Readable Title>

- **Prompt ID:** `P[YYYYMMDD]_[NN]`
- **Timestamp:** `<ISO-8601 timestamp with offset>`
- **Title:** <Human-Readable Title>

## Stage 0 — Preceding Quick Question & Answer (`<ISO-8601>`) *(include only if applicable)*

> <verbatim starting quick question>

**Quick Answer Summary:** <concise summary of the prior non-mutating answer>

## Original Request

> <verbatim user request>

## Extracted Purpose

<concise summary of intent, D*D procedure, and scope>
```

### Document Naming (`D[NNN]_[Short_Title].md`) & Reserved `docs/` Triad

- `[NNN]` is a 3-digit zero-padded sequence **scoped per folder**, starting at `000`; `[Short_Title]` is `Title_Case` (underscore-separated).
- Every lifecycle folder, intent subfolder, `archive/`, and `docs/upstream|downstream/<project>/` requires **`D000_Initiation.md`** linking its source prompt (`prompts/P...md`, `../docs/prompts/P...md`, or `../../docs/prompts/P...md`).
- Verbatim read-only snapshots copied from external projects into `docs/upstream|downstream/<project>/` retain original source filenames for 1:1 diffing.
- Top-level `docs/` reserves:
  - `docs/D000_Initiation.md` — Initiation metadata, conventions, verification checklist, index, and `## Declared Dependencies` summary pointer.
  - `docs/D001_Project_Purpose.md` — Executive purpose, key business logic, appendix links, and canonical `## Declared Dependencies` registry.
  - `docs/D002_Master_Index.md` — Active-only Master Index & Glossary (see [references/glossary_d002.md](references/glossary_d002.md)).

### Weekly Vertical Logs (`<folder>/logs/L[NNN]_[YYYYMMDD]_W[WW].md`)

Keep append-only logs in **all four** folders. Log root-level edits (e.g., `README.md`) in `docs/logs/`; log every multi-folder action in each touched folder's log within the same atomic root commit.

- `[NNN]`: 3-digit per-folder sequence starting at `000`; `[YYYYMMDD]`: Monday start date; `W[WW]`: 2-digit ISO-8601 week (`W01`–`W53`). Start a new file every Monday.
- **Cross-OS ISO-8601 Week Calculation:** Compute `W[WW]` via `python3` / `python` (`datetime.date(Y, M, D).isocalendar()`), POSIX `date +%G-W%V` (macOS/Linux), or PowerShell 7+ `[System.Globalization.ISOWeek]::GetWeekOfYear($date)`. **Windows PowerShell 5.1 Warning:** Do **not** use `Get-Date -UFormat "%V"` (known bug, e.g., returning `51` instead of `52` for `2026-12-21`).
- **No Markdown tables.** Use vertical entries:

```markdown
### YYYY-MM-DD (DDD) H:MM
- **Timestamp:** `<ISO-8601 machine timestamp>`
- **Event:** <concise description; inline backticks for non-prompt paths>
- **Original Request:** [<purpose>](<relative path to docs/prompts/P...md>)
```

Relative prompt link: `../prompts/P...md` inside `docs/logs/`; `../../docs/prompts/P...md` inside `import/logs/`, `process/logs/`, `export/logs/`.

### Initializing a New DIPE Project

1. Compute current local timestamp, Monday start, Sunday end, and ISO week `W[WW]` via `python3` / `python` `isocalendar()`, POSIX `date +%G-W%V`, or PowerShell 7+ `ISOWeek`.
2. Create root `README.md` summarizing the DIPE × Intent 2D matrix, single root `.git`, perimeter/airlock/outlet rules, and links to `docs/D000_Initiation.md`, `docs/D001_Project_Purpose.md`, and `docs/D002_Master_Index.md`.
3. Create `docs/prompts/P[YYYYMMDD]_00_init_project_structure.md`.
4. Create `docs/D000_Initiation.md`, `docs/D001_Project_Purpose.md`, `docs/D002_Master_Index.md` (read [references/glossary_d002.md](references/glossary_d002.md)), plus `import/D000_Initiation.md`, `process/D000_Initiation.md`, and `export/D000_Initiation.md`.
5. Create `<folder>/logs/L000_[MondayYYYYMMDD]_W[WW].md` in all four folders linking to `P[YYYYMMDD]_00_init_project_structure.md`.
6. Verify or create a baseline `.gitignore` (excluding `.env*`, private keys/secrets, `.DS_Store`, `Thumbs.db`, and heavy local caches/dependencies), inspect `git status --short` for accidental secrets or large binaries, and confirm Git author `user.name`/`user.email` (use a GitHub `noreply` email for public repos). Then run `git init -b main` (or `git init` + `git symbolic-ref HEAD refs/heads/main` on Git `< 2.28`), `git add -A`, and `git commit -m "Initialize DIPE project structure"` **once at `<project_root>`**.
7. Run the Verification Checklist below.

## 5. Core Verification Checklist

- Single `.git` at `<project_root>`, clean `git status --short`, **zero** nested `.git` directories, and **zero** `160000` gitlinks in `git ls-files --stage` (install this skill globally, e.g., `npx skills add jaysoftwareco/dipe -g`, or vendor files without a `.git` folder—never `git clone` directly inside `<project_root>/.agents/skills/`).
- Root `README.md` tracked by Git (`git ls-files README.md`); `D000_Initiation.md` present in all four folders and every active `<intent>/`, `archive/`, and `docs/upstream|downstream/<project>/` subfolder; **zero** unnumbered `README.md` inside the four folders.
- `import/` snapshots remain unmodified unless explicitly authorized (`git diff --name-only import/`); `export/` artifacts isolate internal details and match any published External Export Outlet destination by checksum.
- Named `<intent>/` folders use matching canonical slugs across touched lifecycle columns; meta/general topics live at folder roots without redundant subfolders.
- Every `DIPE-D*D` procedure has a truthful **Final `D`** wrap-up/validation record in `docs/` (including Stage-0 quick Q&A if triggered by a follow-up) and convenient human validation steps.
- Every `logs/L*.md` has **zero** `| --- |` table separators, valid `^### \d{4}-\d{2}-\d{2} \((Mon|Tue|Wed|Thu|Fri|Sat|Sun)\) \d{1,2}:\d{2}$` headings, and all `](...)` links resolving inside `docs/prompts/`.
- Top-level `docs/` contains `D000_Initiation.md`, `D001_Project_Purpose.md`, and `D002_Master_Index.md` (active-only, zero references into `archive/`).
- When a triggered task uses a `references/` module, also pass that module's specific checklist items.
