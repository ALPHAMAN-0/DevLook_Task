# Requirements Traceability Matrix

The requirements below come from two places: the repository's README (scope, setup, deployment and the verification checklist), and the behaviour that the code clearly implements. Each row was traced against commit `96aad0a` on 2026-12-06. The repository has no requirements file, issue list or user stories. Rows marked `README.md` come from the README. Rows marked `Inferred from code` come from reading the components and the build files. Requirement IDs are never renumbered or reused.

**Status legend:** `Implemented` (code exists and does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in code) · `Unverified` (code exists, but reading it cannot tell whether it works) · `Removed` (dropped, kept for history).

**Verification:** no automated test exists in the repository. Every row shows `None (no automated test)`.

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | The homepage shows eight sections inside `main`, in a fixed order, then the footer. | README.md (homepage only), Inferred from code | [§5](../02-arc42/05-building-block-view.md), [C4 L2](../03-c4-model/02-container.md) | `mobile version/src/App.jsx` | None (no automated test) | Implemented |
| FR-02 | The floating header opens and closes the full-screen menu. Opening the menu locks page scroll. | README.md (hamburger menu), Inferred from code | [§6](../02-arc42/06-runtime-view.md), [§5](../02-arc42/05-building-block-view.md) | `mobile version/src/components/FloatingHeader.jsx`, `mobile version/src/components/Header.jsx`, `mobile version/src/App.jsx` | None (no automated test) | Implemented |
| FR-03 | The menu shows navigation groups that expand to show child links. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `mobile version/src/components/Header.jsx` | None (no automated test) | Implemented |
| FR-04 | The floating header hides when the user scrolls down and shows again when the user scrolls up. | README.md (hamburger menu behaviour), Inferred from code | [§6](../02-arc42/06-runtime-view.md) | `mobile version/src/components/FloatingHeader.jsx` | None (no automated test) | Implemented |
| FR-05 | The hero shows a headline over a random background image from a list of six. | README.md (verification checklist: hero background), Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#randomness) | `mobile version/src/components/Hero.jsx` | None (no automated test) | Implemented |
| FR-06 | The agency section shows a scrolling carousel of client logos and names. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `mobile version/src/components/AgencyBehind.jsx` | None (no automated test) | Implemented |
| FR-07 | The page shows two call-to-action buttons and an intro line. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `mobile version/src/components/CtaButtons.jsx` | None (no automated test) | Implemented |
| FR-08 | The page shows a list of featured case-study cards with a link on each. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-keep-homepage-content-inline-in-components.md) | `mobile version/src/components/FeaturedWork.jsx` | None (no automated test) | Implemented |
| FR-09 | The page shows a services list and a "View All Services" button. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `mobile version/src/components/Services.jsx` | None (no automated test) | Partial |
| FR-10 | The page shows a looping ticker of text and images with the words "Chasing Consumers" and "Not Algorithms". | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `mobile version/src/components/ChasingConsumers.jsx` | None (no automated test) | Implemented |
| FR-11 | The page shows swipeable "Legacy In The Making" cards with a progress bar that follows the scroll position. | Inferred from code | [§6](../02-arc42/06-runtime-view.md), [§8](../02-arc42/08-crosscutting-concepts.md#motion) | `mobile version/src/components/LegacyMaking.jsx` | None (no automated test) | Implemented |
| FR-12 | The page shows news cards with a progress bar and an "Explore More Thoughts" button. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `mobile version/src/components/WhatsNext.jsx` | None (no automated test) | Partial |
| FR-13 | The footer shows a newsletter email field that the user can submit. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#input-validation), [§11](../02-arc42/11-risks-and-technical-debt.md) | `mobile version/src/components/Footer.jsx` | None (no automated test) | Partial |
| FR-14 | The footer shows links, social links and legal text. | Inferred from code | [§5](../02-arc42/05-building-block-view.md) | `mobile version/src/components/Footer.jsx` | None (no automated test) | Implemented |
| FR-15 | The project provides `dev`, `build` and `preview` npm scripts. | README.md (Scripts) | [§7](../02-arc42/07-deployment-view.md) | `mobile version/package.json` | None (no automated test) | Implemented |
| FR-16 | The cached live homepage HTML is refreshed with a `curl` command. | README.md (Updating the Live HTML) | [§3](../02-arc42/03-context-and-scope.md), [ADR-0002](../04-adr/0002-use-react-with-vite-for-the-spa.md) | None. The files the README names (LegacyPage.jsx and public/riseatseven.html) are not in the repository. | None (no automated test) | Not implemented |
| FR-17 | Every push to `main` builds the app and publishes it to GitHub Pages. | README.md (GitHub Pages Deployment) | [§7](../02-arc42/07-deployment-view.md), [ADR-0004](../04-adr/0004-publish-to-github-pages-via-actions.md) | `.github/workflows/deploy.yml` | None (no automated test) | Implemented |
| FR-18 | The built app uses the repository name as its base path. | README.md (GitHub Pages Deployment) | [§7](../02-arc42/07-deployment-view.md), [ADR-0004](../04-adr/0004-publish-to-github-pages-via-actions.md) | `mobile version/vite.config.js` | None (no automated test) | Implemented |
| FR-19 | The floating header, the menu and the footer each show the brand wordmark. | Inferred from code | [§5](../02-arc42/05-building-block-view.md), [C4 L3](../03-c4-model/03-component.md) | `mobile version/src/components/Wordmark.jsx`, `mobile version/src/components/FloatingHeader.jsx`, `mobile version/src/components/Header.jsx`, `mobile version/src/components/Footer.jsx` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | The layout is built for a mobile viewport, for example 390 by 844 pixels. | README.md (Scope, Run dev) | [§8](../02-arc42/08-crosscutting-concepts.md#responsive-layout), [§10](../02-arc42/10-quality-requirements.md) | `mobile version/index.html`, `mobile version/src/styles.css` | None (no automated test) | Unverified |
| NFR-02 | Fonts, colours and layout match the live homepage. | README.md (Approach, Verification checklist) | [§10](../02-arc42/10-quality-requirements.md), [ADR-0003](../04-adr/0003-style-with-tailwind-css-v4.md) | `mobile version/src/styles.css`, `mobile version/public/fonts` | None (no automated test) | Unverified |
| NFR-03 | Images below the first screen load lazily. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#performance) | `mobile version/src/components/AgencyBehind.jsx`, `mobile version/src/components/Services.jsx`, `mobile version/src/components/LegacyMaking.jsx`, `mobile version/src/components/WhatsNext.jsx` | None (no automated test) | Implemented |
| NFR-04 | React StrictMode is off, so effects do not run twice in development. | README.md (Notes) | [§2](../02-arc42/02-architecture-constraints.md) | `mobile version/src/main.jsx` | None (no automated test) | Implemented |
| NFR-05 | The app runs on Node.js 18 or later and npm 9 or later. | README.md (Requirements) | [§2](../02-arc42/02-architecture-constraints.md), [§11](../02-arc42/11-risks-and-technical-debt.md) | `mobile version/package.json`, `.github/workflows/deploy.yml` (uses Node 20) | None (no automated test) | Unverified |
| NFR-06 | Icon-only controls have accessible names. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#accessibility) | `mobile version/src/components/Header.jsx`, `mobile version/src/components/FloatingHeader.jsx`, `mobile version/src/components/Footer.jsx` | None (no automated test) | Partial |
| NFR-07 | The app makes no network calls of its own. Only images and avatars load from third-party hosts. | Inferred from code | [§8](../02-arc42/08-crosscutting-concepts.md#network-calls-and-error-handling), [§3](../02-arc42/03-context-and-scope.md) | `mobile version/src/` (no `fetch`, XHR or client library) | None (no automated test) | Implemented |
| NFR-08 | Each homepage section is one component file, and `App.jsx` lists the sections in order. | `ARCHITECTURE.md` (Where things go), Inferred from code | [§10](../02-arc42/10-quality-requirements.md) (QS-03), [§2](../02-arc42/02-architecture-constraints.md#conventions) | `mobile version/src/App.jsx`, `mobile version/src/components/` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 27 (19 FR, 8 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 19 / 4 / 1 / 3 / 0 |

## Gaps

**No automated test:** all 27 rows. The repository has no test files and no test script in `mobile version/package.json`.

**Stated but not implemented:**

- FR-16: the README's refresh step needs `LegacyPage.jsx` and `public/riseatseven.html`. Neither is in the repository.
- NFR-02: the README's "pixel-accurate" goal depends on the injected live HTML approach, which is not in the code. See [ADR-0002](../04-adr/0002-use-react-with-vite-for-the-spa.md).

**Partly working:**

- FR-09 and FR-12: two buttons have no action.
- FR-13: the newsletter field can be filled in, but the submit button is disabled and nothing is sent.
- NFR-06: some controls lack labels. Decorative images use an empty `alt`, which is correct, but the review did not check every control.

**Unverified:** NFR-01 and NFR-02 need a visual check on a phone-sized viewport. NFR-05 needs a Node 18 run, which CI does not do (CI uses Node 20).

**Behaviour not covered by any row:** almost every link calls `preventDefault`, so clicks do not navigate. This affects the menu, the footer and the cards. See [§11](../02-arc42/11-risks-and-technical-debt.md), R-01.

**New rows in this update:** FR-19, NFR-07 and NFR-08. They describe behaviour that the code already has and that the earlier matrix did not list.
