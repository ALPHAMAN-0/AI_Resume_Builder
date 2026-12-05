# 10. Quality requirements

## Quality tree

```mermaid
flowchart TD
  quality["Quality"]
  privacy["Privacy"]
  output["Output quality"]
  respond["Responsiveness"]
  storage["Storage"]
  maint["Maintainability"]

  quality --> privacy
  quality --> output
  quality --> respond
  quality --> storage
  quality --> maint
  privacy --> qs1["QS-01 resume data stays local"]
  output --> qs2["QS-02 ATS PDF has text"]
  output --> qs4["QS-04 visual PDF matches the preview"]
  respond --> qs3["QS-03 feedback updates on each edit"]
  storage --> qs5["QS-05 photo size is capped"]
  maint --> qs6["QS-06 build runs before deploy"]
```

## Quality scenarios

Measures come from the code. No timing or size targets are documented. Where a figure is missing,
the table says so.

| ID | Quality | Stimulus | Response | Measure in code | Verified by |
|----|---------|----------|----------|-----------------|-------------|
| QS-01 | Privacy | The user edits a resume | No resume content is sent over the network | Only request in the code: Google Fonts stylesheet (`index.html`) | Static reading only |
| QS-02 | ATS readability | The user exports the ATS Optimized template | The PDF contains text lines, not an image | jsPDF text calls, Times font, letter size, 54 pt margins (`src/lib/atsPdfExport.ts`) | Static reading only |
| QS-03 | Responsiveness | The user types in a field | Score and preview recalculate | Memoised per data change (`src/hooks/useATSScore.ts`). No timing target is documented. | Static reading only |
| QS-04 | Visual fidelity | The user exports a visual template | The PDF matches the preview | html2canvas at scale 3, waits for `document.fonts.ready` and 300 ms (`src/lib/pdfExport.ts`) | Static reading only |
| QS-05 | Storage | The user uploads a photo | The stored image is small | Longest side 400 px, JPEG 0.85, input cap 10 MB (`src/lib/imageUtils.ts`) | Static reading only |
| QS-06 | Maintainability | A push to main | The build runs before the site is deployed | Build step in `.github/workflows/deploy.yml`. No test step. | Static reading only |

None of these scenarios is covered by an automated test. See [NFR-06](../requirements/traceability-matrix.md).
