# 1. Introduction and goals

This section says what the Mobile Homepage does and which qualities matter most. The app is a static React page that copies the look of the riseatseven.com homepage for a phone-sized layout. It takes no orders, forms or logins.

## Requirements overview

The full list of requirements, with status and evidence, is in the [RTM](../05-rtm/README.md). The main features are:

- A floating header with the logo and a menu toggle. It hides when the user scrolls down and shows again when the user scrolls up (FR-04). See [RTM](../05-rtm/README.md#functional-requirements).
- A full-screen menu with expandable groups. Opening it locks page scroll (FR-02, FR-03).
- A hero with a headline over one of six background images, picked at random on each load (FR-05).
- A logo carousel, two call-to-action buttons and a featured case-study list (FR-06, FR-07, FR-08).
- A services list, a looping ticker, two horizontal card rows with progress bars, and a news row (FR-09 to FR-12).
- A footer with a newsletter field, links and legal text (FR-13, FR-14).
- A build with `dev`, `build` and `preview` scripts, published to GitHub Pages on each push to `main` (FR-15, FR-17, FR-18).

The full section order is in [§5](05-building-block-view.md).

## Quality goals

| Priority | Quality goal (ISO 25010) | Motivation | Requirement |
|----------|--------------------------|------------|-------------|
| 1 | Compatibility: visual fidelity to the live homepage on a phone | The README names fidelity as the purpose. The motivation is taken from the README (inferred priority: the README does not rank the goals). | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 2 | Portability: a static build with no server | The build output is static files, and the README and the manifest show no server (inferred priority). | NFR-07 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 3 | Maintainability: one component file per section | `ARCHITECTURE.md` describes adding a section as one file and one import (inferred priority). | NFR-08 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 4 | Usability: the layout fits a phone and the menu opens and closes | The README verification checklist names the layout and the menu (inferred priority). | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)), FR-02 |

Priorities are inferred from the README and the code. The README does not rank them. The quality scenarios are in [§10](10-quality-requirements.md).

## Stakeholders

| Role | Expectation |
|------|-------------|
| Site owner (the agency whose homepage is copied) | Its content and brand appear in the page. The repository does not name the owner's staff (inferred). |
| Maintainer | Keeps the page close to the live site, changes sections and pushes to `main` (inferred). |
| Visitor | A fast page that works on a phone, with a menu that opens and closes (inferred). |

**Evidence:** `README.md`, `ARCHITECTURE.md`, `mobile version/src/App.jsx`, `mobile version/src/components/FloatingHeader.jsx`, `mobile version/src/components/Hero.jsx`
