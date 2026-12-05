# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown. The date above is the date this record was written, which is the earliest evidence in the repository.

## Context

The architecture of this app was not written down as decisions before this docs set. Its reasons are spread across the README, the root `ARCHITECTURE.md` and the code. A new contributor cannot tell which choices were deliberate and which were accidents. The README makes strong claims, such as "No backend", and the reasons for them are not recorded.

## Decision

We record architecture decisions as numbered ADRs in `docs/adr`, using the format in [template.md](template.md).

## Alternatives Considered

### Alternative 1: Keep decisions in the README and root ARCHITECTURE.md
- **Pros**: No new folder. Readers already look there.
- **Cons**: The README is a feature list. Decisions are mixed with usage notes. Old choices are not marked as replaced.
- **Why not**: The README does not record alternatives, status or dates. (inferred)

### Alternative 2: Use the GitHub wiki or issues
- **Pros**: Easy to edit in the browser.
- **Cons**: Not reviewed in pull requests. Not versioned with the code.
- **Why not**: The docs-as-code rule for this repository requires decisions to change in the same pull request as the code. (inferred)

## Consequences

### Positive
- Each decision has a number, a status and a reason.
- Decisions can be superseded without rewriting history.

### Negative
- One more folder to keep up to date.
- Backfilled records lack the original context and dates.

### Risks
- The records go stale if contributors skip them. The docs index states the rule.
