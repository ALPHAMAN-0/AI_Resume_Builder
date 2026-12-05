# 7. Deployment view

This section describes how the app is run locally and how it is deployed. The app is static: it has
no server code, no Dockerfile, no compose file and no `vercel.json`. The build output is a folder of
static files. The C4 deployment diagram is in [C4 Deployment](../03-c4-model/05-deployment.md).

## Local run

| Step | Command | Result |
|------|---------|--------|
| Install | `npm install` (CI uses `npm ci` with `package-lock.json`) | Dependencies installed |
| Develop | `npm run dev` | Vite dev server. The README gives localhost on port 5173. `.claude/launch.json` uses port 5173. |
| Build | `npm run build` | Runs `tsc` then `vite build`. Output goes to `dist`. |
| Preview the build | `npm run preview` | Serves `dist` locally |

There is no test command and no lint command (`package.json`).

## Production build and hosting

```mermaid
flowchart TD
  push["Push to main branch"]
  build["Job build on ubuntu-latest"]
  setup["Setup Node 20 with npm cache"]
  ci["npm ci"]
  compile["npm run build"]
  upload["Upload dist as Pages artifact"]
  deploy["Job deploy to github-pages environment"]
  site["Site at the GitHub Pages URL for the repository"]

  push --> build
  build --> setup
  setup --> ci
  ci --> compile
  compile --> upload
  upload --> deploy
  deploy --> site
```

Source: `.github/workflows/deploy.yml`. The workflow also runs on manual dispatch. Its concurrency
group is `pages`, and it cancels runs still in progress.

One-time setup, from the README: in repository Settings, choose Pages, set Source to GitHub Actions,
then push to `main`.

## Environments

| Environment | How it is reached |
|-------------|-------------------|
| Local development | `npm run dev`, then the browser at localhost port 5173 |
| Local preview of the build | `npm run preview` |
| Production | The GitHub Pages site for the repository, built from `main` |

There is no preview environment for branches.

## Configuration

| Environment variable | Purpose | Required |
|----------------------|---------|----------|
| None read by the source | The files read do not use `process.env` or `import.meta.env`. No variable is needed to build or run. | Not applicable |

- **Base path.** `vite.config.ts` sets `base` to `/AI_Resume_Builder/`. If the repository is renamed, this value must change.
- **Secrets.** The workflow declares no secrets. It asks GitHub for Pages and OIDC token permissions only.
- **Node version.** The README says Node 18 or newer. CI pins Node 20.

## Runtime environment

The browser runs the built JavaScript. Google Fonts serves the fonts. No other runtime service is used.

**Evidence:** `.github/workflows/deploy.yml`, `vite.config.ts`, `package.json`, `README.md`, `.claude/launch.json`, `index.html`
