<!--
SPDX-License-Identifier: Apache-2.0
Copyright 2026 jagent (https://jagent.jay.software)
Original Author: jagent (https://jagent.jay.software) — see ../LICENSE and ../NOTICE.
Do not remove this notice or misrepresent the origin of this original Work.
-->

# DIPE Reference — Centralized Concern Management (`docs/concern_management/`)

Load this module only when triggers mention `concern management`, `outstanding concerns`, `C[N]` triage, or when creating/updating `docs/concern_management/`.

## Intent Folder & Files

Optional active intent row `docs/concern_management/` centralizing open directions requiring human attention:

- `docs/concern_management/D000_Initiation.md` — Conventions and index (no unnumbered `README.md`).
- `docs/concern_management/D001_Outstanding_Concerns_List.md` — Living prioritized ledger.
- Register `docs/concern_management/` in `docs/D000_Initiation.md`, `docs/D001_Project_Purpose.md`, and optionally root `README.md`.

## 4-Class Priority Scheme & Weighting

Classify every concern and sub-concern explicitly in its heading across four ordered parts:

- **`[UE]` — User Explicit (Part I, Highest Priority):** Explicitly initiated by the user, promoted from other classes, and actively concerning. Highest priority for human attention.
- **`[AM]` — Agent Managed (Part II, Delegated / Passive Oversight):** Explicitly delegated by the user to the agent while the user remains passively attending. **Never** place undelegated concerns in `[AM]`.
- **`[AP]` — Agent Proposed (Part III, Supplementary, Non-Conflicting):** Proposed when asked or proactively to complete test scope, MVP feasibility, minimally required artifact aspects, or critical legal/business/technical gaps. Must **not** conflict with `[UE]`; route conflicts to `[AR]`.
- **`[AR]` — Agent Revolutionary (Part IV, Conflicting — Sparse, Brief Summary Only):** Sound, fact-/practice-backed or high-risk proposals conflicting with `[UE]` in some or all aspects. Summarize briefly awaiting explicit **Raise** (promote) or **Reject** without affecting `[UE]`- or `[AM]`-driven actions.

## Stable IDs, Options, Dependencies, Date Ranges & History

- **Permanent `C`-prefixed IDs:** `C1`, `C2`, ... and sub-concerns `C1.1`, `C1.2`, ... — invariant across priority reorderings and class transitions.
- **Numbered options:** List brief action directions (`1.`, `2.`, `3.`) under each sub-concern for shorthand reference (e.g., "`C3.1` option `1`").
- **Dependencies & tiers:** Record blocking links explicitly via `Depends On:` / `Blocks:` metadata and priority sub-tiers (e.g., `1A` → `1D`), plus a Quick Triage Overview and optional ASCII dependency flow.
- **Title activity date range:** End every top-level concern and sub-concern heading with `[YYYY-MM-DD – YYYY-MM-DD]` (multi-day) or `[YYYY-MM-DD]` (single-day), extending the end date on substantive activity.
- **One-line class change history:** Include `- **Class History:**` in every concern/sub-concern detail block recording its most recent class transition (`YYYY-MM-DD`: `[Old]` → `[New]` `(reason; prompt link)`). Full lineage lives in Git and `docs/prompts/`.
- **Status lifecycle:** `Open` | `In Discussion` | `Blocked` | `Deferred` | `Resolved`.

## `DIPE-DD` Update Procedure

1. Archive the prompt in `docs/prompts/P[YYYYMMDD]_[NN]_[short_title].md` (include Stage-0 quick Q&A if triggered by a follow-up).
2. Initialize `docs/concern_management/D000_Initiation.md` and `D001_Outstanding_Concerns_List.md` (and register them) if absent; otherwise update `D001_Outstanding_Concerns_List.md` in place.
3. Enforce `[UE]`/`[AM]`/`[AP]`/`[AR]` rules, invariant `C`-IDs, `Depends On:`/`Blocks:` links, title activity date ranges, and single-line `- **Class History:**`.
4. Close with Final `D` validation notes in `docs/logs/L*.md` (linking `../prompts/P...md`) and commit atomically at `<project_root>`.

## Module Verification Checklist

- `docs/concern_management/` has `D000_Initiation.md` and `D001_Outstanding_Concerns_List.md` and **no** unnumbered `README.md`.
- Every concern/sub-concern heading carries a stable `C`-ID, valid class tag (`[UE]`/`[AM]`/`[AP]`/`[AR]`), and `[YYYY-MM-DD...]` date range.
- Every concern item has a single-line `- **Class History:**` entry when classified/transitioned, and `[AR]` items stay brief summaries awaiting **Raise**/**Reject** without affecting `[UE]`/`[AM]` actions.
