# ADR-0006: Static hosting on GitHub Pages

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no dated file in the repository shows it.

## Context

The app is static files (see [ADR-0002](0002-client-only-spa-without-backend.md)). The README has a deploy section for GitHub Pages. The workflow `.github/workflows/deploy.yml` runs on each push to `main`. It builds with Node 20 and publishes the `dist` folder. `vite.config.ts` sets the base path to the repository sub-path.

## Decision

We deploy the built `dist` folder to GitHub Pages with GitHub Actions on each push to `main`.

## Alternatives Considered

### Alternative 1: Vercel or Netlify
- **Pros**: Preview deploys for branches. Custom response headers.
- **Cons**: A second hosting account to manage.
- **Why not**: (inferred) The repository kept everything on GitHub. The README gives GitHub Pages steps.

### Alternative 2: A gh-pages branch published by a script
- **Pros**: Simple. Does not need the Pages environment.
- **Cons**: Build output sits in a branch. Needs a separate tool.
- **Why not**: (inferred) The workflow uses the official Pages actions instead.

## Consequences

### Positive
- No server cost and no server to run.
- Deploys run from the same repository as the code.

### Negative
- The base path is tied to the repository name. A rename breaks the links until `vite.config.ts` changes.
- Only one environment: production from `main`. No preview deploys.
- No custom response headers.
- The workflow runs the build only. No test or lint step runs before deploy. See [QS-06](../architecture/10-quality-requirements.md).

### Risks
- A broken commit on `main` goes live after the build passes.
