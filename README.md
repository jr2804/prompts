# prompts

[![CI](https://github.com/jr2804/prompts/actions/workflows/ci.yml/badge.svg)](https://github.com/jr2804/prompts/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.14+](https://img.shields.io/badge/Python-3.14%2B-3776AB.svg)](pyproject.toml)

<!-- BANNER: 21:9 hero image, centered, width=100% -->

`prompts` is a curated, agent-neutral collection of skills, commands,
instructions, and agent prompt templates for AI coding assistants. It is for
developers who use coding agents across projects and would rather install a
maintained prompt library than hand-write (and re-debug) the same
instructions, workflows, and guardrails in every repository. Because the
content is versioned, spec-validated, and installable as a unit, a prompt
improvement lands here once and every project that installs it gets the fix —
instead of each project carrying its own drifting copy.

- **Tested inventory** — 56 skills under `skills/` (each with a `SKILL.md`),
  9 commands under `commands/`, and 4 reusable subagent prompt templates;
  see the [content map](#content-map) for the full list.
- **Agent-neutral by contract** — skill text must not name a specific agent
  or vendor API; the rules and audit checklist live in
  [`skills/AGENTS.md`](skills/AGENTS.md).
- **Spec-validated** — skills conform to the
  [Agent Skills Specification](https://agentskills.io/specification), and CI
  validates `python-ultimate` with `skills-ref` on every push
  (`.github/workflows/ci.yml`).
- **Two install paths** — the whole library via
  [saddle-cli](https://saddle.sh/) (pinned as `npm:saddle-cli` in
  [`.config/mise/config.toml`](.config/mise/config.toml)), or individual
  skills via the `skills` CLI (`mise run add-skills`).
- **Scripts with contracts** — helper scripts declare their own dependencies
  with inline script metadata, and the `python-ultimate` scanner's contract
  tests (22 tests) run in CI and locally.

## Example

```bash
git clone https://github.com/jr2804/prompts.git
cd prompts
uvx --from skills-ref agentskills validate skills/development/python-ultimate
```

```text
Valid skill: skills/development/python-ultimate
```

## Quick start

1. Install `mise` (the toolchain manager this repo uses), if you don't have it:

   ```bash
   curl -fsSL https://mise.sh/install | sh
   ```

   On Windows: `iwr -useb https://mise.sh/install | iex`.

2. Clone this repository:

   ```bash
   git clone https://github.com/jr2804/prompts.git
   cd prompts
   mise install
   ```

3. Preview what the installer would link, then install the whole library:

   ```bash
   bunx saddle-cli --dry-run
   bunx saddle-cli
   ```

   Follow the interactive prompts. Saddle reads its source root and rules
   from `~/.config/saddle/` (`config.yaml` plus per-tool rule files such as
   `rules/opencode.yaml`); adjust `sourceRoot` there if the preview says no
   profiles are available. Use `--check` later to verify the installed
   symlinks are still in sync, and `--uninstall` to remove them.

4. Prefer picking individual skills? Install only the ones you want:

   ```bash
   bunx skills add jr2804/prompts -a universal -y -s python-ultimate -s pdf
   ```

   `mise run add-skills` installs this repo's curated default set the same
   way.

5. Verify the result:

   ```bash
   uvx --from skills-ref agentskills validate skills/development/python-ultimate
   # Valid skill: skills/development/python-ultimate
   ```

### What you get

Installing the library links three kinds of content into your agent tool's
configuration (paths vary per tool; see the saddle rule files):

| Source in this repo | Installed as | Purpose |
| ------------------- | ------------ | ------- |
| `skills/<family>/<skill>/` | agent skills | Task-triggered expertise (coding standards, document handling, SDO drafting, …) |
| `commands/*.md` | slash commands | One-shot, on-demand workflows (issue triage, planning, lint/test runs) |
| `instructions/commit-instructions.md` | reference instructions | Commit-message format: gitmoji + conventional-commit subject |

## Contents

- [Quick start](#quick-start)
- [Content map](#content-map)
  - [Skills](#skills)
  - [Commands](#commands)
  - [Agents and prompt templates](#agents-and-prompt-templates)
  - [Instructions](#instructions)
- [AGENTS.md / DOX hierarchy](#agentsmd--dox-hierarchy)
- [Development](#development)
- [Related projects and references](#related-projects-and-references)
- [License, contributing, and support](#license-contributing-and-support)

## Content map

### Skills

Skills are grouped by family directory under `skills/`. Each skill's own
`SKILL.md` is the canonical description — open it for triggers, references,
and helper scripts before relying on a one-line summary here.

| Family (`skills/…`) | Count | Skills | Covers |
| ------------------- | ----- | ------ | ------ |
| `development/` | 9 | `coding-discipline`, `code-deduplication`, `output-quality`, `python-ultimate`, `agentic-coding`, `using-git-worktrees`, `dispatching-parallel-agents`, `subagent-driven-development`, `requesting-code-review` | Behavioral rigor, anti-duplication, anti-slop output, Python standards, and agent-assisted development workflows |
| `documents/` | 7 | `docx`, `docx-svg`, `pdf`, `pptx`, `xlsx`, `docling-document-intelligence`, `scientific-figures` | Creating, reading, and converting Office/PDF documents; embedding SVG in `.docx`; document intelligence pipelines; publication figures |
| `standards/` | 22 | `3gpp-basics`, `3gpp-change-request`, `3gpp-drafting`, `3gpp-meetings`, `3gpp-portal-authentication`, `3gpp-releases`, `3gpp-specifications`, `3gpp-tdocs`, `3gpp-working-groups`, `etsi-basics`, `etsi-drafting`, `etsi-spec`, `itut-basics`, `itut-contributions`, `itut-drafting`, `itut-patents`, `itut-recommendations`, `sdo-docx-formatting`, `sdo-docx-operations`, `sdo-project-setup`, `sdo-writing-conventions`, `sdo-writing-style` | Drafting formal standards documents for 3GPP, ETSI, and ITU-T: organization basics, meetings, TDocs/contributions, drafting conventions, and `.docx` formatting |
| `database/` | 2 | `database-schema`, `sqlmodel` | Generating database schemas (PostgreSQL, MongoDB, SQLite, …) with migrations/relations; SQLModel + SQLAlchemy patterns for FastAPI |
| `tools/` | 7 | `beads`, `cli-cytoscnpy`, `cli-vstash`, `mise`, `ripgrep`, `rtk`, `tea` | CLI workflows: beads issue tracking, CytoScnPy code metrics, vstash document memory, mise, ripgrep, rtk token optimization, Gitea via `tea` |
| `mcp-servers/` | 5 | `mcp-cytoscnpy`, `mcp-desktop-commander`, `mcp-grepai`, `mcp-sequential-thinking`, `mcp-vstash` | MCP server integrations: CytoScnPy metrics, desktop/file operations, semantic code search, sequential thinking, vstash memory |
| `skill-tools/` | 2 | `skill-creator`, `skill-reviewer` | Creating/validating new skills and reviewing existing ones against the spec |
| `documentation/` | 1 | `documentation-standards` | Universal documentation standards and best practices |
| `misc/` | 1 | `prompt-engineering` | Writing commands, hooks, skills, and subagent prompts |

### Commands

Slash commands live in `commands/`; each file's frontmatter `description` is
the canonical summary.

| Command | File | Purpose |
| ------- | ---- | ------- |
| `beads-consolidate` | `commands/beads-consolidate.md` | Consolidate and evaluate all beads issues — close or refresh stale ones, merge duplicates, sort under epics |
| `beads-start-work` | `commands/beads-start-work.md` | Start the most urgent release-relevant beads issue and keep the tracker accurate afterwards |
| `commit-groups` | `commands/commit-groups.md` | Group uncommitted changes into logical changesets and commit each with a project-style message |
| `create-plan-md` | `commands/create-plan-md.md` | Create a `PLAN.md` for medium-complexity features, collecting inputs first |
| `create-skill-from-url` | `commands/create-skill-from-url.md` | Generate a skill from a documentation site, GitHub repo, PDF, or local codebase (via Skill Seekers) |
| `onboarding` | `commands/onboarding-new-agent-session.md` | Initialize a new agent session: read `AGENTS.md`, learn the codebase, tools, MCP servers, and skills |
| `py-lint` | `commands/py-lint.md` | Run a Python linter and report errors and style issues |
| `py-run-tests` | `commands/py-run-tests.md` | Run Python tests with pytest and report the results |
| `resolve-upstream-issues` | `commands/resolve-upstream-issues.md` | Triage and resolve open issues in upstream repositories (GitHub, GitLab, Forgejo/Codeberg, Gitea), closing when confident |

### Agents and prompt templates

There is no standalone `agents/` directory in this repo. Agent behaviour is
shipped as reusable prompt templates inside the skills that use them:

| Template | Location | Purpose |
| -------- | -------- | ------- |
| Code reviewer prompt | `skills/development/agentic-coding/requesting-code-review/code-reviewer.md` | Review code changes for production readiness |
| Implementer prompt | `skills/development/agentic-coding/subagent-driven-development/implementer-prompt.md` | Brief for an implementer subagent |
| Spec reviewer prompt | `skills/development/agentic-coding/subagent-driven-development/spec-reviewer-prompt.md` | Verify the implementer built what was requested — nothing more, nothing less |
| Code quality reviewer prompt | `skills/development/agentic-coding/subagent-driven-development/code-quality-reviewer-prompt.md` | Verify the implementation is well-built: clean, tested, maintainable |
| `AGENTS.md` template (SDO projects) | `skills/standards/sdo-project-setup/references/AGENTS-template.md` | Copy-to-root agent guide template for standards-drafting projects |
| Universal project prompt (SDO) | `skills/standards/sdo-project-setup/references/universal-project-prompt.md` | Single setup/continuation prompt with per-SDO autodetection |

### Instructions

- [`instructions/commit-instructions.md`](instructions/commit-instructions.md)
  — commit-message format: gitmoji + conventional-commit subject lines,
  with body rules. The `commit-groups` command references it.

## AGENTS.md / DOX hierarchy

This repository's DOX hierarchy (`AGENTS.md` + `.agents/*` files) follows the
[agents-scaffold](https://codeberg.org/jr2804/agents-scaffold) project. To
scaffold the same structure into a new project, fetch its
[`INSTALL.md`](https://codeberg.org/jr2804/agents-scaffold/raw/branch/main/INSTALL.md)
and feed it to your coding agent — it is the canonical setup recipe. For
project-specific AGENTS.md authoring guidance, see
[Writing a Good AGENTS.md](https://www.philschmid.de/writing-good-agents#the-data-says-less-is-more)
and the empirical study
[Evaluating AGENTS.md](https://arxiv.org/pdf/2602.11988).

[`skills/AGENTS.md`](skills/AGENTS.md) is the binding contract for every
skill in this repo (spec compliance, agent neutrality, script metadata), and
[`.agents/POLICIES.md`](.agents/POLICIES.md) holds the repo-wide rules —
read both before adding or changing a skill.

## Development

Toolchain tasks are defined in [`.config/mise/config.toml`](.config/mise/config.toml);
Markdown formatting/linting uses `rumdl` with [`.config/rumdl.toml`](.config/rumdl.toml),
and type-check policy lives in [`ty.toml`](ty.toml).

```bash
mise run format-md   # format Markdown with rumdl (writes)
mise run lint-md     # lint Markdown with rumdl (no writes)
mise run lint        # ruff check over the repo
mise run typecheck   # ty check (unresolved imports ignored for standalone skill scripts)
uvx --from skills-ref agentskills validate <path-to-skill>
uv run skills/development/python-ultimate/scripts/test_check_antipatterns.py
```

CI (`.github/workflows/ci.yml`) byte-compiles every Python file under
`skills/`, runs the `python-ultimate` scanner contract tests, and validates
that skill against the Agent Skills spec.

## Related projects and references

Useful MCP servers and CLI tools with similar functionality:

- [CytoScnPy](https://github.com/djinn-soul/CytoScnPy)
- [Debug Skill + CLI](https://github.com/AlmogBaku/debug-skill)
- [grepai](https://github.com/yoanbernabeu/grepai)
- [beads issue tracker](https://github.com/steveyegge/beads)
- [SkillKit](https://github.com/rohitg00/skillkit)
- [Skillz](https://github.com/intellectronica/skillz)
- [AutoSkills](https://github.com/midudev/autoskills)

Related tools:

- [any-cli-mcp-server](https://github.com/eirikb/any-cli-mcp-server)
- [OpenCLI](https://github.com/jackwener/opencli)

Collections:

- [Awesome Claude Skills](https://github.com/BehiSecc/awesome-claude-skills)
- [Awesome Copilot](https://github.com/github/awesome-copilot)
- [Claude Code Ultimate Guide](https://github.com/FlorianBruniaux/claude-code-ultimate-guide/tree/main/examples/skills)

Individual skills and agents:

- [caveman](https://github.com/JuliusBrussee/caveman) — token-saving skill for code generation
- [markdown-viewer](https://github.com/markdown-viewer/skills)

References:

- [agents-scaffold](https://codeberg.org/jr2804/agents-scaffold) — canonical
  DOX/AGENTS.md setup; see also its `INSTALL.md` for the installation recipe
  referenced above.

## License, contributing, and support

- **License:** MIT — see [`LICENSE`](LICENSE). Individual skills may carry
  their own `license:` frontmatter (for example `pdf` declares proprietary
  terms in its `LICENSE.txt`); check the skill before redistributing it.
- **Contributing:** open a pull request. Follow [`AGENTS.md`](AGENTS.md),
  [`.agents/POLICIES.md`](.agents/POLICIES.md), and
  [`skills/AGENTS.md`](skills/AGENTS.md); validate new or changed skills with
  `uvx --from skills-ref agentskills validate <path-to-skill>` and keep the
  content map above in sync when you add a skill, command, or template.
- **Support:** [GitHub Issues](https://github.com/jr2804/prompts/issues).
