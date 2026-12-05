# ADR-0004: Publish to GitHub Pages with GitHub Actions

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the earliest evidence is the committed `.github/workflows/deploy.yml`, whose date is not recorded in the repo.

## Context
The app compiles to static files, so it needs a static host. `.github/workflows/deploy.yml` builds the app on every push to `main` and on manual dispatch. It uploads `mobile version/dist` as a Pages artifact and deploys it. `mobile version/vite.config.js` sets the base path to /DevLook_Task/, which matches the repository name. The README asks the maintainer to set Pages to GitHub Actions in the repository settings.

## Decision
We build the app in GitHub Actions and publish `mobile version/dist` to GitHub Pages on every push to `main`. The Vite base path matches the repository name.

## Alternatives Considered
### Alternative 1: Vercel or Netlify
- **Pros**: Preview deployments for each pull request. No base path needed at the root domain.
- **Cons**: Another account and another configuration file.
- **Why not**: (inferred) The repo has no configuration for either service.

### Alternative 2: Commit built files to a publish branch
- **Pros**: The host needs no build step.
- **Cons**: Build output enters the git history. Repeated builds make the history larger.
- **Why not**: (inferred) The repo does not say. The committed `mobile version/dist` folder shows that build output is sometimes stored in git.

## Consequences
### Positive
- No separate server. Every push to `main` publishes the new build.
- The workflow uses a `pages` concurrency group, so deployments run one at a time.

### Negative
- Renaming the repository breaks the asset paths until `base` in `mobile version/vite.config.js` changes too. The README warns about this.
- The workflow builds with Node 20, but the README asks for Node 18 or later.

### Risks
- A push to `main` publishes immediately. There is no test or review step in the workflow.
