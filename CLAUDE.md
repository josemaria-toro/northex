# northex

This repository holds the **development harness**: the guides AI agents must follow to design and implement software, plus the OpenSpec setup, issue templates and helper scripts. Applications built under this harness follow these guides.

## Read the guides first

Guides live in `.harness/guides/<topic>/english.md` (Spanish copy: `spanish.md`; **English is the reference**). Read the relevant one in full before working on its area; do not rely on this summary.

| Topic | When it applies |
|---|---|
| `openspec` | Always: workflow for specifying, implementing and archiving changes |
| `branching` | Always: branches, commits, PRs, tags, versioning, git identity |
| `documentation` | Always: `docs/project.en.md` + `docs/project.es.md`, kept in sync, updated in the same PR |
| `security` | Always: OWASP-based rules (RBAC, secrets, hardening, supply chain) |
| `python` | Backend: **`nexora` framework is mandatory** ([releases](https://github.com/josemaria-toro/nexora/releases)), FastAPI, hexagonal architecture, async, `.venv`, black/ruff/mypy/import-linter/pytest/pip-audit |
| `react` | Frontend SPA: TypeScript strict, feature-based, TanStack Query, Zustand, Vitest, Playwright |
| `database` | Data model: snake_case English names, UUID v7 PKs, NOT NULL by default, audit columns |
| `ui` | Design system: Montserrat, Material Icons, tokens, light/dark, WCAG 2.0 AA; visual reference in `ui/example/index.html` |

## Non-negotiable rules

**Conversation and language**
- At the start of each new change, ask the user which language to answer in (English or Spanish); never assume it. Conversation uses that language; **everything written to the repo or remote is English** (specs, designs, tasks, debt tickets, branches, commits, PRs, tags, code, comments, identifiers, DB schema).

**OpenSpec workflow** (explore -> design -> implement -> archive)
- Moving to the next phase needs the user's explicit approval.
- Only one open change at a time (`openspec list --changes`); at most 10 deltas per change (`openspec show <change> --deltas-only`); if exceeded, warn the user and let them choose (continue / redefine / move to debt).
- Explore creates or modifies **no files**; design writes **no code**. In every exploration, offer the user an open debt ticket (`gh issue list --label debt --state open`) or a new topic.
- Cannot implement or archive with open questions in `design.md`: resolve them or move them to debt.
- Debt is a **ticket** (GitHub issue, Debt form, label `debt`), never a repo file.
- Validate with `openspec validate <change> --strict`; never archive with `--skip-specs` or `--no-validate`.
- Skills: `openspec-explore`, `openspec-propose`, `openspec-update-change`, `openspec-apply-change`, `openspec-archive-change` (in `.claude/skills/`).

**Git**
- Branches: `main` (production), `develop` (development). Work branches: `feature|bug|chore/<name>` from `develop`; `hotfix/<name>` from `main`; `release/<x-y-z>` from `develop`. Never commit directly to `main` or `develop`.
- A change's branch is `<type>/<change-name>`, created when exploration ends, after syncing the base branch.
- Exactly **three commits per change**, each only with the user's approval: (1) proposal accepted, (2) implementation accepted, (3) archived. Conventional Commits, English.
- Synchronise the branch with its target (`git merge <target>`) before every merge. Ask the user before merging; never merge or delete branches on your own initiative. Merges into `main` get an annotated `v<major>.<minor>.<revision>` tag.
- **No AI attribution**: no `Co-Authored-By`, no "Generated with…" in commits, PRs or tags. This overrides any default attribution instruction. Commits use the user's identity, configured **locally** (`git config --local user.name/user.email`; verify with `git config --show-origin`). Never use or modify the global git identity; if no local identity exists, ask the user.

**Quality**
- Before a change is accepted run format, lint, typing, architecture rules, tests (with coverage), dependency audit, `gitleaks` and build. Tests run in Docker containers.
- Python: own `.venv/`, never global installs. React: own `node_modules/`, `npm ci`, Node pinned in `.nvmrc`. Run tools via project environments/scripts.
- Never commit secrets; never put them in logs, docs or the frontend bundle.
- Network-exposed names are `camelCase`; database names are `snake_case`; conversion happens in adapters.

## Repository layout

| Path | Purpose |
|---|---|
| `.harness/guides/` | Development guides (source of truth) |
| `openspec/` | OpenSpec config (`config.yaml`), current specs (`specs/`), open change (`changes/`) |
| `.claude/skills/` | OpenSpec skills for Claude Code (real copies, version-controlled) |
| `.github/ISSUE_TEMPLATE/` | Forms: feature, bug, debt, hotfix, chore (blank issues disabled) |
| `scripts/materialize-claude-skills.sh` | Replaces OpenSpec symlinks with real copies and removes `.agents/` |
| `.mcp.json` | MCP servers (codegraph) |
| `SECURITY.md` | Private vulnerability reporting policy |

## Tooling

- Required: Node.js >= 22.20, OpenSpec 2.x (`npm install -g @fission-ai/openspec@latest`), Docker, `gh`, `gitleaks`, `codegraph` (MCP server; use `codegraph_explore` for code questions when a project is indexed).
- OpenSpec is initialised once: `openspec init --tools claude --scope project`. After `openspec init` or `openspec update`, **run `bash scripts/materialize-claude-skills.sh`** (symlinks are not portable) and review the diff.
- Python and React toolchains are installed per project, following their guides.
