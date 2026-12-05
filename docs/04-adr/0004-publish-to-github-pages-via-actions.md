---
status: accepted
date: 2026-05-08
decision-makers: project maintainers
---

# Publish to GitHub Pages with GitHub Actions

## Context and Problem Statement

The app compiles to static files, so it needs a static host. The repository needs a way to publish each new version of the page. Where should the build run and where should the files be hosted?

## Decision Drivers

* The app is static and needs no server.
* A push to `main` should publish the new version with no manual step.
* The site path must match the repository name.

## Considered Options

* Build in GitHub Actions and publish to GitHub Pages
* Vercel or Netlify
* Commit the built files to a publish branch

## Decision Outcome

Chosen option: "Build in GitHub Actions and publish to GitHub Pages", because the repository already runs on GitHub, and this needs no second account or service. `.github/workflows/deploy.yml` builds the app on every push to `main` and on manual dispatch, uploads `mobile version/dist` as a Pages artifact, and deploys it. `mobile version/vite.config.js` sets the base path to `/DevLook_Task/`, which matches the repository name. The README asks the maintainer to set Pages to GitHub Actions in the repository settings. That setting is not in the repository.

### Consequences

* Good, because there is no separate server, and every push to `main` publishes the new build.
* Good, because the workflow uses a `pages` concurrency group, so deployments run one at a time.
* Bad, because renaming the repository breaks the asset paths until `base` in `mobile version/vite.config.js` changes too. The README warns about this.
* Bad, because the workflow builds with Node 20, but the README asks for Node 18 or later.
* Bad, because a push to `main` publishes immediately. The workflow has no test or review step.

### Confirmation

`.github/workflows/deploy.yml` contains the `deploy-pages` step and the `pages` concurrency group, and `mobile version/vite.config.js` sets `base: "/DevLook_Task/"`. Moving to another host needs a new ADR.

## Pros and Cons of the Options

### Vercel or Netlify

* Good, because they offer preview deployments for each change, and the site can sit at the root of a domain.
* Bad, because they need another account and another configuration file. The repository has no configuration for either service (inferred).

### Commit the built files to a publish branch

* Good, because the host needs no build step.
* Bad, because build output enters the git history, and repeated builds make the history larger (inferred).
* Neutral, because the committed `mobile version/dist` folder shows that build output is sometimes stored in git already.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. The original decision date is unknown; the earliest evidence is `.github/workflows/deploy.yml`, first added on 2026-05-08 (commit `3ca00ee`). Evidence: `.github/workflows/deploy.yml`, `mobile version/vite.config.js`, `README.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed.

Related: [ADR-0002](0002-use-react-with-vite-for-the-spa.md), [arc42 §7](../02-arc42/07-deployment-view.md), [risk R-14](../02-arc42/11-risks-and-technical-debt.md).
