# DIPE — Docs · Import · Process · Export

**A 100% text-only, zero-telemetry AI agent skill that gives you a safeguarded framework to evolve your agentic workflow inside any project.**

- **Pure Markdown & JSON only:** Zero executable scripts, zero binaries, zero network calls, zero telemetry — read every line in 5 minutes before trusting it inside your coding agent.
- **Standard Agent Skills layout (`SKILL.md` + `references/`):** Built and used in real project workflows on **Google Antigravity**, packaged in UTF-8 LF Markdown and JSON (zero symlinks).
- **Permissive & origin-protected:** Unmodified **`Apache-2.0`** + mandatory Section 4(d) [`NOTICE`](NOTICE) + [`TRADEMARK.md`](TRADEMARK.md).

> **Release Package:** `v1.0.0` (`20261231` build `1`, pure text-only profile)

> **General Experience Disclaimer:** To date, this skill has **only been used and verified on Google Antigravity**. While it follows the open `SKILL.md` + `references/` text structure (and ships standard manifest files), installation commands and runtime behavior on other agent platforms have **not** been tested or verified by the author.

## What Is DIPE?

DIPE provides a **safeguarded framework** for you to evolve your agentic workflow within a project scope.

DIPE helps you keep track of everything locally about your project workflow, including:

- **Prompt logging for later reference:** Logs the prompts that trigger agent work inside `docs/prompts/` (including any quick Q&A that leads into a follow-up change), so you can always refer back to what you asked and why.
- **Transparent local Git safety net:** DIPE tracking is fully transparent to you and version-kept using a single local Git repository at your project root, giving you peace of mind whenever anything changes and you want something back.
- **Closed-loop `D*D` action structure:** Every DIPE-recognized action follows a **`D*D`** structure where the agent acts according to a set of documents (**first `D`**) as the source of truth, performs the action and verifies it (**`*`** is a wildcard for the action type), and writes the required tracking and reporting documents (**final `D`**).

### The Four `D*D` Action Types

- **`(DD)` — Refine the sources of truth only:** Planning, defining goals, feasibility studies, and sanity tests. Use `DD` when you want help thinking something through **without side effects**.
- **`(DID)` — Import external resources and keep them frozen:** Pull in external resources and libraries, keep imported artifacts frozen and version-tracked in `import/`. Use `DID` when you want clear separation of external resources from your own work — for example, for legal, licensing, or security reasons.
- **`(DPD)` — Process into working results:** Turn the defined sources of truth (and optionally imported resources) into artifacts that produce results inside `process/`. This is where you usually iterate heavily to refine processes for better and better outcomes.
- **`(DED)` — Export versioned packages:** When you have good-enough results, or just want to test-run something on an external platform or feed downstream projects that need this project's results as imports, use `DED` to produce a clean, versioned export package in `export/`.

### Keeping Focus Separated With Intents

Project-wide or general work starts directly at the root of `docs/`, `import/`, `process/`, and `export/`. Whenever a distinct topic, feature, experiment, or branch of your project deserves its own focused workspace, give it an **intent** (or let the agent split one out when complexity grows):

- **Separate intent folder in each involved DIPE folder:** DIPE creates a separate `<intent_name>/` subfolder using the same name inside **each of the DIPE folders (`docs/`, `import/`, `process/`, `export/`) involved in that intent's workflow** — leaving untouched DIPE folders uncluttered (for example, `DD` creates `docs/<intent_name>/` first, `DPD` adds `process/<intent_name>/`, and `import/<intent_name>/` or `export/<intent_name>/` are created only when that intent imports external resources or stages exports).
- **One-line prompt sample using the `intent` keyword:**

```text
DD with intent <intent_name> plan and test <feature_or_topic>
```

### A Real-Life DIPE Workflow

1. **Create a project folder and initialize it in your agent:**
   - `/dipe <briefly describe project goal and scope>`
   - *(Tip: if your agent does not bind `/dipe` as a slash command, start your prompt with `DIPE:` instead.)*
2. **Start planning, clarifying goals, and testing ideas with `DD`.** Rotate through these steps as needed:
   - `DD feasibility test on <your idea with your concerns and questions>`
   - `DD sanity test on <anything you find weird and questions for justifications>`
   - `DD draft a plan on <achieving a certain milestone and which direction to take>`
   - `DD note my goals and directions as ongoing instructions <your assertions, assumptions, or ideas>`
   - `DD with a new intent <a name given to a branch of your project that deserves a subfolder> <one or more of the above actions>`
3. **Optionally use `DID` for anything you need to rely on externally:**
   - `DID import any legally and technically risk-free library related to project goals and study how it would help`
4. **When feasible plans emerge, use `DPD` to test and execute for visible results**, expecting agent-driven verification and reporting after each run:
   - `DPD give <plan codename, plain descriptive name, or inline description> a low-risk test run and show me results for review`
   - `DPD refine / update <the thing> with my feedback: <list of bullet points>`
   - Go back to `DD` or `DID` whenever you find something you missed in earlier actions.
5. **When an external resource, channel, or platform is needed for tests or deployments, use `DED`:**
   - `DED export <what> as version <external-facing version code> to get ready for deployment to <which platform> for <purpose>`
6. **Add your workflow habits anytime:** In any of the steps above, you can tell the agent the standards or habits you want in your workflow — the agent records them in `docs/` (`docs/D000_Initiation.md`) and verifies them for you each time.

Now you can control your entire agentic workflow with just one DIPE framework skill — and this is the power of the DIPE process (**[DIPEr](https://jagent.jay.software/glossary/diper)**).

## How DIPE Organizes Your Project

DIPE crosses four dependency-ordered lifecycle columns with named intent rows under one root `.git`:

```text
+----------------------------------------------------------+
| docs/    Ultimate source of truth + prompts/ + Final D   |
+----------------------------------------------------------+
   |
   v  (DID: inspect externally, keep snapshot immutable)
+----------------------------------------------------------+
| import/  Read-only External Import Airlock               |
+----------------------------------------------------------+
   |
   v  (DPD: build tooling, code, PoCs, working inputs)
+----------------------------------------------------------+
| process/ Strictly internal production workspace          |
+----------------------------------------------------------+
   |
   v  (DED: isolate internals, checksum, publish outside)
+----------------------------------------------------------+
| export/  Isolated External Export Outlet staging         |
+----------------------------------------------------------+
```

- **One root `.git` only:** Zero nested `.git` directories, zero broken `160000` gitlinks, and one unnumbered `README.md` at project root only.
- **Closed-loop `DIPE-D*D` accountability:** Every mutating request archives its verbatim prompt, updates vertical weekly Monday-start logs (no Markdown tables), and closes with a truthful 5-point **Final `D`** wrap-up and human validation guide.
- **Selective progressive disclosure:** Only `SKILL.md` frontmatter is indexed upfront; the five `references/*.md` modules load on demand to protect context tokens.

| Procedure | Flow | Purpose |
| --- | --- | --- |
| **`DIPE-DD`** (`DD`) | `docs → docs` | Evolve source-of-truth specs, glossary entries, archetypes, or concerns inside `docs/`. |
| **`DIPE-DID`** (`DID`) | `docs → import → docs` | Inspect external assets outside `<project_root>/` and capture immutable snapshots in `import/`. |
| **`DIPE-DPD`** (`DPD`) | `docs (+ import) → process → docs` | Produce internal tooling, code, datasets, or prototypes in `process/`. |
| **`DIPE-DED`** (`DED`) | `docs (+ import + process) → export → docs` | Stage, sanitize, checksum, and verify outbound deliverables exiting project control. |

## Install (Using an Agent Prompt)

All platform-specific command-line installers have been **intentionally removed** because they have not been tested and verified by the author. Instead, let your own coding agent inspect the plain Markdown files and copy only the skill folder into the exact directory your agent discovers.

> **Before you start:**
> - **Experience note:** This skill has only been used and verified on **Google Antigravity** (workspace skill path `.agents/skills/dipe/`; global skill path `~/.gemini/config/skills/dipe/`). On other agents, ask the agent to confirm its own documented skill folder path before copying.
> - **Never place a `.git` folder inside a DIPE project:** Always install plain files only (`SKILL.md`, `LICENSE`, `NOTICE`, and `references/*.md`). Do **not** leave a repository `.git` folder inside `<project_root>/`.
> - **Pick one scope (current project OR all projects):** Installing both a workspace copy and a global copy causes the workspace copy to override (shadow) the global copy.
> - **Preparing a downloaded local copy (recommended for offline or restricted environments):** Download **`dipe-skill-20261231-b1.zip`** (or click **Code → Download ZIP** on [`https://github.com/jaysoftwareco/dipe`](https://github.com/jaysoftwareco/dipe)) and extract it **outside** your project folder. Replace `<LOCAL_PATH_TO_EXTRACTED_DIPE_SKILL_FOLDER>` below with the extracted folder that contains `SKILL.md` (either `.../dipe` or `.../skills/dipe`).

### Case 1 — Install for the Current Project Only

**From a downloaded local copy:**

```text
Install the DIPE skill for the current project only from my local copy at <LOCAL_PATH_TO_EXTRACTED_DIPE_SKILL_FOLDER>.
1. Confirm the folder contains SKILL.md, LICENSE, NOTICE, and references/*.md (pure text only, zero scripts or .git folder).
2. Determine this agent's workspace-level skills directory for the current project (for Google Antigravity, use .agents/skills/dipe/) and tell me the target path before writing.
3. Copy only SKILL.md, LICENSE, NOTICE, and references/*.md into that target directory without copying any .git folder.
4. Confirm every copied file exists and matches the source contents, then check that no global duplicate exists or warn me if the workspace copy will shadow it.
```

**Directly from the GitHub repository:**

```text
Install the DIPE skill for the current project only from https://github.com/jaysoftwareco/dipe (use the plain folder skills/dipe/).
1. Fetch or download the repository into a temporary folder outside this project first, and inspect skills/dipe/ to confirm it contains only SKILL.md, LICENSE, NOTICE, and references/*.md (zero scripts, zero binaries, zero .git folder).
2. Determine this agent's workspace-level skills directory for the current project (for Google Antigravity, use .agents/skills/dipe/) and tell me the target path before writing.
3. Copy only the plain files from skills/dipe/ into that target directory — never place a .git folder inside this project.
4. Clean up the temporary download folder, verify the copied files match, and warn me if a global copy exists that this workspace copy will shadow.
```

### Case 2 — Install for All Projects

**From a downloaded local copy:**

```text
Install the DIPE skill globally for all projects from my local copy at <LOCAL_PATH_TO_EXTRACTED_DIPE_SKILL_FOLDER>.
1. Confirm the folder contains SKILL.md, LICENSE, NOTICE, and references/*.md (pure text only, zero scripts or .git folder).
2. Determine this agent's global user-level skills directory (for Google Antigravity, use ~/.gemini/config/skills/dipe/) and tell me the target path before writing.
3. Copy only SKILL.md, LICENSE, NOTICE, and references/*.md into that target directory without copying any .git folder.
4. Confirm every copied file exists and matches the source contents, and tell me if I need to start a new chat or refresh for the skill to appear.
```

**Directly from the GitHub repository:**

```text
Install the DIPE skill globally for all projects from https://github.com/jaysoftwareco/dipe (use the plain folder skills/dipe/).
1. Fetch or download the repository into a temporary folder outside any project first, and inspect skills/dipe/ to confirm it contains only SKILL.md, LICENSE, NOTICE, and references/*.md (zero scripts, zero binaries, zero .git folder).
2. Determine this agent's global user-level skills directory (for Google Antigravity, use ~/.gemini/config/skills/dipe/) and tell me the target path before writing.
3. Copy only the plain files from skills/dipe/ into that target directory — do not copy any .git folder.
4. Clean up the temporary download folder, verify the copied files match, and tell me if I need to start a new chat or refresh for the skill to appear.
```

### Quick Post-Install Check

Open a fresh project folder in your agent and send:

```text
List your available skills and confirm whether `dipe` is loaded (do not edit any files).
```

Once `dipe` appears, start with `/dipe <briefly describe project goal and scope>` (or `DIPE: <briefly describe project goal and scope>`).

## Package Layout

| Path | Purpose |
| --- | --- |
| [`skills/dipe/SKILL.md`](skills/dipe/SKILL.md) | Core DIPE × Intent 2D matrix, `DIPE-D*D` workflows, naming, logs, and verification checklist. |
| [`skills/dipe/LICENSE`](skills/dipe/LICENSE) & [`skills/dipe/NOTICE`](skills/dipe/NOTICE) | Skill-local license and mandatory attribution notices traveling with standalone installs. |
| [`skills/dipe/references/glossary_d002.md`](skills/dipe/references/glossary_d002.md) | Five-section active-only `docs/D002_Master_Index.md` glossary rules and `revise` workflow. |
| [`skills/dipe/references/request_archetypes.md`](skills/dipe/references/request_archetypes.md) | Sanity Test and Exploratory Feasibility Test (`DIPE-DD`) templates. |
| [`skills/dipe/references/concern_management.md`](skills/dipe/references/concern_management.md) | Centralized `C[N]` concern ledger (`[UE]`/`[AM]`/`[AP]`/`[AR]`). |
| [`skills/dipe/references/inter_project_dependencies.md`](skills/dipe/references/inter_project_dependencies.md) | `upstream/` and `downstream/` canonical dependency rules (local path or pinned remote URI). |
| [`skills/dipe/references/archiving_and_migration.md`](skills/dipe/references/archiving_and_migration.md) | `<folder>/archive/` ledger rules and backup-first legacy 4-repo Git migration. |
| `plugin.json` | Google Antigravity native plugin manifest *(optional bundle format)*. |
| `.claude-plugin/plugin.json` & `.claude-plugin/marketplace.json` | Standard compatibility manifests *(included unverified; not tested by the author)*. |
| `gemini-extension.json` | Standard compatibility manifest *(included unverified; not tested by the author)*. |

## Safety & `AS IS` Note

This methodology includes guidance for Git initialization and legacy repository consolidation. Always keep external backups before running repository migrations, maintain a baseline `.gitignore`, and review `git status --short` before committing. As stated in Sections 7–8 of [`LICENSE`](LICENSE), this Work is provided **"AS IS"** without warranties.

## Contributing & Security

- Contributions follow Apache-2.0 Section 5 plus DCO `Signed-off-by` — see [`CONTRIBUTING.md`](CONTRIBUTING.md).
- Report prompt-injection or workflow safety concerns privately to **`jagent@jay.software`** — see [`SECURITY.md`](SECURITY.md).

## License & Original Authorship

DIPE is permissively licensed for any use—including commercial and private
projects—under the **[Apache License, Version 2.0](LICENSE)**.

- **Original Author:** `jagent` (`https://jagent.jay.software`), permanently
  attached unless transferred by explicit signed written assignment.
- **Origin & Attribution:** You may not claim the original published DIPE
  skill package is your own work. Retain [`LICENSE`](LICENSE) and
  [`NOTICE`](NOTICE) in distributions, and clearly mark any modified files.
- **Trademarks:** Official naming and endorsement rules live in
  [`TRADEMARK.md`](TRADEMARK.md).
