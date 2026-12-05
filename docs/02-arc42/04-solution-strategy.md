# 4. Solution strategy

This section lists the main technology and structure choices and how they meet the quality goals in
[section 1](01-introduction-and-goals.md). Each choice with an ADR links to it.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Keep resume data private, with no account | Client-only single-page app, no backend. Data stays in the browser. | [ADR-0002](../04-adr/0002-client-only-spa-without-backend.md) |
| Share state across many components and save it on each change | One Zustand store with the persist middleware, one localStorage key | [ADR-0003](../04-adr/0003-zustand-with-persist-for-state.md) |
| ATS parsers read the exported PDF | ATS template written as text with jsPDF. Other templates rendered to images with html2canvas. | [ADR-0004](../04-adr/0004-two-pdf-export-pipelines.md) |
| Give fast feedback on each edit with no server | Rule-based pure functions for the score and the match, memoised per data change | [ADR-0005](../04-adr/0005-heuristic-ats-scoring-and-keyword-matching.md) |
| Publish the app with no server cost | GitHub Pages, deployed by GitHub Actions on each push to `main` | [ADR-0006](../04-adr/0006-static-hosting-on-github-pages.md) |
| Front end framework and UI | React 18 with TypeScript, Tailwind CSS v3 with dark mode through a class, Lucide icons | No ADR. Common choice, low impact. |
| Build tool | Vite 5 for the dev server and the build | No ADR. Low impact. |
| Code layout | Folders by layer: `lib` (pure logic), `hooks`, `store`, `constants`, `types`, and by feature for components | No ADR. Structure only. (observed in `src`) |
| Small first page load | html2canvas and jsPDF are loaded with dynamic import at export time | Part of [ADR-0004](../04-adr/0004-two-pdf-export-pipelines.md). `src/lib/pdfExport.ts` |
| Privacy of resume photos and storage size | Photos are scaled to 400 px and saved as JPEG at quality 0.85 | No ADR. See [NFR-05](../05-rtm/README.md#non-functional-requirements). |

The Radix UI packages and `class-variance-authority` are declared in `package.json`. No file in `src`
imports them. See [R-10](11-risks-and-technical-debt.md).

**Evidence:** `package.json`, `src/store/useResumeStore.ts`, `src/lib/pdfExport.ts`, `src/lib/atsScorer.ts`, `.github/workflows/deploy.yml`, `tailwind.config.ts`, `src/components/layout/AppShell.tsx`
