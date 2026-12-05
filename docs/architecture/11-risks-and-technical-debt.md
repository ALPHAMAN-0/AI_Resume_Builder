# 11. Risks and technical debt

Each item was seen in the code or the docs. The list is not exhaustive. Priority is a judgement (inferred).

| ID | Risk or debt | Evidence | Impact | Suggested mitigation | Priority |
|----|--------------|----------|--------|----------------------|----------|
| R-01 | No automated tests | No test files. No test script. README "No tests yet" (`README.md`). | Changes to scoring and matching can break silently. | Add Vitest. Start with unit tests for `src/lib/atsScorer.ts` and `src/lib/jdMatcher.ts`. Add a test script and run it in CI. | High |
| R-02 | No lint script | `package.json` has only dev, build and preview | Style and bug classes are not checked | Add ESLint with a `lint` script and run it in CI | Medium |
| R-03 | Persisted state has no version or migration | `src/store/useResumeStore.ts` persist options: name and partialize only | A future change to `ResumeData` can break saved data or reset it | Set `version` and a `migrate` function before changing the shape | High |
| R-04 | Error boundary covers only the form | `src/components/layout/AppShell.tsx` wraps only FormWizard | A render error in the preview or the ATS panel can blank the page | Wrap the preview and the ATS panel in their own boundaries | Medium |
| R-05 | Reset in the error boundary deletes all data | `src/components/shared/ErrorBoundary.tsx` calls `resetResume` | One click after an error loses the saved resume | Offer a JSON export before the reset, or keep a backup key | Medium |
| R-06 | Visual PDFs are images | README "Known limitations". `src/lib/pdfExport.ts` | Visual templates are not parsed by ATS software | Keep the README warning. Steer users to the ATS template. | Medium |
| R-07 | PDF file name differs from the README | README says the name ends with the date. The ATS path adds an `_ATS_` suffix in `src/lib/atsPdfExport.ts`. | Small inconsistency. Users may be surprised. | Align the README or the code | Low |
| R-08 | Docs out of step with code | README says four templates. `src/constants/templates.ts` lists five, including Elegant Cream. Root `ARCHITECTURE.md` lists four template components and a PDFExport node. | New readers are misled | Update README and `ARCHITECTURE.md` | Medium |
| R-09 | Google Fonts request exposes visitor IP | `index.html` loads fonts from Google. README says resume data never leaves the browser. | The font request reveals the IP address to Google. Resume content is not sent. | Self-host the three font families | Low |
| R-10 | Unused dependencies may be declared | Radix UI packages and `class-variance-authority` appear in `package.json`. Not found in the source files read. The check was not exhaustive. | Larger install and build without benefit | Search the source. Remove packages that are not used. | Low |
| R-11 | Missing icon file | `index.html` links an SVG icon at the site root. No public folder and no matching SVG file are in the repository. | Browser shows a 404 for the icon (not checked at runtime) | Add the icon under `public` or change the link | Low |
| R-12 | Missing link to a plan file | README links to a plan file one level above the repo root. That file is not in the repository. | Broken link for readers | Remove the link or add the file | Low |
| R-13 | localStorage quota | Entire resume, including the photo data URL, is stored under one key. The store file has no error handling around the persist write. | Large data may fail to save. Failure is silent to the user. (inferred) | Keep the 400 px photo cap. Catch and report storage errors. | Medium |
| R-14 | Heuristic score read as a real ATS result | `src/components/ats/ATSPanel.tsx` shows a disclaimer. Rules are simple word and regex checks. | Users may tune their resume to the rules | Keep the disclaimer. Explain the rules in the docs. | Low |
| R-15 | Product name suggests AI features | Name "AI Resume Builder" and "ResumeAI Pro" in the UI. No model or AI API call found in the files read. | Expectation gap for users (inferred) | Clarify the name or the feature list | Low |
| R-16 | Import reuses a demo action | `src/components/layout/TopBar.tsx` calls `loadDemoData` to load imported JSON | Naming makes the code harder to read | Rename to a generic load action | Low |
| R-17 | Accessibility | Several icon-only controls. Limited ARIA labels in the files read. (inferred from reading) | Screen reader and keyboard users may struggle | Run an accessibility audit and fix the findings | Medium |
