# 2. Architecture constraints

## Technical constraints

| Constraint | Source |
|------------|--------|
| Front end only. No backend, no account, no API calls for resume data. | `README.md` ("No backend"), [ADR-0002](../adr/0002-client-only-spa-without-backend.md) |
| React 18 and TypeScript in strict mode | `package.json`, `tsconfig.json` |
| Vite 5 for dev server and build | `package.json`, `vite.config.ts` |
| Tailwind CSS v3 with dark mode driven by a class on the html element | `tailwind.config.ts` (`darkMode: 'class'`) |
| Static hosting under a sub-path: the base path is set to the repository name, with slashes on both ends | `vite.config.ts` |
| Browser storage (localStorage) is the only persistence. The whole resume, photo included, is kept under one key. | `src/store/useResumeStore.ts` |
| Web fonts (Inter, Playfair Display, JetBrains Mono) load from Google Fonts at runtime | `index.html` |
| Node.js 18 or newer for local work. CI uses Node 20. | `README.md`, `.github/workflows/deploy.yml` |
| PDF generation runs in the browser: jsPDF and html2canvas | `package.json`, `src/lib/pdfExport.ts`, `src/lib/atsPdfExport.ts` |

## Organisational constraints

- One repository holds the app and its deploy workflow. (observed)
- Deployment runs on push to `main` through GitHub Actions and GitHub Pages. ([ADR-0006](../adr/0006-static-hosting-on-github-pages.md))
- The project is MIT licensed (`README.md`).
- The README asks contributors to open an issue before major work.

## Conventions

- The `@/` import alias points to `src/`. (`tsconfig.json`, `vite.config.ts`, `CLAUDE.md`)
- Pure logic lives in `src/lib`. React hooks that wrap it live in `src/hooks`. Components are grouped by feature under `src/components`. (`ARCHITECTURE.md`, observed in the tree)
- All TypeScript interfaces are in `src/types/resume.ts`. (`README.md`)
- UI text is English. Dates are formatted for `en-US`. (`src/lib/utils.ts`, `index.html` sets `lang="en"`)
- No test script and no lint script are defined. (`package.json`)
</content>
