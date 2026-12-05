# C4 model: architecture diagrams

The C4 model shows a software architecture as maps at different zoom levels, from the whole system
down to its code. These pages hold the diagrams for ResumeAI Pro. arc42 links here instead of
copying them.

| Level | Diagram | Shows | Audience | Page |
|-------|---------|-------|----------|------|
| 1 | System Context | The system as one box, its users and the external systems it talks to | Everyone | [01-system-context.md](01-system-context.md) |
| 2 | Container | The runnable parts (the single-page app) and the data store, and how they talk | Technical people | [02-container.md](02-container.md) |
| 3 | Component | The main parts inside the single-page app | Developers | [03-component.md](03-component.md) |
| 4 | Code | The core resume data model | Developers | [04-code.md](04-code.md) |
| + | Deployment | Where the parts run: the build, GitHub Pages and the browser | Developers, operators | [05-deployment.md](05-deployment.md) |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and components) and a one-line responsibility.
2. Every arrow points one way and has a label: a verb phrase plus the protocol or technology.
3. Every diagram has a heading that names its level and scope.
4. A diagram holds about 15 to 20 elements at most. Split it by area if it is larger.
5. The same name is used in all levels, in arc42, in the ADRs and in the RTM.
6. Only what exists. Every element and arrow is backed by code or configuration. Platform behaviour that the code relies on is marked `(inferred)`.

## Names used on every page

| Name | Type | Meaning |
|------|------|---------|
| Job seeker | Person | The user who builds, checks and exports a resume |
| Maintainer | Person | The person who changes the code and pushes to `main` |
| ResumeAI Pro | Software system | The whole app |
| Single-page app | Container | The React app, built with Vite, that runs in the browser |
| Browser localStorage | Container (data store) | Web Storage under the key `ai-resume-builder-v1` |
| Google Fonts | External system | Serves the web fonts and their stylesheet |
| GitHub Pages | External system | Hosts the built static files |
| GitHub Actions | External system | Builds and deploys the site on each push to `main` |
| Form Wizard, Resume Preview, ATS Panel, App Shell, Error Boundary, Hooks, Resume Store, ATS Scorer, JD Matcher, PDF Export, ATS PDF Export, JSON Portability, Image Utils, Constants and Types | Components | Parts inside the single-page app (see Level 3) |

**Evidence:** `index.html`, `package.json`, `vite.config.ts`, `.github/workflows/deploy.yml`, `src/store/useResumeStore.ts`
