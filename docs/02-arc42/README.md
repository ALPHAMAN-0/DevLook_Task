# arc42: architecture of the Mobile Homepage

The Mobile Homepage is a mobile replica of the homepage of the riseatseven.com agency site. It is a static single-page app, built with React 18 and Vite 5, in the `mobile version/` folder. It has no server, no API and no database. GitHub Actions builds it on each push to `main`, and GitHub Pages serves the result. Content and images are held in the code or loaded from third-party hosts.

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | A mobile homepage replica with a hamburger menu and a hidden-on-scroll header. Four quality goals. |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Node 18+ for local work, Node 20 in CI, Vite base path `/DevLook_Task/`, static output only. |
| 3 | [Context and scope](03-context-and-scope.md) | The visitor, the maintainer, the image CDN, randomuser.me and GitHub. No orders, forms or logins. |
| 4 | [Solution strategy](04-solution-strategy.md) | Static React components, Tailwind CSS 4 with one global stylesheet, content inline, published by GitHub Pages. |
| 5 | [Building block view](05-building-block-view.md) | One app shell, a header pair, a hero, seven content sections, a footer and a logo component. |
| 6 | [Runtime view](06-runtime-view.md) | First page load, opening the menu, and the scroll-linked header. |
| 7 | [Deployment view](07-deployment-view.md) | Build on GitHub Actions, publish to GitHub Pages at `/DevLook_Task/`. No environment variables. |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Newsletter input, styling, responsive layout, accessibility, motion, performance and link handling. |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Five MADR records: React with Vite, Tailwind CSS 4, GitHub Pages, inline content, and the record format. |
| 10 | [Quality requirements](10-quality-requirements.md) | Five quality scenarios. Most are checked by hand, none by an automated test. |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Dead links, a stub newsletter form, copied content, no tests, and history that shows injected code. |
| 12 | [Glossary](12-glossary.md) | Terms used in the code and the docs: base path, floating header, hero, marquee, wordmark. |

## Quick tour

For a 10-minute overview, read §1 (what it is), §3 (who uses it), §4 (how it is built) and §5 (the components). The diagrams are on the [C4 model pages](../03-c4-model/README.md). The requirements, with their status, are in the [requirements traceability matrix](../05-rtm/README.md).

**Evidence:** `README.md`, `ARCHITECTURE.md`, `mobile version/src/App.jsx`, `.github/workflows/deploy.yml`
