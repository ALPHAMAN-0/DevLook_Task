# ADR-0005: Keep homepage content inline in components

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the earliest evidence is the committed component files, whose dates are not recorded in the repo.

## Context
The homepage shows text, links, client names, case studies, services and news items. None of it comes from an API. The repo has no CMS client, no JSON or Markdown content files and no server. Each component file declares its content as constant arrays or objects near the top. Image URLs point to a third-party image CDN.

## Decision
Homepage content lives in constant arrays and objects at the top of each component file under `mobile version/src/components/`.

## Alternatives Considered
### Alternative 1: Content files loaded at build time
- **Pros**: Text is separate from layout code.
- **Cons**: One more file type and one more import path to keep in step.
- **Why not**: (inferred) The repo does not say. Each section is small, so separate files add little.

### Alternative 2: Headless CMS fetched at runtime
- **Pros**: Editors can change content without a code change or a deploy.
- **Cons**: Needs an account, network calls and error handling for each fetch.
- **Why not**: (inferred) No CMS is referenced anywhere in the repo.

## Consequences
### Positive
- Content for a section sits next to its layout. `ARCHITECTURE.md` describes adding a section as one new file plus one import in `mobile version/src/App.jsx`.
- The app needs no network call for its own content.

### Negative
- Editing content means editing code and deploying.
- The same image source appears in more than one file. For example, the Pooky image is used in `mobile version/src/components/FeaturedWork.jsx` and `mobile version/src/components/Services.jsx`.

### Risks
- The content is copied from riseatseven.com. Its accuracy and its use rights are not checked in the repo. See [risks](../architecture/11-risks-and-technical-debt.md).
