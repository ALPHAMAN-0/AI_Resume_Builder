---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this project were not written down, so the reasons behind the
current design are hard to recover. How should decisions be recorded so they stay next to the
code and are easy to review?

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the
repository, is reviewed together with the code in the same commit (or pull request), and has a
well-known structure that records options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

Changes that alter the architecture include a new ADR, and the [ADR index](README.md) lists
every record. The reviewer checks this against the diff.

## More Information

Decisions made before this ADR were backfilled from the code on 2026-12-05 and converted to MADR
on 2026-12-06. Evidence: the earlier Nygard-format records in `docs/adr/`, now at
`docs/04-adr/`, and the git history of the docs folder (commit `362eabd`, 2026-12-05). This record
replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`. See the
[ADR index](README.md). MADR: https://adr.github.io/madr/
