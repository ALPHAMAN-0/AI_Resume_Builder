# Documentation index

ResumeAI Pro is a client-only React app that builds, scores and exports resumes in the browser.
These docs describe the code as it is on 2026-12-05. They were written from static reading of the
source. Nothing was built or run.

## What is here

| Folder or file | Holds |
|----------------|-------|
| [architecture/README.md](architecture/README.md) | Architecture documentation in arc42 form, 12 sections |
| [adr/README.md](adr/README.md) | Architecture decision records (ADRs) and the ADR template |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix (RTM): requirement, design, code, tests, status |

The project overview is in [README.md](../README.md). Two older notes sit at the repo root,
[ARCHITECTURE.md](../ARCHITECTURE.md) and [CLAUDE.md](../CLAUDE.md). This docs set does not change them.

## Docs as code

- Docs live in this repository, next to the code they describe.
- Docs are Markdown. Diagrams are Mermaid, so they render on GitHub.
- A change to behaviour, structure or a decision changes the docs in the same pull request as the code.
- A new architectural decision gets a new ADR. Never rewrite an accepted ADR. Write a new ADR that
  supersedes it, and change the old ADR's status to `superseded` with a link to the new one.
- Every new requirement gets a row in the traceability matrix.
- ADR numbers only go up. Copy [adr/template.md](adr/template.md) for each new ADR.
</content>
