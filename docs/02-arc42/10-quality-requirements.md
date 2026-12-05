# 10. Quality requirements

This section turns the quality goals of [section 1](01-introduction-and-goals.md) into scenarios. The
measures come from the code. No timing or size targets are documented. Where a figure is missing,
the table says so.

## Quality tree

```mermaid
flowchart TD
  quality["Quality"]
  privacy["Privacy and security"]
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

| ID | Quality | Scenario | Measure | Related requirement | Verified by |
|----|---------|----------|---------|---------------------|-------------|
| QS-01 | Privacy | Source: job seeker. Stimulus: edits a resume. Response: no resume content is sent over the network. | Only request in the code: the Google Fonts stylesheet (`index.html`) | [NFR-01](../05-rtm/README.md#non-functional-requirements) | Static reading only |
| QS-02 | ATS readability | Source: job seeker. Stimulus: exports the ATS Optimized template. Response: the PDF contains text lines, not an image. | jsPDF text calls, Times font, letter size, 54 pt margins (`src/lib/atsPdfExport.ts`) | [FR-07](../05-rtm/README.md#functional-requirements) | Static reading only |
| QS-03 | Responsiveness | Source: job seeker. Stimulus: types in a field. Response: score and preview recalculate. | Memoised per data change (`src/hooks/useATSScore.ts`). Target not defined. | [FR-05](../05-rtm/README.md#functional-requirements) | Static reading only |
| QS-04 | Visual fidelity | Source: job seeker. Stimulus: exports a visual template. Response: the PDF matches the preview. | html2canvas at scale 3, waits for `document.fonts.ready` and 300 ms (`src/lib/pdfExport.ts`) | [NFR-03](../05-rtm/README.md#non-functional-requirements) | Static reading only |
| QS-05 | Storage | Source: job seeker. Stimulus: uploads a photo. Response: the stored image is small. | Longest side 400 px, JPEG 0.85, input cap 10 MB (`src/lib/imageUtils.ts`) | [NFR-05](../05-rtm/README.md#non-functional-requirements) | Static reading only |
| QS-06 | Maintainability | Source: maintainer. Stimulus: pushes to main. Response: the build runs before the site is deployed. | Build step in `.github/workflows/deploy.yml`. No test step. | [NFR-07](../05-rtm/README.md#non-functional-requirements), [NFR-06](../05-rtm/README.md#non-functional-requirements) | Static reading only |

None of these scenarios is covered by an automated test. See [NFR-06](../05-rtm/README.md#non-functional-requirements).

**Evidence:** `index.html`, `src/lib/atsPdfExport.ts`, `src/hooks/useATSScore.ts`, `src/lib/pdfExport.ts`, `src/lib/imageUtils.ts`, `.github/workflows/deploy.yml`
