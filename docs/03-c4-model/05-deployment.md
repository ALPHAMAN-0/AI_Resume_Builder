# C4 Deployment: where the parts run

This supplementary diagram shows where the app is built, hosted and run. It is based on
`.github/workflows/deploy.yml`, the README and `package.json`. It is for developers and operators.

```mermaid
flowchart TB
    maint(["<b>Maintainer</b><br/>[Person]<br/>Pushes to main"])
    subgraph gha ["GitHub Actions runner [Deployment node: ubuntu-latest]"]
        build["<b>Build job</b><br/>[Container: Node 20, npm ci and npm run build]<br/>Type-checks and bundles the app"]
        dist["Static build output<br/>[Artifact: dist folder]"]
    end
    subgraph pagesNode ["GitHub Pages [Deployment node: static hosting]"]
        site["<b>Static site</b><br/>[Container: static files]<br/>Serves the bundle at the repository sub-path"]
    end
    subgraph browserNode ["Job seeker device [Deployment node: web browser]"]
        spa["<b>Single-page app</b><br/>[Container: JavaScript bundle]<br/>Runs the app and stores data in localStorage"]
    end
    subgraph devNode ["Developer machine [Deployment node: local, optional]"]
        dev["<b>Vite dev server</b><br/>[Container: Vite]<br/>Serves the app on port 5173 with npm run dev"]
    end

    maint -->|"Pushes to main, which starts the workflow using<br/>[Git push]"| build
    build -->|"Produces<br/>[npm run build]"| dist
    dist -->|"Uploaded and deployed as the Pages artifact using<br/>[HTTPS]"| site
    site -->|"Serves the bundle to<br/>[HTTPS]"| spa

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4artifact fill:#ffffff,stroke:#438dd5,color:#000000,stroke-dasharray:3 3
    class maint c4person
    class build,site,spa,dev c4container
    class dist c4artifact
    style gha fill:none,stroke:#444444
    style pagesNode fill:none,stroke:#444444
    style browserNode fill:none,stroke:#444444
    style devNode fill:none,stroke:#444444,stroke-dasharray:5 5
```

The artifact is the `dist` folder. Its class is `c4artifact`, shown in the legend below.

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Build job | Container | GitHub Actions, Node 20, npm | Installs with `npm ci`, runs `npm run build` (`tsc` then `vite build`), uploads `dist` |
| Static site | Container | GitHub Pages | Serves the built files under `/AI_Resume_Builder/` |
| Single-page app | Container | Browser JavaScript | The running app on the job seeker's device |
| Vite dev server | Container | Vite 5 | Local development only, started by `npm run dev` |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Maintainer | Build job | Pushes to `main` | Git push |
| Build job | Static build output | Produces `dist` | `npm run build` |
| Static build output | Static site | Uploaded and deployed as the Pages artifact | HTTPS |
| Static site | Single-page app | Serves the bundle to the browser | HTTPS |

The workflow runs on each push to `main` and on manual dispatch. Its concurrency group is `pages`,
and it cancels a run that is still in progress. The workflow declares no secrets. Production hosting
is the GitHub Pages site for the repository. The `base` path is set in `vite.config.ts`.

**Evidence:** `.github/workflows/deploy.yml`, `vite.config.ts`, `package.json`, `README.md`, `.claude/launch.json`
