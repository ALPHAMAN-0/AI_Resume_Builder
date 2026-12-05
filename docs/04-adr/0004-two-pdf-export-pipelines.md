---
status: accepted
date: 2026-04-21
decision-makers: project maintainers
---

# Two PDF export pipelines

## Context and Problem Statement

The README says ATS software needs real text, and that the visual templates are image-based.
Visual templates must look the same as the on-screen preview. Two libraries are used: jsPDF
writes PDF pages, and html2canvas draws a DOM element onto a canvas. The ATS Optimized template
has no graphics, so it can be written as text. How should the app export PDF files?

## Decision Drivers

* ATS parsers need selectable text
* Visual templates must keep their design
* The first page load should stay small

## Considered Options

* Two pipelines: jsPDF text for the ATS template, html2canvas raster for the others (chosen)
* html2canvas for every template
* Browser print dialog (window.print)
* Server-side headless browser

## Decision Outcome

Chosen option: "Two pipelines: jsPDF text for the ATS template, html2canvas raster for the
others", because ATS parsers can read the text of the ATS template, and the visual templates keep
their design. The ATS Optimized template is exported with jsPDF text calls in
`src/lib/atsPdfExport.ts`. The other templates render the hidden print root with html2canvas at
scale 3, cut the image at blank rows, and add JPEG slices to letter-size pages in
`src/lib/pdfExport.ts`. Both libraries are loaded with dynamic import at export time.

### Consequences

* Good, because the ATS template produces a PDF with selectable text.
* Good, because visual templates keep their design.
* Good, because the heavy libraries load on demand, so the first page load is smaller.
* Bad, because there are two code paths to maintain. A template change may need changes in both.
* Bad, because visual PDFs are not searchable.
* Bad, because page breaks for visual templates are chosen by scanning pixels, with a search window of 15% of a page (`src/lib/pdfExport.ts`).

### Confirmation

`src/lib/pdfExport.ts` routes `ats-minimal` to `exportATSPdf` and every other template to the
capture path. Both files use `await import(...)` for jsPDF, and html2canvas is imported only in
`src/lib/pdfExport.ts`. The capture call uses `scale: 3`. Reading these lines confirms the decision.

## Pros and Cons of the Options

### html2canvas for every template

* Good, because there is one code path and the output matches the preview.
* Bad, because every PDF is an image, so ATS software cannot read the text.
* Neutral, because the README makes ATS readability a goal for the ATS template (inferred for the other templates).

### Browser print dialog (window.print)

* Good, because the PDF has text and no PDF library is needed.
* Bad, because the user chooses the file name and settings, and the keyboard shortcut would open the print dialog (inferred).

### Server-side headless browser

* Good, because rendering is exact on the server.
* Bad, because it needs a backend and a browser on it, which conflicts with [ADR-0002](0002-client-only-spa-without-backend.md) (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`src/lib/pdfExport.ts`, `src/lib/atsPdfExport.ts`, `src/hooks/usePDFExport.ts`, `README.md`. The
earliest git evidence is the commit that added the export files, 2026-04-21. The original
reasoning was not recorded; points marked (inferred) are reconstructed.

Known risks: export waits for `document.fonts.ready` and then a fixed 300 ms, so a slow font load
can still produce a wrong capture. The ATS file name has an `_ATS_` suffix, while the README
describes a different file name. See [R-07](../02-arc42/11-risks-and-technical-debt.md).
