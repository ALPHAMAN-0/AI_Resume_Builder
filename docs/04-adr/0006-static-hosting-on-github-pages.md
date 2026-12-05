---
status: accepted
date: 2026-04-21
decision-makers: project maintainers
---

# Static hosting on GitHub Pages

## Context and Problem Statement

The app is static files (see [ADR-0002](0002-client-only-spa-without-backend.md)). It needs a
place to host the built site and a way to publish a new build. Where and how should the site be
hosted and deployed?

## Decision Drivers

* No server cost and no server to run
* Deploys from the same repository as the code
* Few moving parts

## Considered Options

* GitHub Pages, deployed by GitHub Actions (chosen)
* Vercel or Netlify
* A gh-pages branch published by a script

## Decision Outcome

Chosen option: "GitHub Pages, deployed by GitHub Actions", because the README gives GitHub Pages
steps, the deploy runs from the same repository, and the workflow uses the official Pages actions.
The workflow `.github/workflows/deploy.yml` runs on each push to `main`. It builds with Node 20
and publishes the `dist` folder. `vite.config.ts` sets the base path to the repository sub-path.

### Consequences

* Good, because there is no server cost and no server to run.
* Good, because deploys run from the same repository as the code.
* Bad, because the base path is tied to the repository name, so a rename breaks the links until `vite.config.ts` changes.
* Bad, because there is only one environment: production from `main`, with no preview deploys.
* Bad, because there are no custom response headers.
* Bad, because the workflow runs the build only. No test or lint step runs before deploy. See [QS-06](../02-arc42/10-quality-requirements.md).

### Confirmation

`.github/workflows/deploy.yml` contains the trigger on `main`, the `npm run build` step and the
Pages upload of `dist`. `vite.config.ts` sets `base: '/AI_Resume_Builder/'`.

## Pros and Cons of the Options

### Vercel or Netlify

* Good, because they offer preview deploys for branches and custom response headers.
* Bad, because a second hosting account must be managed (inferred).

### A gh-pages branch published by a script

* Good, because it is simple and does not need the Pages environment.
* Bad, because the build output sits in a branch and needs a separate tool (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`.github/workflows/deploy.yml`, `vite.config.ts`, `README.md`. The earliest git evidence is the
commit that added the workflow, 2026-04-21. The original reasoning was not recorded; points marked
(inferred) are reconstructed.

A broken commit on `main` goes live after the build passes. See [arc42 §7](../02-arc42/07-deployment-view.md).
