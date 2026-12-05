---
status: accepted
date: 2026-05-08
decision-makers: project maintainers
---

# Style with Tailwind CSS 4 and one global stylesheet

## Context and Problem Statement

The page must match the live site's fonts, colours and spacing. The README says the app "keeps custom styles minimal to avoid overriding the original CSS". How should the app be styled so that the look is set in one place and the components stay small?

## Decision Drivers

* Fonts, colours and spacing must match the live homepage.
* Theme values should be defined once.
* Custom CSS should stay small.

## Considered Options

* Tailwind CSS 4 utility classes, with one global stylesheet
* One plain CSS file per component
* CSS-in-JS

## Decision Outcome

Chosen option: "Tailwind CSS 4 utility classes, with one global stylesheet", because the utility classes sit in the JSX that uses them, and the theme tokens, font faces and marquee keyframes live in one file, `mobile version/src/styles.css`. `mobile version/vite.config.js` adds the `@tailwindcss/vite` plugin. `mobile version/src/styles.css` imports Tailwind, declares the colour tokens with `@theme`, and loads five Saans font weights from `mobile version/public/fonts`.

### Consequences

* Good, because theme tokens such as `grey-900` and `mint` are defined once.
* Good, because layout and colour changes stay in the JSX that uses them.
* Bad, because class strings get long. `mobile version/src/components/Header.jsx` is an example.
* Bad, because Tailwind 4 uses a different configuration model from version 3, so upgrades need care.

### Confirmation

`mobile version/package.json` lists `tailwindcss` and `@tailwindcss/vite`, and `mobile version/src/styles.css` is the only global stylesheet, imported once in `mobile version/src/main.jsx`. A second global stylesheet, or a CSS-in-JS library, needs a new ADR.

## Pros and Cons of the Options

### One plain CSS file per component

* Good, because the styles sit next to each component, and the JSX has no utility classes.
* Bad, because there are more files to keep in step, and class names need care to avoid clashes.
* Neutral, because the repository does not say why this option was not chosen (inferred).

### CSS-in-JS

* Good, because the styles live in the component.
* Bad, because it adds a runtime cost and an extra library. No such library is in `mobile version/package.json` (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. The original decision date is unknown; the earliest evidence is `mobile version/vite.config.js` and `mobile version/src/styles.css`, both first added on 2026-05-08 (commit `3ca00ee`). Evidence: `mobile version/vite.config.js`, `mobile version/src/styles.css`, `mobile version/src/main.jsx`, `mobile version/package.json`. The original reasoning was not recorded; points marked (inferred) are reconstructed.

Related: [ADR-0002](0002-use-react-with-vite-for-the-spa.md).
