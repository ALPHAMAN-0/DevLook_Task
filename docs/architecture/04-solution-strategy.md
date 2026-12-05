# 4. Solution strategy

The app is a static, client-side React page. Each homepage section is one component. Content is kept in each component. The build produces files that GitHub Pages serves.

| Area | Choice | Why (as visible in the code) | Record |
|------|--------|------------------------------|--------|
| Framework | React 18 with Vite 5 | Component model and a fast build. `mobile version/src/main.jsx` mounts the app with `createRoot`. | [ADR-0002](../adr/0002-use-react-with-vite-for-the-spa.md) |
| Styling | Tailwind CSS 4 utilities plus one global stylesheet | Theme tokens and font faces in `mobile version/src/styles.css`. | [ADR-0003](../adr/0003-style-with-tailwind-css-v4.md) |
| Content | Constants inside each component | No API, CMS or content files in the repo. | [ADR-0005](../adr/0005-keep-homepage-content-inline-in-components.md) |
| Hosting | GitHub Pages, built by GitHub Actions | `.github/workflows/deploy.yml` on push to `main`. | [ADR-0004](../adr/0004-publish-to-github-pages-via-actions.md) |
| Routing | None | App.jsx renders one page with no routes. | Not applicable: no routing is used. |
| State | Local React state | `menuOpen` is held in `App.jsx` and passed to the two header components. Scroll state is local to FloatingHeader.jsx. | Not recorded as an ADR: a small choice visible in the code. |
| Carousels | Swiper for the logo strip. Native CSS scroll-snap for the two card rows. | AgencyBehind.jsx imports Swiper. LegacyMaking.jsx and WhatsNext.jsx use `snap-x`. | Not recorded as an ADR: a small choice visible in the code. |
| Fidelity to the live site | Rebuilt as React components | The README describes injecting the live HTML. The code does not do that. | See [ADR-0002](../adr/0002-use-react-with-vite-for-the-spa.md), Alternative 3. |

The README describes an earlier approach: it fetches the live homepage HTML and injects it. The files for that approach are not in the repo. The repo does not record when or why the approach changed. (inferred) The change makes the app independent of the live site's markup.
