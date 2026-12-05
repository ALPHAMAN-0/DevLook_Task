# ADR-0002: Use React with Vite for the single-page app

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the earliest evidence is the committed `mobile version/package.json`, whose date is not recorded in the repo.

## Context
The homepage has several interactive parts: a header that hides on scroll, a menu with state, and three carousels. The page must build to static files for hosting on GitHub Pages. `mobile version/package.json` declares React 18.3.1 and Vite 5.4.2 with caret ranges. `mobile version/src/main.jsx` mounts `App` with `ReactDOM.createRoot`.

## Decision
We build the homepage as a React 18 app. Vite 5 bundles it with the `@vitejs/plugin-react` plugin.

## Alternatives Considered
### Alternative 1: Plain HTML, CSS and JavaScript
- **Pros**: No build step. Works from any static host.
- **Cons**: Menu state and per-section logic are harder to keep apart.
- **Why not**: (inferred) The repo does not say. Component files suggest the team wanted one unit per section.

### Alternative 2: A meta-framework such as Next.js
- **Pros**: Server rendering and built-in routing.
- **Cons**: More setup. The app uses no routes and no server features.
- **Why not**: (inferred) The repo has no server code and needs only static output.

### Alternative 3: Inject the live homepage HTML at runtime
- **Pros**: Closest match to the live site with the least code. The README describes this approach.
- **Cons**: Depends on third-party markup and on local copies of its assets.
- **Why not**: The files that the README names, LegacyPage.jsx and riseatseven.html, are not in the repo. (inferred) The approach was dropped in favour of React components, but the repo does not record why.

## Consequences
### Positive
- Fast local dev server and a single build command.
- Each section is its own file, so changes stay small.

### Negative
- The homepage is rendered in the browser. Search engines see the content only after scripts run. (inferred)

### Risks
- Caret ranges allow minor and patch updates on install. The lock file in `mobile version/package-lock.json` keeps the installed versions fixed.
