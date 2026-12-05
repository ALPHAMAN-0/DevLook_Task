# Architecture Decision Records

This folder records the significant technical decisions of DevLook_Task in the [MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-use-react-with-vite-for-the-spa.md) | Use React with Vite for the single-page app | accepted | 2026-05-08 |
| [0003](0003-style-with-tailwind-css-v4.md) | Style with Tailwind CSS 4 and one global stylesheet | accepted | 2026-05-08 |
| [0004](0004-publish-to-github-pages-via-actions.md) | Publish to GitHub Pages with GitHub Actions | accepted | 2026-05-08 |
| [0005](0005-keep-homepage-content-inline-in-components.md) | Keep homepage content inline in components | accepted | 2026-05-08 |

The dates are the earliest git evidence for each decision (the first commit that added the file the decision is visible in). ADRs 0002 to 0005 were backfilled from the code on 2026-12-05 and converted to MADR on 2026-12-06. The original reasoning was not recorded; points marked (inferred) in each record are reconstructed.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed`, and commit it with the code change (or in the same pull request).
3. Set `status: accepted` once the change is on `main`, and add a row to this table and to [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to `superseded by ADR-NNNN`. Do not edit the old ADR's content.

## Rules

- Never rewrite an accepted ADR. To change a decision, write a new ADR and mark the old one `superseded by ADR-NNNN`.
- Numbers never change. Use the next free number.
