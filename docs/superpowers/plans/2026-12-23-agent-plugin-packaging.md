# Agent Plugin Packaging Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Package the 16 skills in this repo as one Agent Plugins plugin, with a marketplace file for each supported tool, as 8 separate commits on one branch.

**Architecture:** Skills move to `skills/<name>/SKILL.md`. A root `plugin.json` follows Agent Plugins 1.1.0. Four small catalog files (Claude, Codex, Cursor, Gemini CLI) point each tool at the repo root. A standard-library Python script checks that all manifests and skills stay consistent.

**Tech Stack:** JSON manifests, Markdown, Python 3.12 standard library (`unittest`), `git`, Claude Code CLI 2.1.357, Node 24 (`npx skills`).

**Spec:** `docs/superpowers/specs/2026-12-23-agent-plugin-packaging-design.md`

## Global Constraints

- Plugin and marketplace name: `enterprise-ai-skills`. Version: `1.0.0`.
- Schema URL in `plugin.json`: `https://agent-plugins.org/schemas/1.1.0/plugin.schema.json`.
- Allowed top-level fields in `plugin.json`: `$schema`, `name`, `displayName`, `version`, `description`, `author`, `homepage`, `repository`, `license`, `privacyPolicyUrl`, `termsOfServiceUrl`, `keywords`, `extensions`. `author` may hold only `name`, `email`, `url`.
- Name rule: 1 to 64 characters of `a-z 0-9 - .`, no `--`, no `..`, starts and ends with a letter or digit. Claude Code rejects names that start with `claude-` or `anthropic-`.
- Each skill: `name` equals the folder name; `description` is 1 to 1024 characters.
- No email address in any file. No `mcp.json`, no `hooks.json`, no icon.
- Commits 1 to 7 use the slug `sruthir28/enterprise-ai-skills`. `author` is `Sruthi Reddy`. Marketplace `owner` is `Sruthi Reddy`. Commit 8 changes the slug to `EmadMokhtar/enterprise-ai-skills` and the marketplace `owner` to `Emad Mokhtar`. `author` stays `Sruthi Reddy`.
- Work on branch `feat/agent-plugin`. Use `git mv` for moves. Stage files by exact path; never `git add -A` (the `docs/` files stay untracked until Task 9).
- Conventional Commits subjects, lowercase. Every commit message ends with this trailer on its own line after a blank line: `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>`
- Do not push. Do not open a PR. Do not touch `~/.claude`.
- Scratch directory (call it `$SCRATCH`): `/private/tmp/claude-501/s/846507263482/scratchpad`. Shell state does not persist between commands, so set it in each command. Downloaded files and extracted archives stay there, never in the repo.
- Leave `gamma-automation/` content, `PRIVACY-meal-whoop.md`, `assets/`, `examples/` content and `LICENSE` alone, except the path fixes named in Task 2.

## Review Focus

Inputs and conditions the spec implies but no task would exercise by default. Each has a test in Task 6.

1. A `SKILL.md` saved with Windows line endings (`\r\n`) or a byte-order mark at the start: the checker must still read its frontmatter.
2. A `description` of exactly 1024 characters passes. One of 1025 fails.
3. A relative link that has a `#fragment`, or that points at a folder: the checker must treat it as valid when the target exists.
4. A version bumped in `plugin.json` but not in `gemini-extension.json`: the checker must fail.
5. Two different owners in `owner/enterprise-ai-skills` strings across the manifests and README: the checker must fail.

---

### Task 1: Branch and repair two skills (commit 1)

**Files:**
- Modify: `prioritization/SKILL.md` (add frontmatter at line 1)
- Create: `data-insights-simple/SKILL.md`, `data-insights-simple/scripts/analyze_data.py` (restored from `data-insights-simple.skill`, a zip file)

**Interfaces:**
- Produces: 16 folders that each hold a valid `SKILL.md`. Later tasks move them without editing them.

- [ ] **Step 1: Create the branch.** Run `git switch -c feat/agent-plugin`.
- [ ] **Step 2: Write the failing check.** Run this from the repo root. It prints `BAD` for any `*/SKILL.md` whose frontmatter `name` differs from its folder, and for any folder with no `SKILL.md`:
  ```bash
  python3 - <<'EOF'
  import pathlib
  for d in sorted(p for p in pathlib.Path('.').iterdir() if p.is_dir() and (p/'SKILL.md').exists() or p.name=='data-insights-simple'):
      f=d/'SKILL.md'
      head=f.read_text().split('\n---',1)[0] if f.exists() else ''
      print('ok ' if f'\nname: {d.name}' in head else 'BAD', d)
  EOF
  ```
  Expected: `BAD` for `prioritization` and `data-insights-simple`; `ok` for the other 14.
- [ ] **Step 3: Restore `data-insights-simple`.** Extract only missing files, never overwrite: `unzip -n data-insights-simple.skill -d .` (`-n` = never overwrite, `-d .` = extract here). Confirm that `data-insights-simple/README.md` is unchanged (`git status --short data-insights-simple`).
- [ ] **Step 4: Add frontmatter to `prioritization/SKILL.md`.** Insert a block with `name: prioritization` and a one-line `description` (under 1024 characters). The description says what the skill does (score and rank features and initiatives with RICE, Impact/Effort, Value/Complexity) and when to use it (a PM or team must choose what to build next). Leave the body unchanged.
- [ ] **Step 5: Re-run the check from Step 2.** Expected: 16 lines, all `ok`.
- [ ] **Step 6: Commit.**
  ```bash
  git add prioritization/SKILL.md data-insights-simple/SKILL.md data-insights-simple/scripts/analyze_data.py
  git commit -m "fix: add frontmatter to prioritization and restore data-insights-simple"
  ```
  Add the trailer from Global Constraints. Note for the handover: `data-insights-simple/README.md` says "5 key questions" but the restored `SKILL.md` says 7. Do not edit it.

---

### Task 2: Move skills into `skills/` (commit 2)

**Files:**
- Move: the 16 skill folders: `ai-use-case-scorer data-insights-simple decision-memo-builder deck-pipeline hypothesis-tree issue-tree-builder mckinsey-charts mckinsey-critic meeting-prep-kit prioritization scpr-framework stakeholder-map storyline-builder synthesis top-down-memo workshop-designer`
- Modify: `examples/which-sport-to-pick-up/build.py:15`, `gamma-automation/README.md` (links at lines 26 and 202 to 204), `README.md` (skill links), `.gitignore` (line `mckinsey-charts/test_output.pptx`)

**Interfaces:**
- Consumes: Task 1's 16 valid skill folders.
- Produces: `skills/<name>/SKILL.md` for all 16 names. Relative links between skills (`../mckinsey-charts/SKILL.md`) stay valid.

- [ ] **Step 1: Make the scratch Python environment.** `python3 -m venv $SCRATCH/venv && $SCRATCH/venv/bin/pip install -q python-pptx pandas numpy openpyxl jsonschema`. Expected: no error. (The machine has none of these packages.)
- [ ] **Step 2: Move the folders.** `mkdir skills`, then `git mv <name> skills/<name>` for each of the 16 names.
- [ ] **Step 3: Fix `build.py`.** Line 15 is `sys.path.insert(0, str(REPO_ROOT / "mckinsey-charts"))`. Change the path to `REPO_ROOT / "skills" / "mckinsey-charts"`.
- [ ] **Step 4: Fix links.** In `gamma-automation/README.md`, change each `](../<skill>/)` to `](../skills/<skill>/)`. In `README.md`, change each `](<skill>/SKILL.md)` to `](skills/<skill>/SKILL.md)`. In `.gitignore`, change `mckinsey-charts/test_output.pptx` to `skills/mckinsey-charts/test_output.pptx`. A `perl -pi -e` substitution works; check the result with `git diff`.
- [ ] **Step 5: Verify links.** Run a throwaway check: every relative `](...)` link in `README.md`, `gamma-automation/README.md` and `skills/*/SKILL.md` must point at an existing path. Expected: no missing targets.
- [ ] **Step 6: Verify code still runs.** From `skills/mckinsey-charts`, run `$SCRATCH/venv/bin/python test_charts.py`. Expected: exits 0 and writes `test_output.pptx` (ignored by git). From the repo root, run `$SCRATCH/venv/bin/python examples/which-sport-to-pick-up/build.py`. Expected: exits 0. If it rewrites tracked files such as `03-final-deck.pptx`, run `git checkout -- <file>` for each, so `git status --short examples` shows only `build.py`.
- [ ] **Step 7: Verify the installer sees all skills.** Run `npx -y skills add . --list` (`--list` shows skills without installing). Expected: 16 skill names. Record the output for the handover.
- [ ] **Step 8: Commit.**
  ```bash
  git add skills examples/which-sport-to-pick-up/build.py gamma-automation/README.md README.md .gitignore
  git commit -m "refactor: move skills into skills/"
  ```

---

### Task 3: Manifests and marketplace files (commit 3)

**Files:**
- Create: `plugin.json`, `.claude-plugin/marketplace.json`, `.agents/plugins/marketplace.json`, `.cursor-plugin/marketplace.json`, `gemini-extension.json`
- Possibly create: `.claude-plugin/plugin.json` (only if Step 5 shows Claude Code needs it)

**Interfaces:**
- Consumes: `skills/` from Task 2.
- Produces: five JSON files that agree on `name` = `enterprise-ai-skills` and `version` = `1.0.0` (version appears only in `plugin.json` and `gemini-extension.json`). Task 6 checks this.

- [ ] **Step 1: Get the schema and run the failing check.** `curl -fsSL https://agent-plugins.org/schemas/1.1.0/plugin.schema.json -o $SCRATCH/plugin.schema.json`. Then validate `plugin.json` with `$SCRATCH/venv/bin/python` and `jsonschema.validate(instance, schema)`. Expected now: `FileNotFoundError`.
- [ ] **Step 2: Create `plugin.json`** with these exact values: `$schema` (see Global Constraints), `name` `enterprise-ai-skills`, `displayName` `Enterprise AI Skills`, `version` `1.0.0`, `description` `16 consulting frameworks as agent skills: issue trees, hypothesis trees, decision memos, storylines, McKinsey-style charts and a four-agent deck pipeline.`, `author` `{"name": "Sruthi Reddy"}`, `homepage` and `repository` `https://github.com/sruthir28/enterprise-ai-skills`, `license` `MIT`, `keywords` (4 to 8 words you choose, such as `consulting`, `strategy`, `mckinsey`, `memo`, `slides`). Re-run the validation. Expected: no exception.
- [ ] **Step 3: Create `.claude-plugin/marketplace.json`.** Shape: `{"name": "enterprise-ai-skills", "owner": {"name": "Sruthi Reddy"}, "plugins": [{"name": "enterprise-ai-skills", "source": "./", "description": "<same sentence as plugin.json>"}]}`. No `version` field here.
- [ ] **Step 4: Create the other three files.**
  - `.cursor-plugin/marketplace.json`: same shape as the Claude file.
  - `gemini-extension.json`: `name`, `version` `1.0.0`, `description` only.
  - `.agents/plugins/marketplace.json` (Codex): one plugin entry with `policy.installation` `AVAILABLE`, `policy.authentication` `ON_INSTALL`, and a `category` (`Productivity`). Read https://developers.openai.com/plugins/build/plugins.md for the source form of a plugin at the repo root (the docs describe `"source": "url"`). If the page does not confirm one, use the `url` form with `https://github.com/sruthir28/enterprise-ai-skills.git` and record "Codex entry follows docs, untested" for the handover.
- [ ] **Step 5: Ask Claude Code to validate.** Run `claude plugin validate .`. Expected: pass. If it rejects the root `plugin.json` or reports a missing manifest, create `.claude-plugin/plugin.json` with `name`, `version`, `description`, `author` only, and re-run until it passes.
- [ ] **Step 6: Try a real install in a scratch config.** Run `CLAUDE_CONFIG_DIR=$SCRATCH/claude-cfg claude plugin marketplace add <absolute repo path>`, then `CLAUDE_CONFIG_DIR=$SCRATCH/claude-cfg claude plugin install enterprise-ai-skills@enterprise-ai-skills`, then `CLAUDE_CONFIG_DIR=$SCRATCH/claude-cfg claude plugin list`. Expected: the plugin is listed as installed. If the CLI asks to log in or wants to write outside `$SCRATCH`, stop and ask the owner. Never run these without `CLAUDE_CONFIG_DIR`.
- [ ] **Step 7: Commit.** `git add` the new JSON files by exact path, then `git commit -m "feat: add agent plugin manifest and tool marketplaces"`.

---

### Task 4: Install-location notes (commit 4)

**Files:**
- Modify: `skills/mckinsey-charts/SKILL.md` (before line 31's code block, `from charts import ...`), `skills/data-insights-simple/SKILL.md` (before the `python scripts/analyze_data.py` block), `skills/deck-pipeline/SKILL.md` (after the "Tools the Builder uses" list)

**Interfaces:**
- Consumes: `skills/` layout from Task 2.
- Produces: a blockquote starting `> **Install note:**` in each of the three files.

- [ ] **Step 1: Write the failing check.** `grep -L '^> \*\*Install note:\*\*' skills/mckinsey-charts/SKILL.md skills/data-insights-simple/SKILL.md skills/deck-pipeline/SKILL.md`. Expected: all three paths printed (the note is missing).
- [ ] **Step 2: Find the packages.** Run `grep -nE '^(import|from) |ExcelWriter|to_excel' skills/data-insights-simple/scripts/analyze_data.py skills/mckinsey-charts/charts.py`. Use the result for the package lists. Expected: `python-pptx` for charts; `pandas`, `numpy` and `openpyxl` (if `to_excel` or `ExcelWriter` appears) for data insights.
- [ ] **Step 3: Add the notes.** Each note has at most 4 lines.
  - `mckinsey-charts` and `data-insights-simple`: run the code from the folder that holds this `SKILL.md`, and name the packages to install.
  - `deck-pipeline`: this skill also uses `mckinsey-charts` and `mckinsey-critic`; install the whole plugin.
- [ ] **Step 4: Re-run Step 1.** Expected: no output.
- [ ] **Step 5: Commit.** `git add` the three files, then `git commit -m "feat: add install-location notes to code-running skills"`.

---

### Task 5: README install section (commit 5)

**Files:**
- Modify: `README.md` (header count, "Latest update" untouched, the "Install" section at lines 45 to 55, the sentence at line 3)

**Interfaces:**
- Consumes: manifests from Task 3 and test results from Tasks 2 and 3.
- Produces: README text that uses the slug `sruthir28/enterprise-ai-skills` and links every skill as `skills/<name>/SKILL.md`.

- [ ] **Step 1: Write the failing check.** `grep -nE '\.skill|13 ' README.md`. Expected: matches at lines 3 and 48 (the old count and the `.skill` bullet).
- [ ] **Step 2: Rewrite the "Install" section.** One row per tool, using these commands (slug as in Global Constraints):

  | Tool | Command or steps |
  |---|---|
  | Claude Code | `/plugin marketplace add sruthir28/enterprise-ai-skills`, then `/plugin install enterprise-ai-skills@enterprise-ai-skills` |
  | claude.ai, Claude Desktop | Customize, Plugins, Add marketplace, `sruthir28/enterprise-ai-skills` |
  | Codex | `codex plugin marketplace add sruthir28/enterprise-ai-skills`, then `/plugins` |
  | ChatGPT desktop | Add the repo's marketplace file as a local marketplace (desktop app only; needs a local copy) |
  | GitHub Copilot | `copilot plugin install sruthir28/enterprise-ai-skills` |
  | Cursor | Customize, From GitHub Repository |
  | Gemini CLI | `gemini extensions install https://github.com/sruthir28/enterprise-ai-skills` |
  | OpenCode and about 70 other agents | `npx skills add sruthir28/enterprise-ai-skills -a opencode` |

  Keep the "copy `SKILL.md` into any LLM" line. Add one sentence: `deck-pipeline` needs `mckinsey-charts` and `mckinsey-critic`, so install the whole plugin. Add a "Tested with" sentence that names only what Tasks 2 and 3 really verified (Claude Code validate and install, the `skills` CLI list). Say the other tools follow their documentation and were not tested. Do not mention `.skill` files anywhere.
- [ ] **Step 3: Fix the count and the clone line.** Change "13" to "16" in lines 3 and 121. Remove the `git clone` block, or keep it only as "for contributors".
- [ ] **Step 4: Re-run Step 1.** Expected: no `.skill` and no "13 " in `README.md`. Re-run the link check from Task 2 Step 5. Expected: no missing targets.
- [ ] **Step 5: Commit.** `git add README.md`, then `git commit -m "docs: rewrite install section for marketplaces"`.

---

### Task 6: Packaging check script (commit 6)

**Files:**
- Create: `scripts/check_packaging.py`, `scripts/test_check_packaging.py`

**Interfaces:**
- Consumes: the whole tree from Tasks 1 to 5.
- Produces (all in `scripts/check_packaging.py`, standard library only; each `check_*` returns a list of error strings, empty when fine):
  - `parse_frontmatter(text: str) -> dict[str, str] | None`: reads a leading `---` block of single-line `key: value` pairs; handles `\r\n` and a leading BOM; strips matching quotes; returns `None` when there is no closed block.
  - `check_skills(skills_dir: Path) -> list[str]`: for each child folder, require `SKILL.md`, frontmatter, `name` equal to the folder name and matching `^[a-z0-9]+(-[a-z0-9]+)*$` with at most 64 characters, `description` of 1 to 1024 characters.
  - `check_plugin_fields(plugin: dict) -> list[str]`: only the allowed top-level fields; `$schema` and `name` present; `$schema` equals the 1.1.0 URL.
  - `check_manifests(root: Path) -> list[str]`: the five files parse; `name` equal everywhere; `version` equal in `plugin.json` and `gemini-extension.json` (and in any other manifest that has one).
  - `check_slug(root: Path) -> list[str]`: collect every `<owner>/enterprise-ai-skills` string in `README.md` and the manifests; fail when more than one owner appears.
  - `check_links(root: Path) -> list[str]`: every relative `](path)` link in `README.md` and `skills/*/SKILL.md` resolves, ignoring `http(s):`, `mailto:` and `#` links and stripping `#fragments`.
  - `check_readme_lists_skills(root: Path) -> list[str]`: every `skills/<name>` appears in `README.md` as `skills/<name>/SKILL.md`.
  - `main(argv: list[str] | None = None) -> int`: takes an optional root path (default: the repo root, two levels above the file). It runs `check_skills` (on `<root>/skills`), `check_manifests`, `check_slug`, `check_links` and `check_readme_lists_skills`. `check_manifests` also calls `check_plugin_fields` on `plugin.json`. It prints one line per error and returns 1 if any error, else 0.

- [ ] **Step 1: Write the failing tests** in `scripts/test_check_packaging.py` using `unittest` and `tempfile`. Test names and assertions:
  - `test_frontmatter_reads_crlf_and_bom`: `parse_frontmatter("\ufeff---\r\nname: a\r\ndescription: b\r\n---\r\n")` equals `{"name": "a", "description": "b"}`. (Review Focus 1)
  - `test_frontmatter_unclosed_returns_none`.
  - `test_description_boundary`: 1024 characters gives no error; 1025 gives exactly one error that mentions `description`. (Review Focus 2)
  - `test_name_must_match_folder`: folder `a`, `name: b` gives an error.
  - `test_folder_without_skill_md_is_reported`.
  - `test_unknown_plugin_field_reported`: `{"$schema": <url>, "name": "x", "hooks": {}}` gives an error naming `hooks`.
  - `test_version_drift_reported`: `plugin.json` says `1.0.0`, `gemini-extension.json` says `1.0.1`; `check_manifests` returns an error. (Review Focus 4)
  - `test_mixed_owners_reported`: README has `a/enterprise-ai-skills` and `plugin.json` has `b/enterprise-ai-skills`; `check_slug` returns an error. (Review Focus 5)
  - `test_link_with_fragment_and_folder_ok`: `](../other/SKILL.md#intro)` and `](../other/)` both resolve when the target exists; a link to a missing file is reported. (Review Focus 3)
  - `test_readme_missing_skill_reported`.
- [ ] **Step 2: Run them and watch them fail.** `python3 -m unittest scripts/test_check_packaging.py -v`. Expected: `ModuleNotFoundError` or import errors for `check_packaging`.
- [ ] **Step 3: Implement `scripts/check_packaging.py`** with the signatures above. Use only `json`, `pathlib`, `re`, `sys`.
- [ ] **Step 4: Run the tests.** Same command. Expected: all pass.
- [ ] **Step 5: Run the script on the real repo.** `python3 scripts/check_packaging.py`. Expected: no output, exit code 0 (`echo $?` prints `0`). Fix real errors it finds in the repo, not the script, unless a test shows the script is wrong.
- [ ] **Step 6: Commit.** `git add scripts/check_packaging.py scripts/test_check_packaging.py`, then `git commit -m "chore: add packaging check script"`.

---

### Task 7: Remove stale `.skill` bundles (commit 7)

**Files:**
- Delete: `data-insights-simple.skill`, `deck-pipeline.skill`, `issue-tree-builder.skill`, `mckinsey-critic.skill`, `scpr-framework.skill`, `storyline-builder.skill`

- [ ] **Step 1: Write the failing check.** `git ls-files '*.skill'`. Expected: the six paths.
- [ ] **Step 2: Delete them.** `git rm` the six files.
- [ ] **Step 3: Re-run Step 1 and the checker.** Expected: no `.skill` paths; `python3 scripts/check_packaging.py` exits 0.
- [ ] **Step 4: Commit.** `git commit -m "chore: remove stale .skill bundles"`. The body says: the marketplace replaces them, two were plain text and not valid zip files, and a maintainer can drop this commit.

---

### Task 8: Point repo URLs at the fork (commit 8, fork release only)

**Files:**
- Modify: `README.md`, `plugin.json`, `.claude-plugin/marketplace.json`, `.agents/plugins/marketplace.json`, `.cursor-plugin/marketplace.json`, `gemini-extension.json` (only where `sruthir28` or the marketplace owner appears)

- [ ] **Step 1: Write the failing check.** `git grep -n sruthir28 -- README.md plugin.json .claude-plugin .agents .cursor-plugin gemini-extension.json`. Expected: matches.
- [ ] **Step 2: Replace the slug.** Change `sruthir28/enterprise-ai-skills` to `EmadMokhtar/enterprise-ai-skills` in those files. Change the marketplace `owner.name` in the three marketplace files from `Sruthi Reddy` to `Emad Mokhtar`. Leave `plugin.json` `author` as `Sruthi Reddy`. Leave the README credit line as it is.
- [ ] **Step 3: Verify.** Re-run Step 1. Expected: no matches in those files. `python3 scripts/check_packaging.py` exits 0. `git diff --stat` shows only the files listed above.
- [ ] **Step 4: Commit.** `git commit -m "chore: point repo urls at the fork"`. The body says: fork release only; leave this commit out of the upstream PRs.

---

### Task 9: Commit the design and plan documents (fork only)

**Files:**
- Add: `docs/superpowers/specs/2026-12-23-agent-plugin-packaging-design.md`, `docs/superpowers/plans/2026-12-23-agent-plugin-packaging.md`

- [ ] **Step 1: Commit them.** `git add docs/superpowers`, then `git commit -m "docs: add packaging design and plan"`. Leave this commit out of the upstream PRs.

---

### Task 10: Final verification and handover (no commit)

**Files:** none changed.

- [ ] **Step 1: Run every check once more on the final tree.** Expected result for each:
  - `$SCRATCH/venv/bin/python -c` schema validation of `plugin.json` against `$SCRATCH/plugin.schema.json`: no exception.
  - `claude plugin validate .`: pass.
  - `npx -y skills add . --list`: 16 skills.
  - `python3 -m unittest scripts/test_check_packaging.py`: all pass.
  - `python3 scripts/check_packaging.py`: exit 0.
  - `cd skills/mckinsey-charts && $SCRATCH/venv/bin/python test_charts.py`: exit 0.
  - `git status --short`: clean; `git log --oneline main..HEAD`: 9 commits in the order of Tasks 1 to 9.
- [ ] **Step 2: Report to the owner.** One list of what was tested (Claude Code validate and a scratch install, the `skills` CLI listing) and what was not (Codex, ChatGPT, Cursor, Gemini CLI, Copilot, claude.ai). Include: the README/SKILL "5 vs 7 questions" mismatch in `data-insights-simple`; the Codex source form used; whether `.claude-plugin/plugin.json` was needed; the three install-location notes. Say that nothing was pushed. Give the cherry-pick plan for the upstream PRs: PR 1 = commit 1; PR 2 = commits 2 to 7; skip commits 8 and 9.
