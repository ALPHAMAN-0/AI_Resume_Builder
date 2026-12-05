# C4 Level 1: System Context, ResumeAI Pro and its users

This diagram shows the app as one box, the people who use it and the external services around it.
It is for everyone.

```mermaid
flowchart TB
    job(["<b>Job seeker</b><br/>[Person]<br/>Builds, checks and exports a resume"])
    maint(["<b>Maintainer</b><br/>[Person]<br/>Changes the code and pushes to main"])
    app["<b>ResumeAI Pro</b><br/>[Software System]<br/>Builds, scores and exports resumes in the browser"]
    actions["<b>GitHub Actions</b><br/>[External System]<br/>Builds and deploys the site on each push"]
    pages["<b>GitHub Pages</b><br/>[External System]<br/>Hosts the built static files"]
    fonts["<b>Google Fonts</b><br/>[External System]<br/>Serves the web fonts and stylesheet"]

    job -->|"Edits a resume, pastes a job description and exports files using<br/>[Browser]"| app
    maint -->|"Pushes to main, which starts the workflow using<br/>[Git push]"| actions
    actions -->|"Uploads the dist folder for deployment using<br/>[GitHub Pages artifact]"| pages
    pages -->|"Serves the static files to the browser using<br/>[HTTPS]"| job
    app -->|"Loads web fonts from using<br/>[HTTPS]"| fonts

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class job,maint c4person
    class app c4system
    class actions,pages,fonts c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Job seeker | Person | Browser | Builds a resume, checks it against the ATS-style score and a job description, and downloads a PDF or JSON file |
| Maintainer | Person | Git | Changes the code and documentation, and pushes them to `main` |
| ResumeAI Pro | Software system | React, Vite, TypeScript | The app. Holds all resume data in the browser. No backend |
| GitHub Actions | External system | GitHub workflow `deploy.yml` | Runs `npm ci` and `npm run build`, then uploads `dist` |
| GitHub Pages | External system | GitHub Pages | Serves the built files over HTTPS |
| Google Fonts | External system | Google Fonts CSS API | Serves the Inter, Playfair Display and JetBrains Mono fonts |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Job seeker | ResumeAI Pro | Edits a resume, pastes a job description, exports PDF or JSON | Browser |
| Maintainer | GitHub Actions | Pushes to `main`, which starts the deploy workflow | Git push |
| GitHub Actions | GitHub Pages | Uploads the `dist` folder as the Pages artifact | GitHub Pages artifact |
| GitHub Pages | Job seeker | Serves the static files that make up the app | HTTPS |
| ResumeAI Pro | Google Fonts | Loads web font CSS and font files. No resume data is sent. | HTTPS |

No resume content leaves the browser. The only network request the running app makes is the
Google Fonts request. That request sends the visitor's IP address to Google (see
[R-09](../02-arc42/11-risks-and-technical-debt.md)).

**Evidence:** `index.html`, `.github/workflows/deploy.yml`, `vite.config.ts`, `README.md`
