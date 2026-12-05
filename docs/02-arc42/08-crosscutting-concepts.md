# 8. Crosscutting concepts

This section describes the concepts that apply across the app: persistence, data, validation, errors,
PDF, theming and security. Each concept lists its source files.

## Persistence

- One localStorage key: `ai-resume-builder-v1`. Set in `src/store/useResumeStore.ts`.
- Saved fields: `resumeData`, `activeTemplate`, `theme`, `templateAccents`.
- Not saved: current step, zoom, export busy flag, ATS panel open state, and the job description.
- Saving runs on every state change. There is no debounce.
- The persist config has no `version` and no `migrate` function. A change to the resume shape needs a migration plan (see [R-03](11-risks-and-technical-debt.md)).
- Images are stored inside the resume as JPEG data URLs (see the photo rule below).

## Data model

- Types in `src/types/resume.ts`. `ResumeData` holds personal info, experience, projects, skills, education and certifications. The [C4 Level 4 page](../03-c4-model/04-code.md) shows the model.
- IDs are short random strings from `Math.random` (`src/lib/utils.ts`). Import repairs duplicate IDs (`src/lib/jsonPortability.ts`).
- `EMPTY_RESUME` in `src/types/resume.ts` is the initial state.

## Validation and input handling

- Form inputs use HTML types where useful: `email`, `tel`, `month`, `color` (for example `src/components/form/steps/PersonalInfoStep.tsx`, `src/components/form/fields/DateRangePicker.tsx`).
- The accent text box accepts only `#` followed by up to six hex digits (`src/components/layout/AccentPicker.tsx`).
- JSON import checks every field's type. It keeps known keys, replaces bad values with empty defaults, and drops array items that are not objects (`src/lib/jsonPortability.ts`).
- Photo upload rejects non-image files and files over 10 MB. The image is scaled to 400 px on its longest side and saved as JPEG at quality 0.85 (`src/lib/imageUtils.ts`).
- The scorer treats an email as valid if it contains `@`. It does not check a full address format (`src/lib/atsScorer.ts`).

## Error handling

- `ErrorBoundary` wraps only the form panel (`src/components/layout/AppShell.tsx`). Its reset button calls `resetResume`, which clears the resume without a prompt.
- PDF export catches errors, logs them with `console.error`, and resets the busy flag (`src/hooks/usePDFExport.ts`).
- JSON import errors show in a browser `alert` (`src/components/layout/TopBar.tsx`).
- Reset in the top bar asks for confirmation with the browser `confirm` dialog. Load Demo replaces the resume without asking.

## Logging and monitoring

- Only `console.error` is used. The files read have no analytics, telemetry or error reporting service.

## Security and privacy

- No authentication. No accounts. No stored credentials.
- The app sends no resume data over the network. Only Google Fonts is requested (see [03-context-and-scope.md](03-context-and-scope.md)).
- React escapes text by default. No `dangerouslySetInnerHTML` was found in `src`.
- Uploaded files are read in the browser. They are not uploaded anywhere.
- The git history contains code that was injected into an earlier state of the repository. The removal commits are described in [R-18](11-risks-and-technical-debt.md). The current files do not contain it.

## Theming and styling

- Dark mode toggles a `dark` class on the html element (`src/components/layout/AppShell.tsx`). Tailwind uses it through `darkMode: 'class'`.
- The resume preview stays light on purpose. Templates use fixed colours. The accent colour is per template and kept per template.
- Brand colours are defined in `tailwind.config.ts`.

## PDF rendering

- ATS Optimized template: jsPDF text, Times font, letter size, 54 pt margins (`src/lib/atsPdfExport.ts`). See [ADR-0004](../04-adr/0004-two-pdf-export-pipelines.md).
- Visual templates: html2canvas at scale 3, then JPEG slices placed on letter pages. Page breaks prefer blank rows within 15% of a page above the target (`src/lib/pdfExport.ts`).

## Internationalisation

- English UI text only. The HTML language is `en`.
- Dates use `en-US` formatting for display (`src/lib/utils.ts`). Date input uses the browser month picker.
- Export file names use the full name and the date, with spaces replaced by underscores.

## Accessibility

- Some controls have labels. Others rely on placeholders or icons only, for example the icon buttons in `src/components/layout/TopBar.tsx` (inferred from reading; not audited).
- The README lists accessibility work (ARIA and keyboard navigation) as a welcome contribution.

## Performance

- html2canvas and jsPDF are loaded with dynamic import when an export starts (`src/lib/pdfExport.ts`, `src/lib/atsPdfExport.ts`).
- Score and match results are memoised per data change (`src/hooks/useATSScore.ts`, `src/hooks/useJDMatch.ts`).
- Photos are resized before saving to keep localStorage small.

**Evidence:** `src/store/useResumeStore.ts`, `src/lib/jsonPortability.ts`, `src/lib/imageUtils.ts`, `src/lib/pdfExport.ts`, `src/lib/atsPdfExport.ts`, `src/components/shared/ErrorBoundary.tsx`, `src/components/layout/AppShell.tsx`, `src/components/layout/TopBar.tsx`
