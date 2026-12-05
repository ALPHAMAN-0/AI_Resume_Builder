# Architecture Decision Records

This folder records the significant technical decisions of ResumeAI Pro in the
[MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-client-only-spa-without-backend.md) | Client-only single-page app without a backend | accepted | 2026-04-21 |
| [0003](0003-zustand-with-persist-for-state.md) | Zustand with persist middleware for state | accepted | 2026-04-21 |
| [0004](0004-two-pdf-export-pipelines.md) | Two PDF export pipelines | accepted | 2026-04-21 |
| [0005](0005-heuristic-ats-scoring-and-keyword-matching.md) | Rule-based heuristic ATS scoring and keyword matching | accepted | 2026-04-21 |
| [0006](0006-static-hosting-on-github-pages.md) | Static hosting on GitHub Pages | accepted | 2026-04-21 |

The dates of ADR-0002 to ADR-0006 are the earliest git evidence for each decision. The earlier
records gave them as unknown.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed` and add it to the same commit (or pull request) as the code change.
3. Set `status: accepted` when the commit is pushed to `main`, and add a row to this table and to
   [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to
   `superseded by ADR-NNNN`. Do not edit the old ADR's content.
