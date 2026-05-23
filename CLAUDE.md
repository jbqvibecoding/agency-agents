# CLAUDE.md

Guidance for AI assistants (Claude Code, etc.) working in this repository.

## What this project is

**The Agency** (`agency-agents`) is a curated library of specialized,
personality-driven AI agent definitions for agentic coding tools (Claude Code,
GitHub Copilot, Cursor, Windsurf, OpenCode, and more). Each agent is a Markdown
file with YAML frontmatter that describes a focused expert — Frontend Developer,
Security Engineer, Growth Hacker, etc. — with identity, communication style,
rules, mission, deliverables, workflows, and success metrics.

This is **content, not code**. There is no application to build or test suite to
run. The deliverable is high-quality agent definitions. Markdown source is the
canonical format; shell scripts convert it into tool-specific outputs.

## Repository layout

```
README.md                 # full agent roster, philosophy, quick start
CONTRIBUTING.md           # agent design template + rules (CONTRIBUTING_zh-CN.md = 中文)
SECURITY.md
<category>/               # agent definition files, one .md per agent
integrations/             # per-tool format docs + (gitignored) generated output
examples/                 # multi-agent orchestration walkthroughs
strategy/                 # NEXUS framework guides, executive briefs
scripts/                  # convert.sh, install.sh, lint-agents.sh, i18n/
.github/workflows/        # lint-agents.yml (CI)
```

### Category directories (each holds agent `.md` files)

`academic/`, `design/`, `engineering/`, `finance/`, `game-development/`,
`marketing/`, `paid-media/`, `product/`, `project-management/`, `sales/`,
`spatial-computing/`, `specialized/`, `strategy/`, `support/`, `testing/`.

This exact list is encoded as `AGENT_DIRS` in `scripts/convert.sh` and is also
the set the linter walks — when you add a new category directory, update those
scripts too.

## Agent file format

**Filename:** `<category>/<category>-<agent-slug>.md`, lowercase, hyphenated.
Examples: `engineering/engineering-frontend-developer.md`,
`marketing/marketing-growth-hacker.md`, `sales/sales-outbound-strategist.md`.
The frontmatter `name` is a separate display name and may use spaces/capitals.

**Frontmatter** (YAML between `---` fences):

| Field | Required | Notes |
|-------|----------|-------|
| `name` | **yes** | Display name, e.g. `Security Engineer` |
| `description` | **yes** | One-line specialty summary |
| `color` | **yes** | Named (`red`, `cyan`) or hex (`"#E8590C"`) |
| `emoji` | optional | e.g. `🔒` |
| `vibe` | optional | One-line personality hook |
| `tools` | optional | Comma-separated, e.g. `WebFetch, WebSearch, Read, Write, Edit` |
| `services` | optional | YAML list of `{ name, url, tier }` (tier: free/freemium/paid) |
| `author` | optional | Attribution |

`name`, `description`, and `color` are the only fields the linter **errors** on
if missing. Keep frontmatter minimal — extra fields (e.g. `color`/`emoji`) are
dropped for tools like Qwen that only consume `name` + `description`.

**Body** is Markdown organized into two semantic groups (these map to OpenClaw's
SOUL.md / AGENTS.md split, which the linter classifies by header keyword):

- **Persona** — `## 🧠 Your Identity & Memory`,
  `## 💭 Your Communication Style`, `## 🚨 Critical Rules You Must Follow`
- **Operations** — `## 🎯 Your Core Mission`,
  `## 📋 Your Technical Deliverables`, `## 🔄 Your Workflow Process`,
  `## 🎯 Your Success Metrics`, `## 🚀 Advanced Capabilities`

Headers are matched semantically, not enforced verbatim. Bodies may use
`${variable}` templating (e.g. `${project_name}`) for tools that support it.

Representative example:

```markdown
---
name: Security Engineer
description: Expert application security engineer specializing in threat modeling, vulnerability assessment, secure code review, and incident response.
color: red
emoji: 🔒
vibe: Models threats, reviews code, hunts vulnerabilities, and designs security architecture that holds under adversarial pressure.
---

## 🧠 Your Identity & Memory
- **Role**: ...
## 🎯 Your Core Mission
### ...
## 🚨 Critical Rules You Must Follow
- ...
```

## Tooling

All tooling lives in `scripts/` (Bash). There is no package.json/node build.

```bash
./scripts/lint-agents.sh [file ...]              # validate frontmatter + structure
./scripts/lint-agents.sh                         # lint all category dirs
./scripts/convert.sh [--tool <name>] [--parallel --jobs N]   # generate tool formats
./scripts/install.sh --tool <name>               # install into a tool's config dir
```

- **lint-agents.sh** — ERROR if frontmatter fences or `name`/`description`/`color`
  are missing; WARNING for missing recommended sections (Identity, Core Mission,
  Critical Rules) or thin bodies. CI fails on errors only.
- **convert.sh** — Splits source `.md` into per-tool formats under
  `integrations/<tool>/`. Generated output is **gitignored** — do not commit it.
- **install.sh** — Copies/auto-detects and installs agents to tool config
  locations (home-scoped like `~/.claude/agents/`, or project-scoped like
  `.cursor/rules/`).

`integrations/` has a README per supported tool (`claude-code`, `github-copilot`,
`cursor`, `windsurf`, `opencode`, `aider`, `gemini-cli`, `antigravity`, `kimi`,
`qwen`, `openclaw`, `mcp-memory`) documenting that tool's output format and
install scope.

## CI

`.github/workflows/lint-agents.yml` runs on PRs that touch agent files: it diffs
changed files against the base branch and runs `lint-agents.sh` on them. PRs fail
on lint errors. Run the linter locally before pushing.

## Conventions for adding / editing agents

- Be **narrow and deep**, not generic. Give the agent a distinct voice, concrete
  code/template examples (2-3+), step-by-step workflows, and measurable success
  metrics. Avoid "helpful assistant" filler and vague "I will help you…" copy.
- Declare external dependencies via the `services` field, but the agent must
  still stand on its own without that service. Prefer services with free tiers.
- Don't commit generated `integrations/` output. Avoid sweeping bulk edits across
  many agents without a prior Discussion (see CONTRIBUTING.md).
- License: MIT.

## Git workflow for AI assistants

- **Active branch: `claude/claude-md-docs-AKkVA`.** Develop, commit, and push
  here; create it locally if missing. Never push elsewhere without explicit
  permission, and do **not** open a PR unless asked.
- Keep commits focused; use clear, descriptive messages (the repo follows a
  conventional, present-tense style — see `git log`).
