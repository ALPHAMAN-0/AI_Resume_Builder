# ResumeAI Pro: documentation

ResumeAI Pro is a client-only React and TypeScript app, built with Vite, that builds, scores and
exports resumes in the browser. It has no backend and no account. Its users are job seekers.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context → containers → components → code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement → design → code → test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are… | Read |
|----------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

The docs in this folder are the only ones written by this docs set. The repository also has these
files outside `docs/`. This set does not change them.

- [README.md](../README.md): the project overview, features, tech stack, build and deploy steps.
- [ARCHITECTURE.md](../ARCHITECTURE.md): an older architecture note at the repository root. Its template count and stack list are out of date (see [R-08](02-arc42/11-risks-and-technical-debt.md)).
- [CLAUDE.md](../CLAUDE.md): short notes for AI coding agents: commands, rules and files to read first.
- Short module notes at the repository root: `AppShell.md`, `ATSPanel.md`, `Constants.md`, `FormWizard.md`, `PDFExport.md`, `ResumePreview.md`, `atsScorer.md`, `jdMatcher.md`, `jsonPortability.md` and `useResumeStore.md`.

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `362eabd` | whole repository: five pillars written from the code (Migrate from the 2026-12-05 layout) |
