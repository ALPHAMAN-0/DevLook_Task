# 4. Solution strategy

The app is a static, client-side React page. Each homepage section is one component. Content is kept in each component. The build produces files that GitHub Pages serves.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Framework and component model | React 18 with Vite 5. `mobile version/src/main.jsx` mounts the app with `createRoot`. | [ADR-0002](../04-adr/0002-use-react-with-vite-for-the-spa.md) |
| Styling and visual fidelity (NFR-02) | Tailwind CSS 4 utility classes, plus one global stylesheet with theme tokens and font faces (`mobile version/src/styles.css`). | [ADR-0003](../04-adr/0003-style-with-tailwind-css-v4.md) |
| Content | Constants inside each component. No API, CMS or content file in the repository. | [ADR-0005](../04-adr/0005-keep-homepage-content-inline-in-components.md) |
| Hosting and publishing (FR-17) | GitHub Pages, built by GitHub Actions on each push to `main`. | [ADR-0004](../04-adr/0004-publish-to-github-pages-via-actions.md) |
| Routing | None. `App.jsx` renders one page with no routes. | Not applicable: no routing is used. |
| State | Local React state. `menuOpen` is held in `App.jsx` and passed to the two header components. The scroll state is local to `FloatingHeader.jsx`. The active menu group is local to `Header.jsx`. | Not recorded as an ADR: a small choice visible in the code. |
| Carousels and card rows | Swiper for the logo strip (`AgencyBehind.jsx`). Native CSS scroll-snap (`snap-x`) for the card rows in `LegacyMaking.jsx` and `WhatsNext.jsx`. | Not recorded as an ADR: a small choice visible in the code. |
| Mobile layout (NFR-01) | Widths in viewport units such as `w-[85vw]`, a 640 pixel breakpoint for the logo strip, and a viewport meta tag. | Not recorded as an ADR: a small choice visible in the code. |
| Fidelity to the live site | Rebuilt as React components, not injected HTML. | See [ADR-0002](../04-adr/0002-use-react-with-vite-for-the-spa.md), alternative 3. |
| Static output and no server (NFR-07) | `vite build` writes static files to `mobile version/dist`. No runtime server code. | [ADR-0004](../04-adr/0004-publish-to-github-pages-via-actions.md) |

The README describes an earlier approach: it fetches the live homepage HTML and injects it into a React shell. The files for that approach are not in the repository, and the README's refresh step cannot run (FR-16, not implemented). The repository does not record when or why the approach changed (inferred). The change makes the app independent of the live site's markup.

**Evidence:** `mobile version/src/main.jsx`, `mobile version/src/App.jsx`, `mobile version/src/styles.css`, `mobile version/src/components/AgencyBehind.jsx`, `mobile version/src/components/LegacyMaking.jsx`, `mobile version/src/components/WhatsNext.jsx`, `README.md`
