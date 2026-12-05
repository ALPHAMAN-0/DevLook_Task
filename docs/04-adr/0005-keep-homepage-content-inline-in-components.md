---
status: accepted
date: 2026-05-08
decision-makers: project maintainers
---

# Keep homepage content inline in components

## Context and Problem Statement

The homepage shows text, links, client names, case studies, services and news items. None of it comes from an API. Where should this content live so that the page stays simple to build and to change?

## Decision Drivers

* The app should need no network call for its own content.
* Each section is small, so its content should sit next to its layout.
* The repository has no CMS and no server.

## Considered Options

* Constants inside each component file
* Content files loaded at build time
* A headless CMS fetched at runtime

## Decision Outcome

Chosen option: "Constants inside each component file", because the repository has no CMS client, no JSON or Markdown content files and no server, and each component file already declares its content as constant arrays or objects near the top, under `mobile version/src/components/`.

### Consequences

* Good, because the content for a section sits next to its layout. `ARCHITECTURE.md` describes adding a section as one new file plus one import in `mobile version/src/App.jsx`.
* Good, because the app needs no network call for its own content.
* Bad, because editing content means editing code and deploying.
* Bad, because the same image source appears in more than one file. For example, the Pooky image is used in `mobile version/src/components/FeaturedWork.jsx` and `mobile version/src/components/Services.jsx`.

### Confirmation

`mobile version/src/components/` holds no content file, and no component fetches its content. A content API or CMS client needs a new ADR.

## Pros and Cons of the Options

### Content files loaded at build time

* Good, because the text is separate from the layout code.
* Bad, because it adds one more file type and one more import path to keep in step.
* Neutral, because the repository does not say why this option was not chosen. Each section is small, so separate files add little (inferred).

### Headless CMS fetched at runtime

* Good, because editors can change content without a code change or a deploy.
* Bad, because it needs an account, network calls and error handling for each fetch.
* Neutral, because no CMS is referenced anywhere in the repository (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. The original decision date is unknown; the earliest evidence is the component files, first added on 2026-05-08 (commit `3ca00ee`). Evidence: `mobile version/src/components/`, `mobile version/src/App.jsx`, `ARCHITECTURE.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed.

The content is copied from the live site. Its accuracy and its use rights are not checked in the repository. See [risk R-09](../02-arc42/11-risks-and-technical-debt.md).
