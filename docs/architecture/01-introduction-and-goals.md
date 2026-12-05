# 1. Introduction and goals

## Purpose

DevLook_Task is a mobile homepage replica for riseatseven.com. The README describes it as a "pixel-accurate mobile homepage replica" built with a Vite and React wrapper. The stated scope is the homepage only, in a mobile layout, with the hamburger menu and its mobile behaviour (`README.md`).

## Key features

- A banner and a floating header. The header hides when the user scrolls down and returns when they scroll up (`mobile version/src/components/FloatingHeader.jsx`).
- A full-screen menu with expandable navigation groups (`mobile version/src/components/Header.jsx`).
- A hero with a random background image and a headline (`mobile version/src/components/Hero.jsx`).
- A client logo carousel, call-to-action buttons, featured case studies and a services list.
- A looping text ticker, two horizontal card rows with progress bars, and a footer with a newsletter field, links and legal text.

The full section order is in [§5](05-building-block-view.md).

## Quality goals

| Priority | Goal | Evidence |
|----------|------|----------|
| 1 | Visual fidelity to the live homepage on mobile | README.md (purpose and verification checklist) |
| 2 | Simple static build with no server | mobile version/package.json, .github/workflows/deploy.yml |
| 3 | Content is easy to find and change, per section | ARCHITECTURE.md ("Where things go"), mobile version/src/App.jsx |
| 4 | Publishing on every push to main with no manual step | .github/workflows/deploy.yml |

Priorities are inferred from the README and the code. The README does not rank them.

## Stakeholders

| Stakeholder | Interest |
|-------------|----------|
| Repository maintainers | Keep the page close to the live site and deploy changes (inferred) |
| Visitors of the published page | A fast, working page on a phone (inferred) |
| Owners of riseatseven.com | Their content and brand appear in the page. The repo does not name them. (inferred) |

Quality goals are detailed in [§10](10-quality-requirements.md).
