# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; 2026-12-05 is the date this record was written.

## Context
The repository has an architecture note, `ARCHITECTURE.md`, that lists the stack, the directory map and the component graph. It does not record why the main choices were made. The README describes an earlier approach that is no longer in the code, and nothing in the repo explains the change. Future changes need a place to record their reasons.

## Decision
We record each significant architecture decision as a numbered ADR in `docs/adr/`, using the Nygard format in [template.md](template.md).

## Alternatives Considered
### Alternative 1: Keep decisions only in ARCHITECTURE.md
- **Pros**: One file to read. It already exists.
- **Cons**: It describes structure, not reasons. Decisions and their history get mixed into a changing note.
- **Why not**: The note has no place for alternatives or for superseded choices.

### Alternative 2: Keep decisions in a wiki or issue tracker
- **Pros**: Easy to comment on.
- **Cons**: Lives outside the repo, so it does not change in the same pull request as the code. Not visible in a clone.
- **Why not**: (inferred) The repo's docs-as-code approach keeps docs next to the code.

## Consequences
### Positive
- Each decision has a number, a status and a reason that reviewers can find in the repo.
- Superseded decisions stay visible.

### Negative
- Each significant change needs a short extra document.

### Risks
- Records can go stale if authors skip them. The rules in [docs/README.md](../README.md) require an ADR for each new decision.
