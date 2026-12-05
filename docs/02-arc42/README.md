# Architecture (arc42)

ResumeAI Pro is a client-only single-page app. It is written in React 18 and TypeScript and built
with Vite. All resume data lives in the browser: a Zustand store is persisted to localStorage. There
is no backend and no account. A user edits a resume in a six-step form. A live preview shows one of
five templates. A heuristic ATS score and a job-description keyword match update as the user types.
The user can export a PDF or a JSON backup. The app ships as static files to GitHub Pages.

## Sections

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | Purpose, key features, five quality goals and stakeholders |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Technical constraints from the manifests, no backend, deployment and code conventions |
| 3 | [Context and scope](03-context-and-scope.md) | The job seeker, Google Fonts and GitHub Pages as context. The browser file interfaces |
| 4 | [Solution strategy](04-solution-strategy.md) | Main choices: client-only app, Zustand, two PDF paths, rule-based scoring, GitHub Pages |
| 5 | [Building block view](05-building-block-view.md) | Source layout, the building blocks and the imports between them |
| 6 | [Runtime view](06-runtime-view.md) | Auto-save, job-description match and PDF export as sequence diagrams |
| 7 | [Deployment view](07-deployment-view.md) | Local run, the build and GitHub Pages workflow, configuration |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Persistence, validation, errors, privacy, PDF rendering and theming |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Table of all six ADRs |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and six quality scenarios |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Eighteen risks and debt items, from missing tests to injected code in the history |
| 12 | [Glossary](12-glossary.md) | Domain terms and acronyms |

The C4 diagrams are in the [C4 model](../03-c4-model/README.md). Requirements and their status are in
the [traceability matrix](../05-rtm/README.md). Decision records are in the
[ADR folder](../04-adr/README.md).

## Quick tour

For a ten-minute overview, read [§1](01-introduction-and-goals.md), [§3](03-context-and-scope.md),
[§4](04-solution-strategy.md) and [§5](05-building-block-view.md).
