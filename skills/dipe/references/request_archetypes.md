<!--
SPDX-License-Identifier: Apache-2.0
Copyright 2026 jagent (https://jagent.jay.software)
Original Author: jagent (https://jagent.jay.software) — see ../LICENSE and ../NOTICE.
Do not remove this notice or misrepresent the origin of this original Work.
-->

# DIPE Reference — Artifact-Producing Request Archetypes (`DIPE-DD`)

Load this module only when a prompt triggers a **Sanity Test** or **Exploratory Feasibility Test** (analytical `DIPE-DD` workflows routed to `docs/<intent>/`).

## Archetype Matrix

| Archetype | Trigger Aliases | Target Location | Artifact Focus |
| --- | --- | --- | --- |
| **Sanity Test** | `sanity test`, `san test`, `santest` | `docs/<intent>/D[NNN]_[Short_Title].md` | Concise, structured knowledge check with proof from prior work, distinct insight, and explicit corrections of flawed assumptions. |
| **Exploratory Feasibility Test** | `exploratory feasibility test`, `feasibility test`, `f test`, `explore` | `docs/<intent>/D[NNN]_[Short_Title].md` | Open-ended, directional (non-coding by default) categorical paths with real-world examples, evaluation factors, and pros/cons. |

*(Use top-level `docs/` only when the request is strictly project-wide meta intent; otherwise match or initialize `docs/<intent>/`.)*

## Sanity Test (`sanity test`, `san test`, `santest`)

- **Intent:** Verify accurate understanding based on best knowledge and recent project work, meeting or exceeding the user's baseline depth.
- **Required Content:**
  - Accurately explain understanding of the user's premise or question.
  - Add distinct insight, nuance, or deeper context beyond the obvious baseline.
  - Explicitly supplement or respectfully correct any flawed assumptions or mistakes in the user's framing.
  - Keep concise and intention-focused, citing brief concrete proof from prior project artifacts (files, logs, docs, code, or decisions).

## Exploratory Feasibility Test (`exploratory feasibility test`, `feasibility test`, `f test`, `explore`)

- **Intent:** Deep, open-ended directional exploration making viable paths visible before committing to design or implementation.
- **Scope Boundary:** Directional analysis only—**no coding or implementation** unless explicitly requested.
- **Required Content:**
  - **Categorical options/paths:** Group viable directions clearly so the user can pick which merit deeper work.
  - **Real-life implemented examples & outcomes:** Reference concrete precedents and noteworthy practical outcomes (what succeeded, failed, or mattered).
  - **Sensible evaluation factors:** Explicitly establish key consideration criteria to catch blind spots early.
  - **General pros & cons per category:** Evaluate strengths and trade-offs against those factors.

## `DIPE-DD` Procedure & Final `D` Qualities

1. Archive the prompt in `docs/prompts/P[YYYYMMDD]_[NN]_[short_title].md` (include Stage-0 quick Q&A if triggered by a follow-up).
2. Resolve or initialize `docs/<intent>/` (create `docs/<intent>/D000_Initiation.md` first if new, linking `../prompts/P...md`).
3. Author `D[NNN]_[Short_Title].md` covering the archetype's required content plus brief Final `D` metadata: source prompt link, intent selection rationale, referenced project evidence, and quick human validation pointers.
4. Append a vertical entry in `docs/logs/L*.md` linking `../prompts/P...md`, and commit atomically at `<project_root>`.

## Module Verification Checklist

- Target `docs/<intent>/` contains `D000_Initiation.md`, sequentially numbered `D[NNN]_[Short_Title].md`, and **no** unnumbered `README.md`.
- Sanity Tests cite concrete prior-work proof and explicitly address flawed assumptions; Feasibility Tests stay non-coding by default and cover categories, real-world examples, evaluation factors, and pros/cons.
