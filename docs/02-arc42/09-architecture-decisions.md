# 9. Architecture decisions

Each decision is recorded as a MADR file in [../04-adr/](../04-adr/README.md). The dates are the earliest git evidence for each decision.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [ADR-0002](../04-adr/0002-use-react-with-vite-for-the-spa.md) | Use React with Vite for the single-page app | accepted | 2026-05-08 |
| [ADR-0003](../04-adr/0003-style-with-tailwind-css-v4.md) | Style with Tailwind CSS 4 and one global stylesheet | accepted | 2026-05-08 |
| [ADR-0004](../04-adr/0004-publish-to-github-pages-via-actions.md) | Publish to GitHub Pages with GitHub Actions | accepted | 2026-05-08 |
| [ADR-0005](../04-adr/0005-keep-homepage-content-inline-in-components.md) | Keep homepage content inline in components | accepted | 2026-05-08 |

ADR-0002 to ADR-0005 were backfilled from the code on 2026-12-05 and converted to MADR on 2026-12-06. No decision is recorded yet for the small choices listed in [§4](04-solution-strategy.md) (state, carousels, layout units). They are visible in the code and are not significant enough for an ADR.

**Evidence:** `docs/04-adr/README.md`, git history (first commits of 2026-05-08)
