# C4 Level 3: Component, the parts inside the single-page app

This diagram zooms into the single-page app. The app is the only container with meaningful internal
structure, so this page has one section. It is for developers.

## Single-page app

```mermaid
flowchart TB
    subgraph spaBoundary ["Single-page app [Container: React, TypeScript]"]
        shell["<b>App Shell</b><br/>[Component: React]<br/>Three-column layout, top bar, dark mode, Ctrl or Cmd plus P"]
        errb["<b>Error Boundary</b><br/>[Component: React]<br/>Shows a reset screen when the form fails"]
        form["<b>Form Wizard</b><br/>[Component: React]<br/>Six steps for the resume fields"]
        preview["<b>Resume Preview</b><br/>[Component: React]<br/>Live preview of five templates and the hidden print root"]
        atsp["<b>ATS Panel</b><br/>[Component: React]<br/>Score ring, categories, job-description match"]
        hooks["<b>Hooks</b><br/>[Component: React hooks]<br/>useATSScore, useJDMatch, usePDFExport"]
        store["<b>Resume Store</b><br/>[Component: Zustand with persist]<br/>Resume data and UI state"]
        scorer["<b>ATS Scorer</b><br/>[Component: TypeScript]<br/>Six weighted categories and a grade"]
        matcher["<b>JD Matcher</b><br/>[Component: TypeScript]<br/>Match percent and ranked missing terms"]
        pdf["<b>PDF Export</b><br/>[Component: TypeScript, html2canvas, jsPDF]<br/>Image-based PDF for the visual templates"]
        atspdf["<b>ATS PDF Export</b><br/>[Component: TypeScript, jsPDF]<br/>Text-layer PDF for the ATS template"]
        json["<b>JSON Portability</b><br/>[Component: TypeScript]<br/>Exports, imports and sanitises resume JSON"]
        img["<b>Image Utils</b><br/>[Component: TypeScript, Canvas]<br/>Resizes the profile photo to a JPEG"]
        consts["<b>Constants and Types</b><br/>[Component: TypeScript]<br/>Word banks, templates, demo data and resume types"]
    end
    ls[("<b>Browser localStorage</b><br/>[Container: Web Storage]")]

    shell -->|"Renders the form panel inside<br/>[React]"| errb
    errb -->|"Renders the wizard inside<br/>[React]"| form
    shell -->|"Renders the preview"| preview
    shell -->|"Renders the ATS sidebar"| atsp
    shell -->|"Exports and imports JSON using"| json
    shell -->|"Starts PDF export through"| hooks
    form -->|"Writes resume edits using<br/>[Zustand actions]"| store
    form -->|"Resizes an uploaded photo with"| img
    preview -->|"Reads the resume and active template from"| store
    atsp -->|"Reads scores and matches through"| hooks
    hooks -->|"Reads resume and UI state from"| store
    hooks -->|"Calls the scoring function"| scorer
    hooks -->|"Calls the matching function"| matcher
    hooks -->|"Starts the export with"| pdf
    pdf -->|"Delegates the ATS template to"| atspdf
    errb -->|"Resets the resume using"| store
    store -->|"Uses resume types and EMPTY_RESUME from"| consts
    scorer -->|"Uses action verbs and keyword banks from"| consts
    store -->|"Saves four keys using<br/>[localStorage API]"| ls

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class ls c4container
    class shell,errb,form,preview,atsp,hooks,store,scorer,matcher,pdf,atspdf,json,img,consts c4component
    style spaBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| App Shell | Component | React | Lays out the three columns, applies the dark class, handles Ctrl or Cmd plus P, and holds the top bar with templates, import, export and reset | `src/components/layout/AppShell.tsx`, `src/components/layout/TopBar.tsx`, `src/components/layout/AccentPicker.tsx` |
| Error Boundary | Component | React | Catches render errors in the form panel and offers a reset | `src/components/shared/ErrorBoundary.tsx` |
| Form Wizard | Component | React | Six steps: personal info, experience, projects, skills, education and certifications | `src/components/form/FormWizard.tsx`, `src/components/form/steps`, `src/components/form/fields` |
| Resume Preview | Component | React | Zoomable preview of the active template and the hidden print root used for capture | `src/components/preview/ResumePreview.tsx`, `src/components/preview/templates` |
| ATS Panel | Component | React | Score ring, grade, top suggestions, category bars, job-description box and missing terms | `src/components/ats` |
| Hooks | Component | React hooks | Memoise the scorer and matcher, and start and track PDF export | `src/hooks/useATSScore.ts`, `src/hooks/useJDMatch.ts`, `src/hooks/usePDFExport.ts` |
| Resume Store | Component | Zustand, persist middleware | One store with resume data and UI state. Persists four keys | `src/store/useResumeStore.ts` |
| ATS Scorer | Component | TypeScript | Pure function that scores a resume in six categories | `src/lib/atsScorer.ts` |
| JD Matcher | Component | TypeScript | Pure function that compares a job description with the resume | `src/lib/jdMatcher.ts` |
| PDF Export | Component | html2canvas, jsPDF | Renders visual templates to JPEG slices on letter pages | `src/lib/pdfExport.ts` |
| ATS PDF Export | Component | jsPDF | Writes the ATS template as text lines in Times font | `src/lib/atsPdfExport.ts` |
| JSON Portability | Component | TypeScript | Exports the resume as JSON and imports it with type checks | `src/lib/jsonPortability.ts` |
| Image Utils | Component | Canvas API | Scales a photo to 400 px and saves it as JPEG at quality 0.85 | `src/lib/imageUtils.ts` |
| Constants and Types | Component | TypeScript | Action verbs, keyword banks, template metadata, demo data and all interfaces | `src/constants`, `src/types/resume.ts` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| App Shell | Error Boundary | Wraps the form panel | React |
| App Shell | Resume Preview | Renders the preview | React |
| App Shell | ATS Panel | Renders the ATS sidebar | React |
| App Shell | JSON Portability | Exports and imports JSON | Function calls |
| App Shell | Hooks | Starts PDF export on Ctrl or Cmd plus P and on the button | React hook |
| Error Boundary | Resume Store | Calls `resetResume` on reset | Zustand action |
| Form Wizard | Resume Store | Writes each field change | Zustand actions |
| Form Wizard | Image Utils | Resizes an uploaded photo | Function call |
| Resume Preview | Resume Store | Reads the resume and the active template | Zustand selector |
| ATS Panel | Hooks | Reads scores and matches | React hook |
| Hooks | Resume Store | Reads resume and UI state | Zustand selector |
| Hooks | ATS Scorer | Calls the scoring function in a memo | Function call |
| Hooks | JD Matcher | Calls the matching function in a memo | Function call |
| Hooks | PDF Export | Starts the export and sets the busy flag | Function call |
| PDF Export | ATS PDF Export | Sends the ATS template to the text path | Function call |
| Resume Store | Browser localStorage | Writes `resumeData`, `activeTemplate`, `theme` and `templateAccents` | localStorage API |

**Evidence:** `src/components/layout/AppShell.tsx`, `src/components/layout/TopBar.tsx`, `src/store/useResumeStore.ts`, `src/hooks/usePDFExport.ts`, `src/lib/pdfExport.ts`, `src/lib/atsScorer.ts`, `src/lib/jdMatcher.ts`
