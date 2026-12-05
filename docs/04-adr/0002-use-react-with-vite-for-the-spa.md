---
status: accepted
date: 2026-05-08
decision-makers: project maintainers
---

# Use React with Vite for the single-page app

## Context and Problem Statement

The homepage has several interactive parts: a header that hides on scroll, a menu with state, and three carousels. The page must build to static files for hosting on GitHub Pages. Which framework and build tool should the app use?

## Decision Drivers

* The menu and the scroll-linked header need component state.
* The output must be static files, with no server.
* Each homepage section should be one unit that is easy to change.

## Considered Options

* React 18 with Vite 5
* Plain HTML, CSS and JavaScript
* A meta-framework such as Next.js
* Inject the live homepage HTML at runtime

## Decision Outcome

Chosen option: "React 18 with Vite 5", because it gives one component per section, local state for the menu and the header, and one build command that writes static files. `mobile version/src/main.jsx` mounts the app with `ReactDOM.createRoot`. `mobile version/package.json` declares `react` and `react-dom` at `^18.3.1` and `vite` at `^5.4.2`, with `@vitejs/plugin-react` as the Vite plugin.

### Consequences

* Good, because the dev server and the production build are each one npm command (`npm run dev`, `npm run build`).
* Good, because each section is its own file, so changes stay small.
* Good, because `mobile version/package-lock.json` pins the installed versions, and CI installs with `npm ci`.
* Bad, because the caret ranges allow minor and patch updates on a fresh install (inferred from the manifest).
* Bad, because the page is rendered in the browser, so search engines see the content only after scripts run (inferred).

### Confirmation

`mobile version/package.json` lists `react`, `react-dom` and `vite`, and `mobile version/src/main.jsx` is the single mount point. A move to another framework needs a new ADR.

## Pros and Cons of the Options

### Plain HTML, CSS and JavaScript

* Good, because no build step is needed and any static host works.
* Bad, because menu state and per-section logic are harder to keep apart (inferred).

### A meta-framework such as Next.js

* Good, because it offers server rendering and built-in routing.
* Bad, because it adds setup, and this app uses no routes and no server features (inferred).

### Inject the live homepage HTML at runtime

* Good, because it is the closest match to the live site with the least code. The README describes this approach.
* Bad, because it depends on third-party markup and on local copies of its assets. The files that the README names, `LegacyPage.jsx` and `public/riseatseven.html`, are not in the repository. The approach was dropped, but the repository does not record why (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. The original decision date is unknown; the earliest evidence is `mobile version/package.json`, first added on 2026-05-08 (commit `3ca00ee`). Evidence: `mobile version/package.json`, `mobile version/package-lock.json`, `mobile version/src/main.jsx`, `mobile version/vite.config.js`. The original reasoning was not recorded; points marked (inferred) are reconstructed.

Related: [ADR-0003](0003-style-with-tailwind-css-v4.md), [ADR-0004](0004-publish-to-github-pages-via-actions.md).
