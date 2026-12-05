# Requirements Traceability Matrix

The requirements below come from the README (feature list, known limitations and contributing
ideas) and from behaviour that the code clearly implements. Rows with source `Inferred from code`
have no written requirement behind them. They were traced against the repository at commit
`362eabd` on 2026-12-06, by reading the source. Nothing was built, run or tested.

**Status legend:** `Implemented` (code exists and does what the requirement says) ·
`Partial` (some of it exists) · `Not implemented` (stated but missing in code) ·
`Unverified` (code exists, but reading it cannot tell whether it works) · `Removed`
(dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Build a resume in a six-step form: personal info, experience, projects, skills, education, certifications | `README.md` | [arc42 §5](../02-arc42/05-building-block-view.md), [C4 L3](../03-c4-model/03-component.md) | `src/components/form/FormWizard.tsx`, `src/components/form/steps/PersonalInfoStep.tsx`, `src/store/useResumeStore.ts` | None (no automated test) | Implemented |
| FR-02 | Choose one of five templates and see the preview update at once. The README lists four templates; the code has five, including Elegant Cream. | `README.md` | [arc42 §5](../02-arc42/05-building-block-view.md), [arc42 §6](../02-arc42/06-runtime-view.md) | `src/components/preview/ResumePreview.tsx`, `src/components/layout/TopBar.tsx`, `src/constants/templates.ts` | None (no automated test) | Implemented |
| FR-03 | Choose a custom accent colour for Modern Tech, Creative Pro and Elegant Cream. Each template keeps its own colour. The README names two templates. | `README.md` | [arc42 §4](../02-arc42/04-solution-strategy.md), [arc42 §8](../02-arc42/08-crosscutting-concepts.md) | `src/components/layout/AccentPicker.tsx`, `src/store/useResumeStore.ts` | None (no automated test) | Implemented |
| FR-04 | Switch the app between light and dark mode. The resume preview stays light. | `README.md` | [arc42 §8](../02-arc42/08-crosscutting-concepts.md) | `src/components/layout/AppShell.tsx`, `src/components/layout/TopBar.tsx` | None (no automated test) | Implemented |
| FR-05 | Show a 0 to 100 ATS score, a grade from A to F and six weighted categories, labelled as a heuristic | `README.md` | [arc42 §4](../02-arc42/04-solution-strategy.md), [ADR-0005](../04-adr/0005-heuristic-ats-scoring-and-keyword-matching.md) | `src/lib/atsScorer.ts`, `src/hooks/useATSScore.ts`, `src/components/ats/ATSPanel.tsx` | None (no automated test) | Implemented |
| FR-06 | Compare a pasted job description with the resume: match percent, matched terms and missing terms ranked by frequency | `README.md` | [arc42 §6](../02-arc42/06-runtime-view.md), [ADR-0005](../04-adr/0005-heuristic-ats-scoring-and-keyword-matching.md) | `src/lib/jdMatcher.ts`, `src/hooks/useJDMatch.ts`, `src/components/ats/JDMatcher.tsx` | None (no automated test) | Implemented |
| FR-07 | Export the ATS Optimized template as a PDF with a text layer | `README.md` | [arc42 §6](../02-arc42/06-runtime-view.md), [ADR-0004](../04-adr/0004-two-pdf-export-pipelines.md) | `src/lib/atsPdfExport.ts`, `src/lib/pdfExport.ts` | None (no automated test) | Implemented |
| FR-08 | Export the other templates as PDF by rendering them to images and placing them on pages with whitespace page breaks | `README.md` | [arc42 §6](../02-arc42/06-runtime-view.md), [ADR-0004](../04-adr/0004-two-pdf-export-pipelines.md) | `src/lib/pdfExport.ts`, `src/hooks/usePDFExport.ts` | None (no automated test) | Implemented |
| FR-09 | Name the PDF with the full name, then Resume, then the date (for example, the full name, underscore, Resume, underscore, date). The ATS export uses an `_ATS_` suffix instead. | `README.md` | [arc42 §11](../02-arc42/11-risks-and-technical-debt.md) (R-07) | `src/lib/pdfExport.ts`, `src/lib/atsPdfExport.ts` | None (no automated test) | Partial |
| FR-10 | Save the resume to localStorage on every change and restore it on reload | `README.md` | [arc42 §8](../02-arc42/08-crosscutting-concepts.md), [ADR-0003](../04-adr/0003-zustand-with-persist-for-state.md) | `src/store/useResumeStore.ts` | None (no automated test) | Implemented |
| FR-11 | Export the resume as JSON and import a JSON backup | `README.md` | [arc42 §5](../02-arc42/05-building-block-view.md), [arc42 §8](../02-arc42/08-crosscutting-concepts.md) | `src/lib/jsonPortability.ts`, `src/components/layout/TopBar.tsx` | None (no automated test) | Implemented |
| FR-12 | Load a sample resume with one click | `README.md` | [arc42 §5](../02-arc42/05-building-block-view.md) | `src/constants/demoData.ts`, `src/components/layout/TopBar.tsx` | None (no automated test) | Implemented |
| FR-13 | Download the PDF with Cmd or Ctrl plus P | `README.md` | [arc42 §6](../02-arc42/06-runtime-view.md) | `src/components/layout/AppShell.tsx`, `src/hooks/usePDFExport.ts` | None (no automated test) | Implemented |
| FR-14 | Show inline hints for weak phrases, bullets without an action verb and bullets without a number | `README.md` | [arc42 §5](../02-arc42/05-building-block-view.md) | `src/components/form/fields/RichTextArea.tsx`, `src/constants/actionVerbs.ts` | None (no automated test) | Implemented |
| FR-15 | Show a character count for the professional summary, with a 100 to 500 character guide | `README.md` | [arc42 §5](../02-arc42/05-building-block-view.md) | `src/components/form/steps/PersonalInfoStep.tsx` | None (no automated test) | Implemented |
| FR-16 | Reorder experience entries by drag and drop | `README.md` | [arc42 §5](../02-arc42/05-building-block-view.md) | `src/components/form/steps/ExperienceStep.tsx`, `src/store/useResumeStore.ts` | None (no automated test) | Implemented |
| FR-17 | Upload a profile photo for the Elegant Cream template | Inferred from code | [arc42 §5](../02-arc42/05-building-block-view.md) | `src/components/form/steps/PersonalInfoStep.tsx`, `src/lib/imageUtils.ts` | None (no automated test) | Implemented |
| FR-18 | Reset the resume. The top-bar reset asks for confirmation first. The reset on the error screen does not ask. | Inferred from code | [arc42 §5](../02-arc42/05-building-block-view.md), [arc42 §8](../02-arc42/08-crosscutting-concepts.md) | `src/components/layout/TopBar.tsx`, `src/components/shared/ErrorBoundary.tsx` | None (no automated test) | Implemented |
| FR-19 | Give each skill a level (beginner, intermediate, advanced or expert) and a category | `README.md` (data model) | [arc42 §8](../02-arc42/08-crosscutting-concepts.md), [C4 L4](../03-c4-model/04-code.md) | `src/components/form/steps/SkillsStep.tsx`, `src/types/resume.ts` | None (no automated test) | Implemented |
| FR-20 | Show up to three top improvement suggestions, taken from the weakest categories first | Inferred from code | [arc42 §6](../02-arc42/06-runtime-view.md) | `src/lib/atsScorer.ts`, `src/components/ats/ATSPanel.tsx` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Keep resume data in the browser. No backend. The only network request is the Google Fonts request. | `README.md` | [arc42 §3](../02-arc42/03-context-and-scope.md), [ADR-0002](../04-adr/0002-client-only-spa-without-backend.md) | `src/store/useResumeStore.ts`, `index.html` | None (no automated test) | Implemented |
| NFR-02 | Load the PDF libraries only when the user exports | Inferred from code | [arc42 §6](../02-arc42/06-runtime-view.md), [ADR-0004](../04-adr/0004-two-pdf-export-pipelines.md) | `src/lib/pdfExport.ts`, `src/lib/atsPdfExport.ts` | None (no automated test) | Implemented |
| NFR-03 | Wait for web fonts and render visual PDFs at 3 times scale | `README.md` | [arc42 §8](../02-arc42/08-crosscutting-concepts.md), [ADR-0004](../04-adr/0004-two-pdf-export-pipelines.md) | `src/lib/pdfExport.ts` | None (no automated test) | Implemented |
| NFR-04 | Sanitise imported JSON: keep known fields, check types, drop malformed items | Inferred from code | [arc42 §8](../02-arc42/08-crosscutting-concepts.md) | `src/lib/jsonPortability.ts` | None (no automated test) | Implemented |
| NFR-05 | Limit the stored photo: 400 px longest side, JPEG, 10 MB input cap | Inferred from code | [arc42 §8](../02-arc42/08-crosscutting-concepts.md) | `src/lib/imageUtils.ts` | None (no automated test) | Implemented |
| NFR-06 | Automated tests for the ATS scorer and the job-description matcher | `README.md` ("No tests yet") | [arc42 §10](../02-arc42/10-quality-requirements.md), [ADR-0005](../04-adr/0005-heuristic-ats-scoring-and-keyword-matching.md) | None (described but missing in code) | None (no automated test) | Not implemented |
| NFR-07 | Build and deploy the site to GitHub Pages on each push to main | Inferred from code | [arc42 §7](../02-arc42/07-deployment-view.md), [ADR-0006](../04-adr/0006-static-hosting-on-github-pages.md) | `.github/workflows/deploy.yml`, `vite.config.ts` | None (CI runs the build only, no test) | Implemented |
| NFR-08 | Show a disclaimer that the ATS score is a heuristic and not a guarantee | `README.md` | [arc42 §10](../02-arc42/10-quality-requirements.md) | `src/components/ats/ATSPanel.tsx` | None (no automated test) | Implemented |
| NFR-09 | Keep the pasted job description in memory only. It is not written to localStorage. | Inferred from code | [arc42 §8](../02-arc42/08-crosscutting-concepts.md), [C4 L2](../03-c4-model/02-container.md) | `src/store/useResumeStore.ts` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 29 (20 FR, 9 NFR) |
| With an automated test | 0 |
| Implemented / Partial / Not implemented / Unverified / Removed | 27 / 1 / 1 / 0 / 0 |

New IDs added in this update: FR-19, FR-20 and NFR-09. No ID was renumbered or reused.

## Gaps

- **No automated test:** all 29 rows. The repository has no test files and no test script (`package.json`).
- **Stated but not implemented:** NFR-06, automated tests for the scorer and the matcher. The README says "No tests yet."
- **Partial:** FR-09, the ATS template file name does not follow the README pattern.
- **Documented features that differ from the code:** FR-02 and FR-03. The README lists four templates and accent colours for two templates. The code has five templates and accent colours for three. The README also describes the summary guide as 100 to 500 characters, while the ATS score accepts 100 to 600 (`src/lib/atsScorer.ts`).
- **Privacy exception:** NFR-01 holds for resume data. The Google Fonts request still sends the visitor's IP address to Google.
- **Error-screen reset:** FR-18. The reset on the error screen clears the resume without a prompt (see [R-05](../02-arc42/11-risks-and-technical-debt.md)).
- **Documented limitations (not requirements):** the README says Publications, Open-Source and Patents sections are not supported yet. No code exists for them, so they are not counted above.
