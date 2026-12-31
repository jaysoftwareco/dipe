<!--
SPDX-License-Identifier: Apache-2.0
Copyright 2026 jagent (https://jagent.jay.software)
Original Author: jagent (https://jagent.jay.software) — see ../LICENSE and ../NOTICE.
Do not remove this notice or misrepresent the origin of this original Work.
-->

# DIPE Reference — Master Index & Glossary (`docs/D002_Master_Index.md`)

Load this module only when initializing `docs/D002_Master_Index.md`, defining or revising canonical naming/identities/entities/types/concepts/ideas/assumptions/designs/builds, or handling `gloss` / section-keyword / `revise <keyword>` triggers.

## Role as Ultimate Glossary Reference

`docs/D002_Master_Index.md` is the **active-only Master Index & Glossary** inside `docs/`, serving as the authoritative reference for project **naming, identities, entities, types, concepts, ideas, assumptions, designs, builds**, and any other glossary-worthy items from which `import/`, `process/`, and `export/` derive.

## Five Required Sections

Organize `docs/D002_Master_Index.md` from concrete implementation down to foundational premises:

1. **Builds** — Artifacts made or generated from implementing or testing designs.
2. **Designs** — Drafted and discussed sets of decisions to exploit and actualize ideas.
3. **Ideas** — Directions to exploit concepts and assumptions for specific goal values to be gained via further designs and builds.
4. **Concepts** — Abstracted domain or technical models, principles, identities, entities, types, or frameworks that ideas build on or exploit.
5. **Assumptions** — Abstracted fundamental truths on which the feasibility or exploitability of ideas are based.

## Entry & Hygiene Rules

- **Simple, memorable titles:** Every entry needs a **simple title**, optionally paired with catchy names, synonyms, or abbreviations, plus a concise definition/summary and links to **active (non-archived)** artifacts.
- **Active-only hygiene:** Reference **only updated, non-archived** items. Remove retired/archived items from `docs/D002_Master_Index.md`; historical records live in `<folder>/archive/D000_Initiation.md`.

## Trigger Keywords

- **General add/update triggers:** `gloss`, `add to glossary` — infer the right section among the five and add/update the entry.
- **Section-specific triggers:** `build`, `design`, `idea`, `concept` / `conceptualize`, `assume` / `assumption` — record the element in its matching section.
- **Revision triggers:**
  - `revise gloss` — locate (or help choose) the matching section across `Builds`, `Designs`, `Ideas`, `Concepts`, and `Assumptions`, then update its wording per user instructions.
  - `revise build`, `revise design`, `revise idea`, `revise concept`, `revise assume` / `revise assumption` — revise wording **in place** within that section.
  - **No unrequested reclassification:** Do **not** move or reclassify an entry across sections during a `revise` command unless explicitly requested by the user.

## `DIPE-DD` Procedure for Glossary Updates & Revisions

1. Archive the prompt in `docs/prompts/P[YYYYMMDD]_[NN]_[short_title].md` (include Stage-0 quick Q&A if applicable).
2. Classify the trigger and update `docs/D002_Master_Index.md` in place (confirm zero archived references remain).
3. **Impact review on `revise`:** Inspect active `docs/`, `process/`, and `export/` artifacts that derive from the revised entry to detect impacts or conflicts.
4. Report review findings clearly and **ask whether to propagate** changes to those derived artifacts—unless the user already explicitly instructed propagation.
5. Close the **Final `D`** record: log in `docs/logs/L*.md` (plus any other modified folder if propagation ran), state convenient human validation steps, and commit atomically at `<project_root>`.

## Module Verification Checklist

- `docs/D002_Master_Index.md` contains all five sections (`Builds`, `Designs`, `Ideas`, `Concepts`, `Assumptions`).
- Zero archived, superseded, or broken references appear in `docs/D002_Master_Index.md`.
- Any `revise` interaction documented impact-review findings and asked before unrequested propagation.
