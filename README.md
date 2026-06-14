# Loreweave Docs

Documentation, design schemas, and Claude Code rules for the Loreweave /
RpgAssistant project.

The code lives in two sibling repositories:

| Repo | Contents |
|------|----------|
| [Exoil/RpgAssistant](https://github.com/Exoil) — backend | ASP.NET Core 10 API, Neo4j, gateway, docker-compose |
| [Exoil/Loreweave-plugin](https://github.com/Exoil/Loreweave-plugin) — UI | Vue 3 + Vite Foundry VTT module |

This repo holds **only documentation and rules** — no application code.

## Layout

Paths mirror the original code-repo paths so cross-references in the docs
still read sensibly.

```
.
├── CLAUDE.md                                <- project-wide rules
├── docs/adr/                                <- Architecture Decision Records
├── schemas/
│   ├── components/                          <- *.drawio component diagrams
│   └── sequences/                           <- *.md mermaid sequence diagrams
├── backend/
│   ├── CLAUDE.md                            <- backend coding rules
│   ├── test/CLAUDE.md                       <- backend test rules
│   ├── src/RpgAssistant.Application/CLAUDE.md
│   └── .claude/
│       ├── rules/                           <- backend path-scoped rules
│       ├── settings.json                    <- shared Claude settings
│       └── skills/                          <- backend skills
└── .claude/
    ├── agents/                              <- project agents (reviewers)
    ├── rules/                               <- project-wide rules (e.g. ADR)
    ├── settings.json                        <- shared Claude settings
    └── skills/                              <- project skills (adr, drawio, foundry-module)
```

## How to use the rules

The `.claude/` and nested `CLAUDE.md` files used to load automatically inside
the code repos. After the docs split they live here, so to apply them locally
either:

- Read them manually while editing code, or
- Symlink the relevant directories back into the code repo (e.g.
  `ln -s ../Loreweave-docs/.claude /path/to/RpgAssistant/.claude`).

## Schemas

- **Component diagrams** — `.drawio`. Open with [draw.io desktop](https://github.com/jgraph/drawio-desktop).
- **Sequence diagrams** — mermaid in `.md` files. Renders inline on GitHub.

When a backend flow changes, update the matching sequence in
`schemas/sequences/` in the same PR as the code change.

## ADRs

Append-only. To change a previous decision, write a new ADR that supersedes
the old one. See `docs/adr/0000-template.md` and `docs/adr/README.md`.

## License

TBD.
