# 4. Solution strategy

The table lists the main choices. Each choice that has an ADR links to it.

| Area | Choice | Why (source or inferred) | Record |
|------|--------|--------------------------|--------|
| Architecture style | Client-only single-page app, no backend | README says "No backend". Privacy is a stated feature. | [ADR-0002](../adr/0002-client-only-spa-without-backend.md) |
| UI framework | React 18 with TypeScript | `README.md` tech stack, `package.json` | No ADR. Common choice, low impact. |
| Build tool | Vite 5 | `package.json`, `vite.config.ts` | No ADR. Low impact. |
| State management | Zustand with the persist middleware | Single resume object plus UI state. Auto-save on each change. | [ADR-0003](../adr/0003-zustand-with-persist-for-state.md) |
| Styling | Tailwind CSS v3, dark mode through a class | `tailwind.config.ts`, `src/components/layout/AppShell.tsx` | No ADR. Low impact. |
| Icons | Lucide React | Used across components (`src/components/layout/TopBar.tsx`) | No ADR. Low impact. |
| PDF export | Two pipelines: jsPDF text for the ATS template, html2canvas raster for the others | ATS parsers need text. Visual templates need fidelity. | [ADR-0004](../adr/0004-two-pdf-export-pipelines.md) |
| Resume scoring | Rule-based heuristic in pure functions | No backend. Deterministic and testable. | [ADR-0005](../adr/0005-heuristic-ats-scoring-and-keyword-matching.md) |
| Hosting | GitHub Pages, deployed by GitHub Actions | README deploy section, `.github/workflows/deploy.yml` | [ADR-0006](../adr/0006-static-hosting-on-github-pages.md) |
| Code layout | Folders by layer: `lib`, `hooks`, `store`, `constants`, `types`, and by feature for components | Observed in `src` | No ADR. Structure only. |
| Heavy libraries | html2canvas and jsPDF loaded with dynamic import at export time | Keeps the first load small. `src/lib/pdfExport.ts` | Part of [ADR-0004](../adr/0004-two-pdf-export-pipelines.md) |

Radix UI packages and `class-variance-authority` are declared in `package.json`. They were not found in the
source files read. (See [R-10](11-risks-and-technical-debt.md).)
</content>
