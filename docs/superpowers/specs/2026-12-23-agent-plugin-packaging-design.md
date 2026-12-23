# Package enterprise-ai-skills as a multi-tool agent plugin

Date: 2026-12-23
Status: draft with the owner's answers included, waiting for approval
Size: project

## Intent and why

This repo holds 16 consulting "skills" (folders with a `SKILL.md` file that an AI agent reads). Today a person must clone the repo or download a `.skill` file by hand.

The owner wants anyone to install the skills from a marketplace (a catalog the tool can add by repo name) into their own agent, without cloning. The tools named are Claude, ChatGPT and OpenCode, "etc.". The packaging must follow the Agent Plugins standard (https://agent-plugins.org, spec v1.1.0).

There are two deliveries:

1. **Now:** release from the owner's fork, `EmadMokhtar/enterprise-ai-skills`, so the owner can use it today.
2. **Main goal:** contribute the same work back to the original repo, `sruthir28/enterprise-ai-skills` (MIT, last push 2026-09-01), as pull requests. The original author is Sruthi Reddy. The pull requests must be easy for the maintainer to review and accept.

## Goals

- One repo that installs as a plugin in Claude Code, claude.ai, Codex, ChatGPT desktop, Copilot, Cursor and Gemini CLI, with one add command per tool.
- OpenCode and about 70 other agents can install through the `skills` CLI (`npx skills add owner/repo`).
- The root `plugin.json` is valid against the Agent Plugins 1.1.0 schema.
- Every skill is valid under the Agent Skills spec (https://agentskills.io/specification).
- One source of truth for skill text: `skills/<name>/SKILL.md`. No copies.
- A check script that fails when the manifests disagree with each other or with the skills.

## Non-goals

- No new skills. No rewriting of skill content. The only content edits are the two repairs and the short install-location notes below.
- No `mcp.json` or `hooks.json`. The repo has no MCP servers or hooks. The standard allows a missing file.
- No submission to public directories (claude.ai directory, ChatGPT directory, Cursor marketplace, Gemini gallery). The owner does those by hand. The README may link to the forms.
- No CI (continuous integration) setup. A follow-up can run the check script on every push.
- No plugin icon in this change. The standard says an icon "SHOULD" exist, not "MUST".

## Anti-goals (failure even if it technically works)

- A plugin that installs but whose skills have broken relative links or imports.
- Five manifest files that say different names or versions.
- Claiming a tool works when it was not tested. The README and the handover must say which tools were tested and which were not.

## Constraints

- The standard fixes the locations: `plugin.json` at the repo root, skills in `skills/<name>/SKILL.md` (immediate children only), `mcp.json` and `hooks.json` at the root. `plugin.json` has a closed schema. Only these top-level fields are allowed: `$schema`, `name`, `displayName`, `version`, `description`, `author`, `homepage`, `repository`, `license`, `privacyPolicyUrl`, `termsOfServiceUrl`, `keywords`, `extensions`.
- Plugin name: 1 to 64 characters, `a-z 0-9 - .` only, no `--`, no `..`, starts and ends with a letter or digit.
- The standard says nothing about install sources or marketplaces. Each tool has its own catalog file. These claims come from an agent that read official docs on 2026-12-23. Parts are unverified (see the last section).
- Claude Code rejects plugin names that start with `claude-` or `anthropic-`. The marketplace name `agent-skills` is reserved.
- `assets/` is reserved by the standard for portable assets such as `assets/icon.png`. The repo's `assets/` folder holds README media and a build script.
- The licence is MIT, copyright "Sruthi Reddy" (2025). All 35 commits are by Sruthi Reddy. The README credits "Sruthi Chintakunta". The remote is `github.com/EmadMokhtar/enterprise-ai-skills`, a GitHub fork of `sruthir28/enterprise-ai-skills`.
- Upstream has one open PR (#2, from a third party). It edits `mckinsey-charts/charts.py`. Moving that folder to `skills/` can conflict with it. Git usually follows a rename, so the risk is low. Mention it in the PR text.
- Upstream also holds `gamma-automation/` and `PRIVACY-meal-whoop.md`. Both are the maintainer's own files, so leave them alone.
- Do not put the owner's email address in any published file without asking.

## Approaches considered

- **A. One portable package and one shared catalog.** Skills in `skills/`, root `plugin.json`, `.claude-plugin/marketplace.json`, README install steps. Fewest files. Cursor and Gemini CLI are not covered by name.
- **B. A, plus one native file for each remaining tool.** Adds `.agents/plugins/marketplace.json` (Codex), `.cursor-plugin/marketplace.json` (Cursor) and `gemini-extension.json` (Gemini CLI). Widest reach. More files that can drift apart.
- **C. Standard only.** Root `plugin.json` and `skills/`, no catalog. Claude Code and claude.ai would have nothing to add as a marketplace. This misses the goal.

**Chosen: B**, by the owner. The drift risk of B is handled by the check script.

## Design

### Target layout

```text
enterprise-ai-skills/
├── plugin.json                         Agent Plugins 1.1.0 manifest
├── .claude-plugin/
│   └── marketplace.json                Claude Code, claude.ai, and tools that read this format
├── .agents/plugins/marketplace.json    Codex
├── .cursor-plugin/marketplace.json     Cursor
├── gemini-extension.json               Gemini CLI
├── skills/                             16 skill folders, moved with `git mv`
│   ├── ai-use-case-scorer/SKILL.md
│   ├── data-insights-simple/{SKILL.md, scripts/analyze_data.py, README.md}
│   ├── mckinsey-charts/{SKILL.md, charts.py, test_charts.py}
│   └── ... (13 more)
├── scripts/check_packaging.py          consistency check, Python standard library only
├── examples/  assets/  gamma-automation/  README.md  LICENSE   (stay where they are)
```

### Manifests

All five manifests use the same name `enterprise-ai-skills` and the same version `1.0.0`.

- `plugin.json`: `$schema` = `https://agent-plugins.org/schemas/1.1.0/plugin.schema.json`, name, displayName, version, description, author, homepage, repository, license `MIT`, keywords.
- `.claude-plugin/marketplace.json`: marketplace `name` `enterprise-ai-skills`, `owner`, one plugin entry with `source: "./"` (the repo root).
- `.agents/plugins/marketplace.json`: one entry with `policy.installation` `AVAILABLE`, `policy.authentication` `ON_INSTALL`, a `category`, and the source form Codex documents for a plugin at a repo root.
- `.cursor-plugin/marketplace.json`: `name`, `owner`, `plugins[{name, source}]`.
- `gemini-extension.json`: `name`, `version`, `description`. The GitHub repo also needs the topic `gemini-cli-extension` (owner action).

### Repairs to existing skills

1. `prioritization/SKILL.md` has no frontmatter. Add `name: prioritization` and a `description` that says what it does and when to use it. Keep the body as it is.
2. `data-insights-simple/` has only a README. Restore `SKILL.md` and `scripts/analyze_data.py` from `data-insights-simple.skill` (a zip file). Check the zip content against the README first.

### Install-location notes (my call)

After an install, the agent's current directory is the user's project, not the skill's folder. Skills that run code or link to other skills can break. The fix is small and changes no skill logic:

- `mckinsey-charts/SKILL.md` and `data-insights-simple/SKILL.md` (and any other skill that runs code; the builder greps for them): add at most 4 lines near the first code step. They say: run from this skill's folder (the folder that holds this `SKILL.md`), and list the Python packages needed (`python-pptx`; `pandas`, `openpyxl`).
- `deck-pipeline/SKILL.md`: add one line saying it also uses `mckinsey-charts` and `mckinsey-critic`, so install the whole plugin.
- The README says the same for single-skill installs (`npx skills add -s <skill>`).
- The check script verifies that every relative link in a `SKILL.md` points to a file that exists.

### Path fixes after the move

- `examples/which-sport-to-pick-up/build.py` line 15 adds `REPO_ROOT / "mckinsey-charts"` to `sys.path`. Change it to `REPO_ROOT / "skills" / "mckinsey-charts"`.
- `gamma-automation/README.md` links to `../storyline-builder/` and similar. Update to `../skills/...`.
- Links between skills (`../mckinsey-charts/SKILL.md`) stay valid, because the skills move together.
- The README links to each skill. Update them to `skills/<name>/SKILL.md`.

### README changes

- Replace the "Install" section. Give one add command per tool (see the table below). Keep the "copy SKILL.md into any LLM" option.
- Fix the skill count (16, not 13) and the clone URL.
- Say which tools were tested and which follow the docs only.

| Tool | Command or steps (verify against docs while building) |
|---|---|
| Claude Code | `/plugin marketplace add EmadMokhtar/enterprise-ai-skills`, then `/plugin install enterprise-ai-skills@enterprise-ai-skills` |
| claude.ai, Claude Desktop | Customize, Plugins, Add marketplace, `EmadMokhtar/enterprise-ai-skills` |
| Codex | `codex plugin marketplace add EmadMokhtar/enterprise-ai-skills`, then `/plugins` |
| ChatGPT desktop | Add the repo as a local marketplace (see docs) |
| GitHub Copilot | `copilot plugin install EmadMokhtar/enterprise-ai-skills` |
| Cursor | Customize, From GitHub Repository |
| Gemini CLI | `gemini extensions install https://github.com/EmadMokhtar/enterprise-ai-skills` |
| OpenCode and others | `npx skills add EmadMokhtar/enterprise-ai-skills -a opencode` |

### Check script (`scripts/check_packaging.py`)

Python standard library only. It exits with a non-zero code when any rule fails:

- Every folder in `skills/` has a `SKILL.md` with frontmatter. `name` equals the folder name. `description` is 1 to 1024 characters.
- All five manifests parse as JSON and use the same name and version.
- `plugin.json` has only the allowed top-level fields.
- No skill folder is missing from the README table.

### Verification the builder must run

1. Validate `plugin.json` against the schema at the 1.1.0 URL. Save a copy in the scratchpad. Do not commit it.
2. Run `claude plugin validate .` (Claude Code is installed on this machine). Find out whether Claude Code accepts a root `plugin.json` next to `.claude-plugin/marketplace.json`. If it does not, add a minimal `.claude-plugin/plugin.json`.
3. Run `npx skills add . --list`. All 16 skills must appear.
4. Run `scripts/check_packaging.py`, `skills/mckinsey-charts/test_charts.py`, and `examples/which-sport-to-pick-up/build.py`.
5. Test an install from the local folder in Claude Code. Use a scratch config directory, not the owner's real one. Ask first if that is not possible.
6. Codex, ChatGPT, Cursor, Gemini CLI and Copilot cannot be tested here. Write that down in the handover.

## Delivery: fork release and upstream pull requests

The work is built on one branch, `feat/agent-plugin`, as separate commits. Each commit uses a Conventional Commits message. The order is chosen so that the maintainer can take any prefix:

1. `fix: add frontmatter to prioritization and restore data-insights-simple` (small, no move, easy to accept alone)
2. `refactor: move skills into skills/` (only `git mv` plus the path fixes)
3. `feat: add Agent Plugins manifest and tool marketplaces`
4. `feat: add install-location notes to code-running skills`
5. `docs: rewrite install section for marketplaces`
6. `chore: add packaging check script`
7. `chore: remove stale .skill bundles` (the owner chose marketplace only; the maintainer can drop this commit)
8. `chore: point repo URLs at the fork` (fork release only, not in the upstream PR)

Upstream PRs, in this order: PR 1 = commit 1 alone. PR 2 = commits 2 to 7. Both use Conventional Commits titles. The PR text mentions open PR #2 and says commit 7 is optional.

**Repo slug.** The repo name `owner/repo` appears in `plugin.json` (`repository`, `homepage`), the marketplace `owner` fields, the README install commands, and `gemini-extension.json` if it carries a URL. The check script confirms that all of these use one slug. Commits 1 to 7 use the upstream slug `sruthir28/enterprise-ai-skills`. Commit 8 swaps it to `EmadMokhtar/enterprise-ai-skills` for the fork release.

**Names.** `author` is Sruthi Reddy in every manifest, because the licence says so. The marketplace `owner` is Sruthi Reddy in commits 1 to 7 and Emad Mokhtar in commit 8. No email addresses.

**README.** It does not mention `.skill` files at all, so it stays correct whether or not commit 7 is accepted.

## My calls (the owner can overrule)

- Plugin and marketplace name: `enterprise-ai-skills`. Version: `1.0.0`.
- The six `.skill` files are deleted in their own commit. They are stale upload bundles, and two of them (`deck-pipeline.skill`, `mckinsey-critic.skill`) are plain text, not zip files.
- `PRIVACY-meal-whoop.md` and `gamma-automation/` stay where they are. They are not in `skills/`, so no tool discovers them as skills.
- Allow the small install-location notes above, so skills still work after an install. This settles the conflict between the anti-goal and the non-goals.
- Use `git mv` so the file history follows each skill.
- No email address goes into any manifest. `author` and `owner` carry a name and optional URL only.
- Make the commits on the branch. Do not push, and do not open a PR, until the owner says so.
- README media in `assets/` stays. No icon file is added.

## Decisions from the owner

- Install route: **marketplace only**. The `.skill` files are deleted, with no fallback.
- The fork release comes first. The main goal is the contribution to the original repo.
- Author and marketplace owner: the owner did not name a name. The design above follows from the contribution goal. Treat it as my call, open to correction.

## Left to the builder

- Marketplace descriptions, keywords and the Codex `category` value.
- The exact Codex source syntax for a plugin at a repo root.
- Wording of the README install section.
- Whether `scripts/check_packaging.py` also checks the README table.

## Unverified claims (from the docs research)

- Claude Code behaviour with a root `plugin.json`. Test it (step 2 above).
- A Codex marketplace entry that points at the repo root.
- A Cursor import of a single-plugin repo. The Cursor docs now redirect to a rebrand ("Grok Build").
- A consumer "add from GitHub" flow in ChatGPT web. The documented routes are the desktop app with a local marketplace, a ZIP submission, or a workspace admin import.
- Gemini CLI `skills install` on a repo with many skills.
- Gemini CLI was replaced by Antigravity CLI for some users on 2026-06-18. Antigravity reads a root `plugin.json` (`agy plugin install <github-url>`).
