# ADR-0004: Two PDF export pipelines

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no dated file in the repository shows it.

## Context

The README says ATS software needs real text, and that the visual templates are image-based. Visual templates must look the same as the on-screen preview. Two libraries are used: jsPDF writes PDF pages, and html2canvas draws a DOM element onto a canvas. Both are loaded only when the user exports. The ATS Optimized template has no graphics, so it can be written as text.

## Decision

We export the ATS Optimized template with jsPDF text calls in `src/lib/atsPdfExport.ts`. We export the other templates by rendering the hidden print root with html2canvas at scale 3, cutting the image at blank rows, and adding JPEG slices to letter-size pages in `src/lib/pdfExport.ts`.

## Alternatives Considered

### Alternative 1: html2canvas for every template
- **Pros**: One code path. Output matches the preview exactly.
- **Cons**: Every PDF is an image. ATS software cannot read the text.
- **Why not**: The README makes ATS readability a goal for the ATS template. (inferred for the other templates)

### Alternative 2: Browser print dialog (window.print)
- **Pros**: Text PDF. No PDF library needed.
- **Cons**: The user picks the file name and the settings. The keyboard shortcut would open the print dialog.
- **Why not**: (inferred) The app wants a one-step download with a set file name. The shortcut is wired to the app's own export.

### Alternative 3: Server-side headless browser
- **Pros**: Exact rendering on the server.
- **Cons**: Needs a backend and a browser on it.
- **Why not**: Conflicts with [ADR-0002](0002-client-only-spa-without-backend.md). (inferred)

## Consequences

### Positive
- The ATS template produces a PDF with selectable text.
- Visual templates keep their design.
- The heavy libraries load on demand, so the first page load is smaller.

### Negative
- Two code paths to maintain. Changes to a template may need changes in both.
- Visual PDFs are not searchable.
- Page breaks for visual templates are chosen by scanning pixels. The scan has a search window of 15% of a page. (see `src/lib/pdfExport.ts`)

### Risks
- Export waits for `document.fonts.ready`, then a fixed 300 ms. A slow font load can still produce a wrong capture.
- The ATS file name has an `_ATS_` suffix. The README describes a different file name. See [R-07](../architecture/11-risks-and-technical-debt.md).
