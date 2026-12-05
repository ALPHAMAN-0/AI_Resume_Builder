# 5. Building block view

## Level 1: the whole app

The repository holds one application. Its single container is the browser app. The
[context diagram](03-context-and-scope.md) shows what surrounds it.

## Level 2: blocks inside the app

```mermaid
flowchart TD
  entry["Entry: main.tsx and App.tsx"]
  shell["Layout: AppShell and TopBar"]
  form["Form wizard: six steps and field widgets"]
  preview["Preview: ResumePreview and five templates"]
  ats["ATS panel: ATSPanel and JDMatcher"]
  hooks["Hooks: useATSScore, useJDMatch, usePDFExport"]
  lib["Pure logic: scorer, matcher, PDF, JSON, images"]
  store["State: useResumeStore with persist"]
  data["Constants and types: word banks, templates, demo data, resume types"]

  entry --> shell
  shell --> form
  shell --> preview
  shell --> ats
  shell --> hooks
  form --> store
  preview --> store
  preview --> data
  ats --> hooks
  hooks --> store
  hooks --> lib
  ats --> lib
  lib --> data
  store --> data
```

## Building blocks

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Entry | Mounts the React root and renders the app shell | `src/main.tsx`, `src/App.tsx` |
| Layout | Three-column layout, dark-mode class, Ctrl or Cmd plus P shortcut, top bar with templates, import, export, reset. Accent picker for three templates. | `src/components/layout/AppShell.tsx`, `src/components/layout/TopBar.tsx`, `src/components/layout/AccentPicker.tsx` |
| Form wizard | Step tabs, previous and next buttons, six step components | `src/components/form/FormWizard.tsx` |
| Form steps | One component per section: PersonalInfoStep (photo, summary counter), ExperienceStep (drag reorder), ProjectsStep, SkillsStep (skill levels by category), EducationStep, CertificationsStep | `src/components/form/steps` |
| Form fields | RichTextArea (bullet editor with hints), TagInput (chip input), DateRangePicker (month inputs). ProjectsStep, EducationStep and CertificationsStep were not read in full. | `src/components/form/fields` |
| Preview | Zoomable preview of the active template. Also the hidden print root used for PDF capture. | `src/components/preview/ResumePreview.tsx` |
| Templates | Five render components: ModernTech, ClassicExecutive, TwoColumnCreative, ATSMinimal, ElegantCream. Only ATSMinimal and ModernTech were read in part. | `src/components/preview/templates` |
| ATS panel | Score ring, grade, top improvements, category bars (ATSPanel). Job-description textarea and missing keywords (JDMatcher). | `src/components/ats` |
| Shared UI | ErrorBoundary wraps the form panel. SectionHeader, AddItemButton and RemoveButton are small helpers (inferred from file names). | `src/components/shared` |
| State | One Zustand store with resume data, UI state, job description and theme. Persists four keys. | `src/store/useResumeStore.ts` |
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
