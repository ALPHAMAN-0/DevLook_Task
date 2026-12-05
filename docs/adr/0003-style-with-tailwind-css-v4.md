# ADR-0003: Style with Tailwind CSS 4 and one global stylesheet

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the earliest evidence is the committed `mobile version/vite.config.js`, whose date is not recorded in the repo.

## Context
The page must match the live site's fonts, colours and spacing. The README says the app "keeps custom styles minimal to avoid overriding the original CSS". `mobile version/vite.config.js` adds the `@tailwindcss/vite` plugin. `mobile version/src/styles.css` imports Tailwind, declares colour tokens with `@theme`, and loads five Saans font weights from `mobile version/public/fonts`. Components use utility classes directly.

## Decision
We style components with Tailwind CSS 4 utility classes. A single global stylesheet, `mobile version/src/styles.css`, holds the theme tokens, the font faces and the marquee keyframes.

## Alternatives Considered
### Alternative 1: One plain CSS file per component
- **Pros**: Styles sit next to each component. No utility classes in JSX.
- **Cons**: More files to keep in step. Class names need care to avoid clashes.
- **Why not**: (inferred) The repo does not say.

### Alternative 2: CSS-in-JS
- **Pros**: Styles live in the component.
- **Cons**: Runtime cost and an extra library.
- **Why not**: (inferred) The repo does not say. No such library is in `mobile version/package.json`.

## Consequences
### Positive
- Theme tokens such as `grey-900` and `mint` are defined once.
- Layout and colour changes stay in the JSX that uses them.

### Negative
- Class strings get long. `mobile version/src/components/Header.jsx` is an example.

### Risks
- Tailwind 4 is a major version with a different configuration model from version 3. Upgrades need care.
