---
status: accepted
date: 2026-04-21
decision-makers: project maintainers
---

# Client-only single-page app without a backend

## Context and Problem Statement

The app helps a job seeker build, score and export a resume. The README says the app has "no
backend" and that "your resume data never leaves the browser". The repository has no server
code, no API client, no database files and no Dockerfile. The deploy workflow publishes static
files to GitHub Pages. Resume content is stored under one localStorage key. No sign-up is needed.
Which architecture should the app use?

## Decision Drivers

* Resume data is personal and should stay on the user's device
* No account or sign-up for the user
* Simple hosting with no server to run

## Considered Options

* Client-only single-page app, no backend (chosen)
* Node or Express API with a database
* Hosted service with user accounts
* Server-rendered framework such as Next.js

## Decision Outcome

Chosen option: "Client-only single-page app, no backend", because the README makes "no backend"
and privacy part of the product, and the repository has no server use case.

### Consequences

* Good, because nothing has to be run, patched or secured on a server.
* Good, because resume data stays on the user's device.
* Good, because hosting is free and simple. See [ADR-0006](0006-static-hosting-on-github-pages.md).
* Bad, because there is no sync between devices, and data is lost if browser storage is cleared.
* Bad, because storage is limited by the browser quota. See [R-13](../02-arc42/11-risks-and-technical-debt.md).
* Bad, because PDF export depends on the user's browser. See [ADR-0004](0004-two-pdf-export-pipelines.md).

### Confirmation

`package.json` has no server framework and no database driver. `src/` has no `fetch`, XHR or
WebSocket call. The only external request in `index.html` is the Google Fonts stylesheet.

## Pros and Cons of the Options

### Node or Express API with a database

* Good, because data can sync across devices and PDF could be rendered on the server.
* Bad, because a server must be run, secured and paid for, and it would hold personal data.
* Bad, because it conflicts with the "no backend" claim in the README (inferred).

### Hosted service with user accounts

* Good, because sync, backups and analytics are in one place.
* Bad, because accounts, password handling and data protection duties are added.
* Bad, because the README says no account is required (inferred).

### Server-rendered framework such as Next.js

* Good, because server rendering and server-side PDF are possible.
* Bad, because it needs a server runtime, and the app is a single tool page (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`README.md`, `index.html`, `package.json`, `.github/workflows/deploy.yml`,
`src/store/useResumeStore.ts`. The earliest git evidence is the initial commit of 2026-04-21.
The original reasoning was not recorded; points marked (inferred) are reconstructed.
Privacy note: the visitor's IP address reaches Google when fonts load. See
[R-09](../02-arc42/11-risks-and-technical-debt.md).
