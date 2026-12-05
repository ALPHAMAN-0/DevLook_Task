# Requirements traceability matrix

Last updated: 2026-12-05.

## 1. Sources and legend

**Sources.** The repo has no requirements file, issue list or user stories. Requirements come from two places:

- `README.md`: the stated scope, the setup steps, the deployment steps and the verification checklist. Marked `README.md`.
- The code and config: behaviour visible in the components and the build files. Marked `Inferred from code`.

**Status legend.**

| Status | Meaning |
|--------|---------|
| Implemented | The code does what the requirement says, as far as static reading shows. |
| Partial | Some of the requirement is in the code. A part is missing or does nothing. |
| Not implemented | The requirement is documented but the code for it is missing. |
| Unverified | Static reading cannot tell whether the requirement holds. |

**Verification.** No automated test exists in the repo. Every row shows `None (no automated test)`.

## 2. Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | The homepage shows eight sections inside main, in a fixed order, then the footer. | README.md (homepage only), Inferred from code | [§5](../architecture/05-building-block-view.md) | `mobile version/src/App.jsx` | None (no automated test) | Implemented |
| FR-02 | The floating header opens and closes the full-screen menu. Opening the menu locks page scroll. | README.md (hamburger menu), Inferred from code | [§6](../architecture/06-runtime-view.md) | `mobile version/src/components/FloatingHeader.jsx`, `mobile version/src/components/Header.jsx`, `mobile version/src/App.jsx` | None (no automated test) | Implemented |
| FR-03 | The menu shows navigation groups that expand to show child links. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `mobile version/src/components/Header.jsx` | None (no automated test) | Implemented |
| FR-04 | The floating header hides when the user scrolls down and shows again when the user scrolls up. | README.md (hamburger menu behaviour), Inferred from code | [§6](../architecture/06-runtime-view.md) | `mobile version/src/components/FloatingHeader.jsx` | None (no automated test) | Implemented |
| FR-05 | The hero shows a headline over a random background image from a list of six. | README.md (verification checklist: hero background), Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `mobile version/src/components/Hero.jsx` | None (no automated test) | Implemented |
| FR-06 | The agency section shows a scrolling carousel of client logos and names. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `mobile version/src/components/AgencyBehind.jsx` | None (no automated test) | Implemented |
| FR-07 | The page shows two call-to-action buttons and an intro line. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `mobile version/src/components/CtaButtons.jsx` | None (no automated test) | Implemented |
| FR-08 | The page shows a list of featured case-study cards with a link on each. | Inferred from code | [§5](../architecture/05-building-block-view.md), [ADR-0005](../adr/0005-keep-homepage-content-inline-in-components.md) | `mobile version/src/components/FeaturedWork.jsx` | None (no automated test) | Implemented |
| FR-09 | The page shows a services list and a "View All Services" button. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `mobile version/src/components/Services.jsx` | None (no automated test) | Partial |
| FR-10 | The page shows a looping ticker of text and images with the words "Chasing Consumers" and "Not Algorithms". | Inferred from code | [§5](../architecture/05-building-block-view.md) | `mobile version/src/components/ChasingConsumers.jsx` | None (no automated test) | Implemented |
| FR-11 | The page shows swipeable "Legacy In The Making" cards with a progress bar that follows the scroll position. | Inferred from code | [§6](../architecture/06-runtime-view.md) | `mobile version/src/components/LegacyMaking.jsx` | None (no automated test) | Implemented |
| FR-12 | The page shows news cards with a progress bar and an "Explore More Thoughts" button. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `mobile version/src/components/WhatsNext.jsx` | None (no automated test) | Partial |
| FR-13 | The footer shows a newsletter email field that the user can submit. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md), [§11](../architecture/11-risks-and-technical-debt.md) | `mobile version/src/components/Footer.jsx` | None (no automated test) | Partial |
| FR-14 | The footer shows links, social links and legal text. | Inferred from code | [§5](../architecture/05-building-block-view.md) | `mobile version/src/components/Footer.jsx` | None (no automated test) | Implemented |
| FR-15 | The project provides `dev`, `build` and `preview` npm scripts. | README.md (Scripts) | [§7](../architecture/07-deployment-view.md) | `mobile version/package.json` | None (no automated test) | Implemented |
| FR-16 | The cached live homepage HTML is refreshed with a `curl` command. | README.md (Updating the Live HTML) | [§3](../architecture/03-context-and-scope.md), [ADR-0002](../adr/0002-use-react-with-vite-for-the-spa.md) | None. The files the README names, LegacyPage.jsx and public/riseatseven.html, are not in the repo. | None (no automated test) | Not implemented |
| FR-17 | Every push to `main` builds the app and publishes it to GitHub Pages. | README.md (GitHub Pages Deployment) | [§7](../architecture/07-deployment-view.md), [ADR-0004](../adr/0004-publish-to-github-pages-via-actions.md) | `.github/workflows/deploy.yml` | None (no automated test) | Implemented |
| FR-18 | The built app uses the repository name as its base path. | README.md (GitHub Pages Deployment) | [§7](../architecture/07-deployment-view.md), [ADR-0004](../adr/0004-publish-to-github-pages-via-actions.md) | `mobile version/vite.config.js` | None (no automated test) | Implemented |

## 3. Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | The layout is built for a mobile viewport, for example 390 by 844 pixels. | README.md (Scope, Run dev) | [§8](../architecture/08-crosscutting-concepts.md), [§10](../architecture/10-quality-requirements.md) | `mobile version/index.html`, `mobile version/src/styles.css` | None (no automated test) | Unverified |
| NFR-02 | Fonts, colours and layout match the live homepage. | README.md (Approach, Verification checklist) | [§10](../architecture/10-quality-requirements.md), [ADR-0003](../adr/0003-style-with-tailwind-css-v4.md) | `mobile version/src/styles.css`, `mobile version/public/fonts` | None (no automated test) | Unverified |
| NFR-03 | Images below the first screen load lazily. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `mobile version/src/components/AgencyBehind.jsx`, `mobile version/src/components/Services.jsx` | None (no automated test) | Implemented |
| NFR-04 | React StrictMode is off, so effects do not run twice in development. | README.md (Notes) | [§2](../architecture/02-architecture-constraints.md) | `mobile version/src/main.jsx` | None (no automated test) | Implemented |
| NFR-05 | The app runs on Node.js 18 or later and npm 9 or later. | README.md (Requirements) | [§2](../architecture/02-architecture-constraints.md), [§11](../architecture/11-risks-and-technical-debt.md) | `mobile version/package.json`, `.github/workflows/deploy.yml` (uses Node 20) | None (no automated test) | Unverified |
| NFR-06 | Icon-only controls have accessible names. | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `mobile version/src/components/Header.jsx`, `mobile version/src/components/FloatingHeader.jsx`, `mobile version/src/components/Footer.jsx` | None (no automated test) | Partial |

## 4. Coverage summary

| Measure | Count |
|---------|-------|
| Functional requirements (FR) | 18 |
| Non-functional requirements (NFR) | 6 |
| Total requirements | 24 |
| With automated tests | 0 |
| Implemented | 16 (14 FR, 2 NFR) |
| Partial | 4 (FR-09, FR-12, FR-13, NFR-06) |
| Not implemented | 1 (FR-16) |
| Unverified | 3 (NFR-01, NFR-02, NFR-05) |

## 5. Gaps

**Requirements without tests.** All 24 rows. The repo has no test files and no test script in `mobile version/package.json`.

**Documented features missing from the code.**

- FR-16: the README's refresh step needs LegacyPage.jsx and public/riseatseven.html. Neither is in the repo.
- NFR-02: the README's "pixel-accurate" goal depends on the injected live HTML approach, which is not in the code. See [ADR-0002](../adr/0002-use-react-with-vite-for-the-spa.md).

**Partly working features.**

- FR-09 and FR-12: two buttons have no action.
- FR-13: the newsletter field can be filled in, but the submit button is disabled and nothing is sent.
- NFR-06: some controls lack labels. Decorative images use an empty `alt`, which is correct, but the review did not check every control.

**Behaviour not covered by any row.** Almost every link calls `preventDefault`, so clicks do not navigate. This affects the menu, the footer and the cards. See [§11](../architecture/11-risks-and-technical-debt.md), risk R-01.
