# northex

> Spanish version: [project.es.md](project.es.md)

| Field | Content |
|---|---|
| Project | northex |
| Owner | José María Toro |
| Repository | <https://github.com/josemaria-toro/northex> |
| Status | In development |
| Latest version | None published yet |
| Last updated | 2026-12-12 |

## 1. Context and objectives

### Context

AI agents that design and implement software need explicit, shared rules, or each session decides its own style, architecture and workflow. northex is the **development harness** that provides those rules: a set of guides, the OpenSpec setup that structures every change, and the repository conventions (issue forms, scripts, MCP configuration). It is not an application: applications are built following this harness.

### Objectives

- Give agents a single source of truth for how to design, implement, document, secure and integrate software.
- Make every change traceable through a spec-driven workflow (explore, design, implement, archive) with the user's approval between phases.
- Keep the configuration portable and version-controlled, so the whole team and every agent work the same way.

### Scope

Included:

- Development guides in `.harness/guides/` (OpenSpec, branching, documentation, security, Python, React, database, UI), each in English and Spanish.
- OpenSpec setup: `openspec/config.yaml` and the Claude Code skills in `.claude/skills/`.
- `CLAUDE.md`, the context loaded by the agent at start-up.
- Issue forms (`.github/ISSUE_TEMPLATE/`), `SECURITY.md`, `.mcp.json` and helper scripts.

Not included:

- Application code, runtime services, databases or deployments.
- Python and React toolchains: they are installed per project, following their guides.

### Users and actors

| Actor | Interaction |
|---|---|
| Developer (user) | Chooses the answer language, approves each workflow phase and every commit, merges branches |
| AI agent (Claude Code) | Reads the guides and `CLAUDE.md`, runs the OpenSpec skills, proposes and implements changes |
| Maintainers | Evolve the guides and the OpenSpec configuration |

### Glossary

| Term | Meaning |
|---|---|
| Harness | The set of guides and configuration that governs how agents work |
| Specification (*change*) | A proposed change in `openspec/changes/<change-name>/` (proposal, design, tasks, deltas) |
| Delta | An `ADDED`, `MODIFIED`, `REMOVED` or `RENAMED` requirement inside a change |
| Current specification (*spec*) | Current behaviour in `openspec/specs/<capability>/spec.md` |
| Open question | Unresolved doubt recorded in `Open Questions` of `design.md`; blocks implementing and archiving |
| Debt | Deferred work, tracked as a GitHub issue with the `debt` label, never as a file |
| Skill | A packaged instruction set for Claude Code, stored in `.claude/skills/` |
| MCP | Model Context Protocol; used here to expose `codegraph` to the agent |

### Constraints and assumptions

- Node.js 22.20 or later and OpenSpec 2.x are required.
- Only one open change at a time and at most 10 deltas per change.
- Everything written to the repository or the remote is in English; the conversation language is chosen by the user.
- Commits are made with the user's identity, configured locally in the repository; nothing is attributed to AI agents.
- Permanent branches are `main` (production) and `develop` (development); nobody commits to them directly.

## 2. Architecture diagram

The harness sits between the developer and the agent: the agent loads the guides and the OpenSpec skills from the repository, uses the OpenSpec CLI to manage changes, and uses GitHub for branches, pull requests and debt tickets.

```mermaid
flowchart LR
    dev([Developer]) -->|approves phases and commits| agent[AI agent<br/>Claude Code]
    agent -->|reads| repo[(northex repository<br/>guides, CLAUDE.md, skills)]
    agent -->|runs| cli[OpenSpec CLI]
    cli -->|reads and writes| specs[(openspec/<br/>specs and changes)]
    agent -->|queries code| cg[codegraph<br/>MCP server]
    agent -->|HTTPS, gh CLI| gh[GitHub<br/>branches, PRs, debt issues]
    dev -->|merges PRs| gh
```

| Element | Description |
|---|---|
| Developer | Decides, approves and merges |
| AI agent | Follows the harness; works only inside the change's branch |
| northex repository | Holds guides, `CLAUDE.md`, skills and configuration |
| OpenSpec CLI | Validates, lists, shows and archives changes |
| codegraph | MCP server over stdio (`codegraph serve --mcp`) for code navigation |
| GitHub | Remote, pull requests, issue forms and debt tickets |

Key decisions: spec-driven development with explicit approval gates; skills copied (not symlinked) into `.claude/skills/` so the repository is portable; debt kept in the issue tracker so it never drifts from the code.

## 3. Component diagram

```mermaid
flowchart TB
    subgraph repo["northex repository"]
        claude[CLAUDE.md] --> guides[".harness/guides/"]
        claude --> skills[".claude/skills/"]
        skills --> config["openspec/config.yaml"]
        config --> changes["openspec/changes/"]
        changes -->|archive| specs["openspec/specs/"]
        script["scripts/materialize-claude-skills.sh"] --> skills
        forms[".github/ISSUE_TEMPLATE/"]
        mcp[".mcp.json"]
        sec["SECURITY.md"]
    end
    skills -->|openspec CLI| cli[OpenSpec CLI]
    mcp --> cg[codegraph]
    forms --> gh[GitHub issues]
```

| Component | Responsibility |
|---|---|
| `CLAUDE.md` | Context loaded by the agent: key rules and pointers to the guides |
| `.harness/guides/` | Source of truth for development rules; `ui/example/` is the visual reference |
| `openspec/config.yaml` | OpenSpec schema, project context, per-artifact rules and operation guidance |
| `openspec/specs/` | Current specifications |
| `openspec/changes/` | The single open change; `archive/` holds finished ones |
| `.claude/skills/` | OpenSpec skills: explore, propose, update-change, apply-change, archive-change, sync-specs and the entry skill |
| `scripts/materialize-claude-skills.sh` | Replaces OpenSpec symlinks with real copies and removes `.agents/` |
| `.github/ISSUE_TEMPLATE/` | Forms for feature, bug, debt, hotfix and chore; blank issues disabled |
| `.mcp.json` | Declares the `codegraph` MCP server |
| `SECURITY.md` | Private vulnerability reporting policy |

## 4. Class diagram

The project is not object-oriented and has no domain classes. The equivalent is the structure of the OpenSpec artefacts that every change produces.

```mermaid
classDiagram
    class Change {
        +string name
        +Branch branch
    }
    class Proposal {
        +why
        +whatChanges
        +impact
    }
    class Design {
        +decisions
        +risks
        +openQuestions
    }
    class Tasks {
        +checkboxes
    }
    class Delta {
        <<enumeration>>
        ADDED
        MODIFIED
        REMOVED
        RENAMED
    }
    class Spec {
        +string capability
    }
    class DebtTicket {
        +kind
        +description
        +origin
    }
    Change "1" *-- "1" Proposal
    Change "1" *-- "1" Design
    Change "1" *-- "1" Tasks
    Change "1" *-- "1..10" Delta
    Delta --> Spec : merged on archive
    Design ..> DebtTicket : defers to
```

## 5. Usage examples

Set up the repository (requires Node.js 22.20 or later):

```bash
npm install -g @fission-ai/openspec@latest
openspec init --tools claude --scope project
bash scripts/materialize-claude-skills.sh
```

Expected result: `.claude/skills/` contains real directories and the script prints `.claude is self-contained`.

Check the state of the project:

```bash
openspec list --changes          # no open change
openspec validate --all --strict # validates specs and changes
gitleaks detect --source .       # no secrets in the repository
```

Typical session with the agent:

1. The agent asks the answer language (English or Spanish).
2. Use `/openspec-explore`; the agent offers open debt tickets (`gh issue list --label debt --state open`) or a new topic.
3. After approval, the branch `<type>/<change-name>` is created and `/openspec-propose` drafts the change.
4. After approval of the proposal: commit 1, then `/openspec-apply-change`.
5. After approval of the implementation: commit 2, then `/openspec-archive-change` and commit 3.
6. The agent asks you to merge (PR into `develop`).

## 6. Configuration

| Key | Description | Type | Default | Required | Source |
|---|---|---|---|---|---|
| `schema` | OpenSpec workflow schema | string | `spec-driven` | Yes | `openspec/config.yaml` |
| `context` | Project constraints injected into every OpenSpec artefact | string | harness rules | No | `openspec/config.yaml` |
| `rules.<artifact>` | Per-artefact rules (`proposal`, `specs`, `design`, `tasks`) | list of strings | harness rules | No | `openspec/config.yaml` |
| `operations.<operation>.guidance` | Advisory guidance for `apply` and `archive` | list of strings | harness rules | No | `openspec/config.yaml` |
| `mcpServers.codegraph` | MCP server `codegraph serve --mcp` over stdio, always loaded | object | — | No | `.mcp.json` |
| `user.name`, `user.email` | Git identity of the developer, local to the repository | string | — | Yes | `.git/config` |
| `profile` | OpenSpec workflow profile | string | `core` | No | OpenSpec user config (`openspec config list`) |

No secrets are used by this project.

## 7. Use cases

### UC-01 Deliver a change with OpenSpec

| Field | Content |
|---|---|
| Actors | Developer, AI agent |
| Preconditions | OpenSpec initialised; no open change (`openspec list --changes` is empty); local git identity configured; `develop` exists |
| Main flow | 1. The agent asks the answer language. 2. Explore with the user, creating no files. 3. The user approves; the name is agreed and the branch is created from synchronised `develop`. 4. Design: proposal, design, tasks and deltas; `openspec validate --strict`; at most 10 deltas. 5. The user approves; commit 1. 6. Implement the tasks, run the project verifications. 7. The user approves; commit 2. 8. Archive; commit 3. 9. The user merges the PR. |
| Alternative flows and errors | More than 10 deltas: the user chooses to continue, redefine or move deltas to debt. Open questions: resolve them or move them to debt before implementing or archiving. Design changes while implementing: go back to design and request new approval. Validation fails: fix and validate again. |
| Postconditions | Deltas merged into `openspec/specs/`; the change is in `openspec/changes/archive/`; no open change; the branch is merged and deleted |

```mermaid
sequenceDiagram
    actor Dev as Developer
    participant Ag as AI agent
    participant OS as OpenSpec CLI
    participant GH as GitHub
    Ag->>Dev: Which answer language?
    Dev-->>Ag: English or Spanish
    Ag->>GH: List open debt tickets
    Ag->>Dev: Debt ticket or new topic?
    Dev-->>Ag: Topic and approval to design
    Ag->>Ag: Create branch type/change-name
    Ag->>OS: Draft and validate change (strict)
    Dev-->>Ag: Approves proposal
    Ag->>Ag: Commit 1
    Ag->>Ag: Implement tasks and verify
    Dev-->>Ag: Approves implementation
    Ag->>Ag: Commit 2
    Ag->>OS: Archive change
    Ag->>Ag: Commit 3
    Ag->>Dev: Merge the branch?
    Dev->>GH: Merges the PR
```

### UC-02 Defer work as debt

| Field | Content |
|---|---|
| Actors | Developer, AI agent |
| Preconditions | An open question or a delta the user agrees to defer |
| Main flow | 1. The agent creates a GitHub issue with the Debt form (kind, description, origin). 2. The question or delta is removed from the change. 3. The ticket number is noted in `Decisions` (`Deferred to #123`). |
| Alternative flows and errors | No issue tracker available: the agent warns the user and does not record debt in files. |
| Postconditions | The phase change is unblocked; the debt stays open in the tracker |

```mermaid
sequenceDiagram
    actor Dev as Developer
    participant Ag as AI agent
    participant GH as GitHub
    Ag->>Dev: Resolve or defer this question?
    Dev-->>Ag: Defer
    Ag->>GH: Create issue (Debt form, label debt)
    GH-->>Ag: #123
    Ag->>Ag: Remove question, note "Deferred to #123"
```

## 8. Integration with other systems

| System | Direction | Protocol / format | Authentication | Contract | Contact | Failure behaviour |
|---|---|---|---|---|---|---|
| GitHub | Outbound | HTTPS, `gh` CLI | User's `gh` session | [GitHub REST API](https://docs.github.com/en/rest) | Repository owner | The agent warns the user; debt is not recorded in files |
| OpenSpec CLI | Local | Command line | — | [OpenSpec documentation](https://github.com/Fission-AI/OpenSpec) | Upstream project | Validation errors block phase changes |
| codegraph | Local | MCP over stdio | — | `.mcp.json` | Upstream project | The agent falls back to Read, Grep and Glob |

## 9. Available environments

| Environment | Purpose | Deployed branch / version | URL | Access | Owner |
|---|---|---|---|---|---|
| Development | Not applicable: no runtime to deploy | `develop` | — | — | José María Toro |
| Production | Not applicable: no runtime to deploy | `main` | — | — | José María Toro |

The repository contains no deployable application. `develop` and `main` hold the harness itself, which is consumed by cloning or copying it.

## 10. Artifact generation

### Requirements

- Node.js 22.20 or later and OpenSpec 2.x.
- Docker, `gh`, `gitleaks` and `codegraph`.

### Build steps

There is nothing to compile. Verify the repository with:

```bash
openspec validate --all --strict
gitleaks detect --source .
bash scripts/materialize-claude-skills.sh   # after every `openspec init` or `openspec update`
```

### Generated artifacts

None. Releases are identified by the `v<major>.<minor>.<revision>` tag on `main`.

### CI pipeline

No pipeline is defined yet.

## 11. Deployment

### Process per environment

Not applicable. The harness is consumed from the repository; changes reach `develop` through pull requests from `feature/*`, `bug/*` and `chore/*` branches, and `main` only through `release/*` or `hotfix/*` branches.

### Steps

1. Create a release branch from `develop` (`release/<x-y-z>`).
2. Update the version, changelog and documentation on that branch.
3. Merge into `main` and tag `v<x.y.z>`; merge also into `develop`.

### Post-deployment verification

`openspec validate --all --strict` and `gitleaks detect --source .` pass on `main`.

### Rollback

Revert the merge commit on a `hotfix/*` branch and publish a new revision; tags are never moved or rewritten.

## 12. Changelog

## [Unreleased]

### Added
- Development guides for OpenSpec, branching, documentation, security, Python, React, database and UI, in English and Spanish.
- OpenSpec setup for Claude Code, with the project context in `openspec/config.yaml` and skills in `.claude/skills/`.
- `CLAUDE.md` with the context loaded by the agent.
- Project document in English and Spanish.

[Unreleased]: https://github.com/josemaria-toro/northex/commits/develop
