<!--
SPDX-License-Identifier: Apache-2.0
Copyright 2026 jagent (https://jagent.jay.software)
Original Author: jagent (https://jagent.jay.software) — see ../LICENSE and ../NOTICE.
Do not remove this notice or misrepresent the origin of this original Work.
-->

# DIPE Reference — Archiving (`archive/`) & Legacy 4-Repo Migration

Load this module only when retiring content into `<folder>/archive/` or when encountering/migrating an unmigrated legacy 4-repo DIPE project.

## Archiving Retired Intent Folders or Data (`<folder>/archive/`)

### Rules

- **Create on demand:** Create `<folder>/archive/` only when retiring content inside that lifecycle folder.
- **Required ledger (`D000_Initiation.md`):** Maintain `<folder>/archive/D000_Initiation.md` (no unnumbered `README.md`) with an **Archived Items Ledger**: original path, archived path, archived date, reason/disposition, successor/replacement pointer, and source prompt link (`../prompts/P...md` inside `docs/archive/`; `../../docs/prompts/P...md` inside `import/archive/`, `process/archive/`, `export/archive/`).
- **Preserve Git lineage & filenames:** Move intact with `git mv <folder>/<item> <folder>/archive/<item>` from `<project_root>` (in unmigrated legacy 4-repo projects, use `git -C <folder> mv <item> archive/<item>`). Preserve immutable third-party `LICENSE`/`NOTICE`/`README` files unchanged when archiving inside `import/`.
- **Protected items (never archive):** `prompts/`, `logs/`, any top-level `D000_Initiation.md`, `docs/D001_Project_Purpose.md` (`docs/D001_*`), or `docs/D002_Master_Index.md` (`docs/D002_*`).
- **Link hygiene & read-only status:** Adjust upward relative links inside moved docs (e.g., `../prompts/` → `../../prompts/`), update active parent indexes (`D000_Initiation.md`, `docs/D001_Project_Purpose.md`, root `README.md`), and **remove archived items from `docs/D002_Master_Index.md`**. Treat archived items as read-only historical references excluded from active workflows unless explicitly cited.

### Procedure

1. Archive the prompt in `docs/prompts/P[YYYYMMDD]_[NN]_[short_title].md`.
2. Create/update `<folder>/archive/D000_Initiation.md` with the Archived Items Ledger entry.
3. Run `git mv <folder>/<target> <folder>/archive/<target>`.
4. Repair upward relative links, remove archived items from `docs/D002_Master_Index.md`, and update active indexes.
5. Append a vertical entry in `<folder>/logs/L*.md` (and `docs/logs/L*.md` if `docs/` or root `README.md` changed) with Final `D` validation steps, then commit atomically at `<project_root>`.

## Migrating a Legacy 4-Repo DIPE Project to Single Root Repo

1. **External backup first:** Outside `<project_root>/`, create and `git bundle verify` full bundles (`docs.bundle`, `import.bundle`, `process.bundle`, `export.bundle`), copy root `README.md`, and save pre-migration HEAD SHAs plus a SHA-256 manifest of every working file.
2. **Consolidate in an external staging directory** using native C Git commands (avoiding shell-script wrappers that may fail in restricted environments):
   - Initialize staging repo (`git init -b <branch>`, or `git init` + `git symbolic-ref HEAD refs/heads/<branch>` on Git `< 2.28`), copy and commit `README.md` as anchor commit.
   - For each `<folder>` in `docs`, `import`, `process`, `export`: `git fetch <bundle> HEAD:refs/heads/import-<folder>`, `git merge -s ours --no-commit --allow-unrelated-histories import-<folder>`, `git read-tree --prefix=<folder>/ -u import-<folder>`, `git commit -m "Merge <folder> repository history into unified root repo"`, `git branch -D import-<folder>`.
3. **Verify staging before cutover:** Confirm content parity against the SHA-256 manifest (noting CRLF differences if `core.autocrlf` is enabled), zero nested `.git` directories, zero `160000` gitlinks in `git ls-files --stage`, and all four original HEAD SHAs reachable via `git merge-base --is-ancestor <old_sha> HEAD`.
4. **Cut over cleanly:** Move the four nested `.git` directories into the external backup directory, place the verified staging `.git` at `<project_root>/.git`, refresh the stat cache (`git add -u`) if line-ending stats differ while `git diff` is empty, archive the migration prompt, update living docs/logs to single-repo conventions with Final `D` human validation steps, and commit atomically.

## Module Verification Checklist

- Any `<folder>/archive/` has `D000_Initiation.md` with an up-to-date Archived Items Ledger and **no** unnumbered `README.md`; zero broken relative links remain; zero archived items appear in `docs/D002_Master_Index.md`.
- After legacy migration: single `<project_root>/.git`, zero nested `.git`, zero `160000` gitlinks, and all original HEAD SHAs reachable from `HEAD`.
