# 5. Building block view

This section shows the source layout and the main building blocks, from the whole app down to its
parts. The diagrams are in [C4 Level 2](../03-c4-model/02-container.md) and
[C4 Level 3](../03-c4-model/03-component.md).

## Level 1: the whole app

The repository holds one application. Its single runnable container is the browser app
(see [C4 Level 2](../03-c4-model/02-container.md)). The [context diagram](../03-c4-model/01-system-context.md)
shows what surrounds it.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Single-page app | Everything the user sees and does, in the browser | `src` |
| Browser localStorage | Stores the resume and the theme under one key | (browser storage, not a file) |
| Build and deploy | Builds `dist` and publishes it to GitHub Pages | `.github/workflows/deploy.yml`, `vite.config.ts` |

## Level 2: blocks inside the app

The inside of the app is shown in [C4 Level 3](../03-c4-model/03-component.md). The table below lists
the same blocks with their source paths.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Entry | Mounts the React root and renders the app shell | `src/main.tsx`, `src/App.tsx` |
| App Shell | Three-column layout, dark-mode class, Ctrl or Cmd plus P shortcut, top bar with templates, import, export, reset. Accent picker for three templates. | `src/components/layout/AppShell.tsx`, `src/components/layout/TopBar.tsx`, `src/components/layout/AccentPicker.tsx` |
| Form Wizard | Step tabs, previous and next buttons, six step components | `src/components/form/FormWizard.tsx` |
| Form steps | One component per section: PersonalInfoStep (photo, summary counter), ExperienceStep (drag reorder), ProjectsStep, SkillsStep (skill levels by category), EducationStep, CertificationsStep | `src/components/form/steps` |
| Form fields | RichTextArea (bullet editor with hints), TagInput (chip input), DateRangePicker (month inputs) | `src/components/form/fields` |
| Resume Preview | Zoomable preview of the active template. Also the hidden print root used for PDF capture (`resume-print-root`). | `src/components/preview/ResumePreview.tsx` |
| Templates | Five render components: ModernTech, ClassicExecutive, TwoColumnCreative, ATSMinimal, ElegantCream | `src/components/preview/templates` |
| ATS Panel | Score ring, grade, top improvements, category bars (ATSPanel). Job-description textarea and missing keywords (JDMatcher). | `src/components/ats` |
| Error Boundary | Wraps the form panel. Shows a reset screen after a render error. | `src/components/shared/ErrorBoundary.tsx` |
| Shared UI | SectionHeader, AddItemButton and RemoveButton are small helpers | `src/components/shared` |
| Resume Store | One Zustand store with resume data, UI state, job description and theme. Persists four keys. | `src/store/useResumeStore.ts` |
| Hooks | useATSScore and useJDMatch memoise the pure functions. usePDFExport starts an export and tracks busy state. | `src/hooks` |
| Scoring and matching | atsScorer computes six categories and a grade. jdMatcher tokenises text and ranks missing terms. | `src/lib/atsScorer.ts`, `src/lib/jdMatcher.ts` |
| PDF export | pdfExport chooses the path and renders visual templates. atsPdfExport writes the text-layer PDF. | `src/lib/pdfExport.ts`, `src/lib/atsPdfExport.ts` |
| JSON and images | jsonPortability exports, imports and sanitises JSON. imageUtils resizes uploaded photos. utils holds ID, date and class helpers. | `src/lib/jsonPortability.ts`, `src/lib/imageUtils.ts`, `src/lib/utils.ts` |
| Constants | actionVerbs (verbs and weak phrases), atsKeywords (role keyword banks and role detection), templates (template metadata), demoData (sample resume) | `src/constants` |
| Types | All interfaces, the template and skill unions, and EMPTY_RESUME | `src/types/resume.ts` |

## Dependencies between blocks (observed from imports)

- Components import the store, the hooks and the constants. Two components import lib files directly: TopBar imports `src/lib/jsonPortability.ts`, and PersonalInfoStep imports `src/lib/imageUtils.ts`.
- `src/lib` does not import React. The scorer and the matcher are pure functions.
- `src/store/useResumeStore.ts` imports `src/types/resume.ts` and `src/lib/utils.ts`.
- The ErrorBoundary calls the store's `resetResume` action.

## Important interfaces

- Store actions: the form and the preview call them with the resume ids (for example `updateExperience(id, data)`).
- Pure functions: `scoreResume(data)` returns an `ATSResult`. `matchJobDescription(jd, data)` returns a `JDMatchResult`. Both are defined in `src/lib`.
- `exportToPDF(name, template, data)` in `src/lib/pdfExport.ts` is the single export entry point.

**Evidence:** `src/components/layout/AppShell.tsx`, `src/components/layout/TopBar.tsx`, `src/components/form/FormWizard.tsx`, `src/components/preview/ResumePreview.tsx`, `src/store/useResumeStore.ts`, `src/lib/pdfExport.ts`, `src/lib/atsScorer.ts`, `src/lib/jdMatcher.ts`, `src/types/resume.ts`
