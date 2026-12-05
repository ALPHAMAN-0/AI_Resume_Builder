# Architecture (arc42)

ResumeAI Pro is a client-only single-page app. It is written in React 18 and TypeScript and built
with Vite. All resume data lives in the browser: a Zustand store is persisted to localStorage. There
is no backend and no account. A user edits a resume in a six-step form. A live preview shows one of
five templates. A heuristic ATS score and a job-description keyword match update as the user types.
The user can export a PDF or a JSON backup. The app ships as static files to GitHub Pages.

## Sections

| # | Section | What it covers |
|---|---------|----------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | Purpose, features, quality goals, stakeholders |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Technical, organisational and convention constraints |
| 3 | [Context and scope](03-context-and-scope.md) | Business and technical context, context diagram |
| 4 | [Solution strategy](04-solution-strategy.md) | Main technology and structure choices, with ADR links |
| 5 | [Building block view](05-building-block-view.md) | Source layout and main building blocks |
| 6 | [Runtime view](06-runtime-view.md) | Key scenarios as sequence diagrams |
| 7 | [Deployment view](07-deployment-view.md) | Local run, build and GitHub Pages deployment |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Persistence, validation, errors, IDs, PDF, theming |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Table of all ADRs |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and quality scenarios |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Risks seen in the code, with mitigations |
| 12 | [Glossary](12-glossary.md) | Domain and technical terms |

Requirements and their status are in the [traceability matrix](../requirements/traceability-matrix.md).
Decision records are in the [ADR folder](../adr/README.md).
</content>
