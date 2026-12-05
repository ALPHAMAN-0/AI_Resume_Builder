# 7. Deployment view

The app is static. It has no server code, no Dockerfile, no compose file and no `vercel.json`. The
build output is a folder of static files.

## Local run

| Step | Command | Result |
|------|---------|--------|
| Install | `npm install` (CI uses `npm ci` with `package-lock.json`) | Dependencies installed |
| Develop | `npm run dev` | Vite dev server. The README gives localhost on port 5173. `.claude/launch.json` uses port 5173. |
| Build | `npm run build` | Runs `tsc` then `vite build`. Output goes to `dist`. |
| Preview the build | `npm run preview` | Serves `dist` locally |

There is no test command and no lint command. (`package.json`)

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

## Configuration

- **Base path.** `vite.config.ts` sets `base` to the repository sub-path. If the repository is renamed, this value must change.
- **Environment variables.** The source files read do not use `process.env` or `import.meta.env`. No variable names are required to build or run. (`src/vite-env.d.ts` was not read.)
- **Secrets.** The workflow declares no secrets. It asks GitHub for Pages and OIDC token permissions only.
- **Node version.** README says Node 18 or newer. CI pins Node 20.

## Runtime environment

The browser runs the built JavaScript. Google Fonts serves the fonts. No other runtime service is used.
