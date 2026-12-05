# C4 Level 2: Container, the parts of ResumeAI Pro

This diagram zooms into the system box. It shows the runnable part (the single-page app) and the
data store in the browser, with the people and external systems around them. It is for technical
readers.

```mermaid
flowchart TB
    job(["<b>Job seeker</b><br/>[Person]"])
    subgraph boundary ["ResumeAI Pro [Software System]"]
        spa["<b>Single-page app</b><br/>[Container: React 18, TypeScript, Vite]<br/>Form, live preview, ATS scoring, JD matching and PDF or JSON export"]
        ls[("<b>Browser localStorage</b><br/>[Container: Web Storage]<br/>Resume data, theme and template accents under ai-resume-builder-v1")]
    end
    pages["<b>GitHub Pages</b><br/>[External System]<br/>Hosts the built static files"]
    fonts["<b>Google Fonts</b><br/>[External System]<br/>Serves web fonts"]

    job -->|"Uses the app in<br/>[HTTPS, browser]"| spa
    pages -->|"Serves the built files to<br/>[HTTPS]"| job
    spa -->|"Reads and writes resume data using<br/>[localStorage API, JSON]"| ls
    spa -->|"Loads fonts from<br/>[HTTPS CSS and font files]"| fonts

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class job c4person
    class spa,ls c4container
    class pages,fonts c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Single-page app | Container | React 18, TypeScript, Vite 5, Tailwind CSS v3 | Runs in the browser. Renders the form, the preview and the ATS panel. Creates PDF and JSON files |
| Browser localStorage | Container (data store) | Web Storage | Keeps the resume and the theme under one key, `ai-resume-builder-v1` |
| Job seeker | Person | Browser | Uses the app |
| GitHub Pages | External system | GitHub Pages | Serves the built files |
| Google Fonts | External system | Google Fonts CSS API | Serves web fonts |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Job seeker | Single-page app | Edits the resume, pastes a job description, downloads files | Browser |
| GitHub Pages | Job seeker | Serves the built app | HTTPS |
| Single-page app | Browser localStorage | Saves the resume, theme, template and accents on every change | localStorage API |
| Single-page app | Google Fonts | Requests the font stylesheet and font files at page load | HTTPS |

The app keeps no server-side state. The job description, the current step, the zoom and the export
busy flag are kept in memory only and are not written to localStorage.

**Evidence:** `src/store/useResumeStore.ts`, `index.html`, `src/components/layout/AppShell.tsx`, `src/lib/pdfExport.ts`
