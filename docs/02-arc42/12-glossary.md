# 12. Glossary

This section defines the terms used in the code and in these docs, sorted alphabetically.

| Term | Definition |
|------|------------|
| ADR | Architecture Decision Record. A short, numbered record of one decision. See [the ADR index](../04-adr/README.md). |
| arc42 | The architecture documentation template used in this folder. See [arc42.org](https://arc42.org). |
| Base path | The URL prefix that Vite adds to asset links. Set to `/DevLook_Task/` in `mobile version/vite.config.js`. |
| C4 model | A set of architecture diagrams at four zoom levels (context, container, component, code). See [the C4 pages](../03-c4-model/README.md). |
| Caret range | A version range such as `^18.3.1` that allows newer minor and patch versions on install. |
| Category leaderboard banner | The banner text at the top of the page. It is a link, and its click is blocked. |
| Floating header | The fixed bar with the logo and the menu toggle. It is `FloatingHeader.jsx`. |
| Hamburger menu | The menu toggle with three lines. It opens the full-screen menu in `Header.jsx`. The toggle draws two bars that turn into a cross when the menu is open. |
| Hero | The full-screen first section, with a background image and a headline. It is `Hero.jsx`. |
| MADR | Markdown Architectural Decision Records, the ADR format used in `docs/04-adr/`. |
| Marquee | A horizontal ticker that scrolls text or images in a loop. The `Marquee.jsx` component is not used. The ticker in use is `ChasingConsumers.jsx`. |
| Pages artifact | The build output that the deploy workflow uploads to GitHub Pages. |
| Rise at Seven | The agency whose homepage this app copies. It is named in the README. |
| RTM | Requirements traceability matrix. See [the RTM](../05-rtm/README.md). |
| RTM ID | A requirement ID, such as FR-01 or NFR-02. IDs never change and are never reused. |
| Saans | The font family whose five weights are in `mobile version/public/fonts`. |
| Scroll-snap | A CSS feature that stops a scrolling row on each card. The two card rows use it. |
| Swiper | The carousel library used for the client logo strip. |
| Tailwind utility | A small CSS class, such as `px-4`, applied in JSX. |
| Theme token | A named colour in `styles.css`, such as `grey-900` or `mint`. |
| Wordmark | The inline SVG logo with the text "Rise at Seven". It is `Wordmark.jsx`. |

**Evidence:** `mobile version/src/components/`, `mobile version/src/styles.css`, `mobile version/vite.config.js`, `mobile version/package.json`, `README.md`
