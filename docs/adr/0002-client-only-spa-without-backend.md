# ADR-0002: Client-only single-page app without a backend

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no dated file in the repository shows it.

## Context

The README says the app has "no backend" and that "your resume data never leaves the browser". The repository has no server code, no API client, no database files and no Dockerfile. The deploy workflow publishes static files to GitHub Pages. Resume content is stored under one localStorage key. Only the Google Fonts request goes to a third party. No sign-up is needed.

## Decision

We build the app as a client-only single-page app. All data stays in the browser. The site is served as static files.

## Alternatives Considered

### Alternative 1: Node or Express API with a database
- **Pros**: Data can sync across devices. PDF could be rendered on the server.
- **Cons**: A server to run, secure and pay for. Holds personal data.
- **Why not**: The README makes "no backend" and privacy part of the product. (inferred)

### Alternative 2: Hosted service with user accounts
- **Pros**: Sync, backups and analytics in one place.
- **Cons**: Accounts, password handling and data protection duties.
- **Why not**: The README says "no account required". (inferred)

### Alternative 3: Server-rendered framework such as Next.js
- **Pros**: Server rendering and server-side PDF are possible.
- **Cons**: Needs a server runtime. The app is a single tool page.
- **Why not**: The repository has no server use case. (inferred)

## Consequences

### Positive
- Nothing to run, patch or secure on a server.
- Resume data stays on the user's device.
- Hosting is free and simple. See [ADR-0006](0006-static-hosting-on-github-pages.md).

### Negative
- No sync between devices. Data is lost if browser storage is cleared.
- Storage is limited by the browser quota. See [R-13](../architecture/11-risks-and-technical-debt.md).
- Exporting a PDF depends on the user's browser. See [ADR-0004](0004-two-pdf-export-pipelines.md).

### Risks
- A visitor's IP address reaches Google when fonts load. The README's privacy claim covers resume data only. See [R-09](../architecture/11-risks-and-technical-debt.md).
