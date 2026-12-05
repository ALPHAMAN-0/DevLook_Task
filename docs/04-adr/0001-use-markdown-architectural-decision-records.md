---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this project were not written down, so the reasons behind the current design are hard to recover. The repository has `ARCHITECTURE.md`, which lists the stack and the component graph, but it does not record why the main choices were made. The README describes an earlier approach that is no longer in the code, and nothing in the repository explains the change. How should decisions be recorded so they stay next to the code and are easy to review?

## Decision Drivers

* The reasons behind the design must be recoverable from the repository.
* Records must live next to the code and change in the same commit as the code.
* Superseded decisions must stay visible.

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, changes in the same commit (or pull request) as the code, and has a well-known structure that records options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

A change to the architecture comes with a new ADR in the same commit (or pull request) as the code change. The [ADR index](README.md) lists every record.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `ARCHITECTURE.md`, `README.md`, git history (commit `96aad0a`, 2026-12-05, which first added the records). The original reasoning was not recorded; points marked (inferred) are reconstructed.

This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`. The number and file name are kept.

Decisions made before this ADR were backfilled from the code and are listed in the [ADR index](README.md). MADR: https://adr.github.io/madr/
