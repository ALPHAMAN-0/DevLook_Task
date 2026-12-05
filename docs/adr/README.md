# Architecture Decision Records

An Architecture Decision Record (ADR) captures one significant decision, its context and its consequences. The format follows Michael Nygard's style from adr.github.io. Use [template.md](template.md) for new records.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 |
| [0002](0002-use-react-with-vite-for-the-spa.md) | Use React with Vite for the single-page app | accepted | unknown |
| [0003](0003-style-with-tailwind-css-v4.md) | Style with Tailwind CSS 4 and one global stylesheet | accepted | unknown |
| [0004](0004-publish-to-github-pages-via-actions.md) | Publish to GitHub Pages with GitHub Actions | accepted | unknown |
| [0005](0005-keep-homepage-content-inline-in-components.md) | Keep homepage content inline in components | accepted | unknown |

ADRs 0002 to 0005 were backfilled from the code on 2026-12-05. Their original decision dates are unknown.

## Rules

- Never rewrite an accepted ADR. To change a decision, write a new ADR and mark the old one `superseded by ADR-NNNN`.
- Numbers never change. Use the next free number.
