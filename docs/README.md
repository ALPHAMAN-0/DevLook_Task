# DevLook_Task: documentation

DevLook_Task is a static, mobile-layout replica of the homepage of a digital marketing agency's website. It is a React 18 single-page app built with Vite 5 and styled with Tailwind CSS 4. The app lives in `mobile version/`, and GitHub Pages publishes it.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, container, component, deployment | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code and test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are… | Read |
|----------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) and [arc42 §11 Risks](02-arc42/11-risks-and-technical-debt.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

These files are outside `docs/`. The project keeps them as its own notes.

- [README.md](../README.md): the project readme, with the setup and the GitHub Pages steps. Its description of an older approach (injected live HTML) no longer matches the code. See [ADR-0002](04-adr/0002-use-react-with-vite-for-the-spa.md) and [arc42 §4](02-arc42/04-solution-strategy.md).
- [ARCHITECTURE.md](../ARCHITECTURE.md): a short note on the stack, the directory map and where to put changes.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `96aad0a` | Whole repository. Migrated from the 2026-12-05 layout (arc42 in `docs/architecture`, ADRs in `docs/adr`, RTM in `docs/requirements`) to the five pillars. |
