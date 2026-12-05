# Requirements traceability matrix

## Where the requirements came from

- **README.md** lists the features, the tech stack, the known limitations and the contributing ideas. Requirements with source `README.md` come from there.
- **Inferred from code.** Some behaviour is clear in the code but not in the README. Those rows are marked `Inferred from code`.
- No issues, tickets or other requirement documents exist in the repository.

## Status legend

| Status | Meaning |
|--------|---------|
| Implemented | The code does what the requirement says, as far as static reading shows |
| Partial | The code does part of it, or differs from the source |
| Not implemented | The requirement is described, but the code does not have it |
| Unverified | Cannot be decided from static reading |

"Verification" lists automated test files. The repository has none, so every row shows `None (no automated test)`.

## Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Build a resume in a six-step form: personal info, experience, projects, skills, education, certifications | README.md | [§5](../architecture/05-building-block-view.md) | `src/components/form/FormWizard.tsx`, `src/components/form/steps/PersonalInfoStep.tsx`, `src/store/useResumeStore.ts` | None (no automated test) | Implemented |
| FR-02 | Choose a template and see the preview update at once. README lists four templates. The code has five. | README.md | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md) | `src/components/preview/ResumePreview.tsx`, `src/components/layout/TopBar.tsx`, `src/constants/templates.ts` | None (no automated test) | Implemented |
| FR-03 | Choose a custom accent colour for Modern Tech and Creative Pro. The code also allows it for Elegant Cream. | README.md | [§4](../architecture/04-solution-strategy.md) | `src/components/layout/AccentPicker.tsx`, `src/store/useResumeStore.ts` | None (no automated test) | Implemented |
| FR-04 | Switch the app between light and dark mode. The resume preview stays light. | README.md | [§8](../architecture/08-crosscutting-concepts.md) | `src/components/layout/AppShell.tsx`, `src/components/layout/TopBar.tsx` | None (no automated test) | Implemented |
| FR-05 | Show a 0 to 100 ATS score, a grade and six weighted categories, labelled as a heuristic | README.md | [§4](../architecture/04-solution-strategy.md), [ADR-0005](../adr/0005-heuristic-ats-scoring-and-keyword-matching.md) | `src/lib/atsScorer.ts`, `src/hooks/useATSScore.ts`, `src/components/ats/ATSPanel.tsx` | None (no automated test) | Implemented |
| FR-06 | Compare a pasted job description with the resume: match percent, matched terms and missing terms ranked by frequency | README.md | [§6](../architecture/06-runtime-view.md), [ADR-0005](../adr/0005-heuristic-ats-scoring-and-keyword-matching.md) | `src/lib/jdMatcher.ts`, `src/hooks/useJDMatch.ts`, `src/components/ats/JDMatcher.tsx` | None (no automated test) | Implemented |
| FR-07 | Export the ATS Optimized template as a PDF with a text layer | README.md | [§6](../architecture/06-runtime-view.md), [ADR-0004](../adr/0004-two-pdf-export-pipelines.md) | `src/lib/atsPdfExport.ts`, `src/lib/pdfExport.ts` | None (no automated test) | Implemented |
| FR-08 | Export the other templates as PDF by rendering them to images and placing them on pages with whitespace page breaks | README.md | [§6](../architecture/06-runtime-view.md), [ADR-0004](../adr/0004-two-pdf-export-pipelines.md) | `src/lib/pdfExport.ts`, `src/hooks/usePDFExport.ts` | None (no automated test) | Implemented |
| FR-09 | Name the PDF with the full name, then Resume, then the date (for example, the full name, underscore, Resume, underscore, date) | README.md | [R-07](../architecture/11-risks-and-technical-debt.md) | `src/lib/pdfExport.ts`, `src/lib/atsPdfExport.ts` | None (no automated test) | Partial. The ATS export uses an `_ATS_` suffix instead of `_Resume_`. |
| FR-10 | Save the resume to localStorage on every change and restore it on reload | README.md | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0003](../adr/0003-zustand-with-persist-for-state.md) | `src/store/useResumeStore.ts` | None (no automated test) | Implemented |
| FR-11 | Export the resume as JSON and import a JSON backup | README.md | [§5](../architecture/05-building-block-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `src/lib/jsonPortability.ts`, `src/components/layout/TopBar.tsx` | None (no automated test) | Implemented |
| FR-12 | Load a sample resume with one click | README.md | [§5](../architecture/05-building-block-view.md) | `src/constants/demoData.ts`, `src/components/layout/TopBar.tsx` | None (no automated test) | Implemented |
| FR-13 | Download the PDF with Cmd or Ctrl plus P | README.md | [§6](../architecture/06-runtime-view.md) | `src/components/layout/AppShell.tsx`, `src/hooks/usePDFExport.ts` | None (no automated test) | Implemented |
| FR-14 | Show inline hints for weak phrases, bullets without an action verb and bullets without a number | README.md | [§5](../architecture/05-building-block-view.md) | `src/components/form/fields/RichTextArea.tsx`, `src/constants/actionVerbs.ts` | None (no automated test) | Implemented |
| FR-15 | Show a character count for the professional summary with a 100 to 500 character guide | README.md | [§5](../architecture/05-building-block-view.md) | `src/components/form/steps/PersonalInfoStep.tsx` | None (no automated test) | Implemented |
| FR-16 | Reorder experience entries by drag and drop | README.md | [§5](../architecture/05-building-block-view.md) | `src/components/form/steps/ExperienceStep.tsx`, `src/store/useResumeStore.ts` | None (no automated test) | Implemented |
| FR-17 | Upload a profile photo for the Elegant Cream template | Inferred from code | [§5](../architecture/05-building-block-view.md) | `src/components/form/steps/PersonalInfoStep.tsx`, `src/lib/imageUtils.ts` | None (no automated test) | Implemented |
| FR-18 | Reset the resume after a confirmation prompt | Inferred from code | [§5](../architecture/05-building-block-view.md) | `src/components/layout/TopBar.tsx`, `src/components/shared/ErrorBoundary.tsx` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | Keep resume data in the browser. No backend. | README.md | [§3](../architecture/03-context-and-scope.md), [ADR-0002](../adr/0002-client-only-spa-without-backend.md) | `src/store/useResumeStore.ts`, `index.html` | None (no automated test) | Implemented |
| NFR-02 | Load the PDF libraries only when the user exports | Inferred from code | [§6](../architecture/06-runtime-view.md), [ADR-0004](../adr/0004-two-pdf-export-pipelines.md) | `src/lib/pdfExport.ts`, `src/lib/atsPdfExport.ts` | None (no automated test) | Implemented |
| NFR-03 | Wait for web fonts and render visual PDFs at 3 times scale | README.md | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0004](../adr/0004-two-pdf-export-pipelines.md) | `src/lib/pdfExport.ts` | None (no automated test) | Implemented |
| NFR-04 | Sanitise imported JSON: keep known fields, check types, drop malformed items | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `src/lib/jsonPortability.ts` | None (no automated test) | Implemented |
| NFR-05 | Limit the stored photo: 400 px longest side, JPEG, 10 MB input cap | Inferred from code | [§8](../architecture/08-crosscutting-concepts.md) | `src/lib/imageUtils.ts` | None (no automated test) | Implemented |
| NFR-06 | Automated tests for the ATS scorer and the job-description matcher | README.md ("No tests yet") | [§10](../architecture/10-quality-requirements.md), [ADR-0005](../adr/0005-heuristic-ats-scoring-and-keyword-matching.md) | None (described but missing in code) | None (no automated test) | Not implemented |
| NFR-07 | Build and deploy the site to GitHub Pages on each push to main | Inferred from code | [§7](../architecture/07-deployment-view.md), [ADR-0006](../adr/0006-static-hosting-on-github-pages.md) | `.github/workflows/deploy.yml`, `vite.config.ts` | None (CI runs the build only, no test) | Implemented |
| NFR-08 | Show a disclaimer that the ATS score is a heuristic and not a guarantee | README.md | [§10](../architecture/10-quality-requirements.md) | `src/components/ats/ATSPanel.tsx` | None (no automated test) | Implemented |

## Coverage summary

- Requirements: 26 in total. 18 functional (FR) and 8 non-functional (NFR).
- With automated tests: 0 of 26.
- Implemented: 24.
- Partial: 1 (FR-09).
- Not implemented: 1 (NFR-06).
- Unverified: 0.

Status values come from reading the code. Nothing was built, run or opened. For example, no exported PDF
was opened to confirm its text layer.

## Gaps

**Requirements without automated tests.** All 26 rows. The repository has no test files and no test script.

**Described but missing in code.**
- NFR-06: automated tests for the scorer and the matcher. The README says "No tests yet."

**Partial.**
- FR-09: the ATS template file name does not follow the README pattern.

**Documented features that differ from the code.**
- FR-02 and FR-03: the README lists four templates and accent colours for two. The code has five templates and accent colours for three.

**Documented limitations (not requirements).** The README says Publications, Open-Source and Patents sections are not supported yet. No code exists for them. They are not counted above.
