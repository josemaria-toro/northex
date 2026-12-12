# northex

Development harness for AI agents: the guides they must follow to design and implement software (backend, frontend, data model, UI, security, documentation and branching), plus the [OpenSpec](https://github.com/Fission-AI/OpenSpec) setup that drives every change from exploration to archive.

## Getting started

Requirements: Node.js 22.20 or later, [OpenSpec](https://github.com/Fission-AI/OpenSpec) 2.x, Docker, `gh`, `gitleaks` and `codegraph`.

```bash
npm install -g @fission-ai/openspec@latest
openspec init --tools claude --scope project
bash scripts/materialize-claude-skills.sh   # after every `openspec init` or `openspec update`
```

Then start the agent in this repository: it loads [CLAUDE.md](CLAUDE.md) and the OpenSpec skills from `.claude/skills/`.

## Documentation

Project document: [English](docs/project.en.md) | [Español](docs/project.es.md).

## Guides

Each guide is available in English (reference) and [Spanish](.harness/guides).

| Guide | Topic |
|---|---|
| [OpenSpec](.harness/guides/openspec/english.md) | Change workflow: explore, design, implement, archive |
| [Branching](.harness/guides/branching/english.md) | Branches, Conventional Commits, PRs, versioning |
| [Documentation](.harness/guides/documentation/english.md) | Project document in English and Spanish |
| [Security](.harness/guides/security/english.md) | OWASP-based security requirements |
| [Python](.harness/guides/python/english.md) | Backend: FastAPI, hexagonal architecture |
| [React](.harness/guides/react/english.md) | Frontend SPA with TypeScript |
| [Database](.harness/guides/database/english.md) | Data modelling and naming |
| [UI](.harness/guides/ui/english.md) | Design system ([visual example](.harness/guides/ui/example/index.html)) |

## Contributing and security

Issues use the forms in `.github/ISSUE_TEMPLATE/`. Report vulnerabilities privately, as described in [SECURITY.md](SECURITY.md).

## License

See [LICENSE](LICENSE).
