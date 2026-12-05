# DevLook_Task documentation

Docs index for the DevLook_Task repository. The app lives in `mobile version/`. Last updated: 2026-12-05.

| Folder | What it holds |
|--------|---------------|
| [architecture/](architecture/README.md) | arc42 architecture documentation, one file per section (12 sections) |
| [adr/](adr/README.md) | Architecture Decision Records, with a blank template |
| [requirements/](requirements/traceability-matrix.md) | Requirements traceability matrix (RTM) with coverage and gaps |

## Quick links

- [Introduction and goals](architecture/01-introduction-and-goals.md)
- [Building block view](architecture/05-building-block-view.md)
- [Deployment view](architecture/07-deployment-view.md)
- [Architecture decisions](architecture/09-architecture-decisions.md)
- [Risks and technical debt](architecture/11-risks-and-technical-debt.md)

## Docs as code

These rules apply to every change in this repository.

- Docs live in this repository, next to the code they describe.
- Docs are Markdown. Diagrams are Mermaid, so they render on GitHub.
- A change to behaviour or structure changes the docs in the same pull request as the code.
- A new architectural decision gets a new ADR in `docs/adr/`. Accepted ADRs are never rewritten. A later ADR supersedes an earlier one and links back to it.
- Every new requirement gets a row in the traceability matrix in `docs/requirements/`.
- Use only facts that the code, config or README show. Mark anything inferred as `(inferred)`.
