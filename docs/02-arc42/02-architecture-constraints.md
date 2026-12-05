# 2. Architecture constraints

This section lists the technical, organisational and convention constraints that shape the code.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Front end only. No backend, no account, no API calls for resume data. | `README.md` ("No backend"), [ADR-0002](../04-adr/0002-client-only-spa-without-backend.md) |
| React 18 and TypeScript in strict mode | `package.json` (`react` ^18.3.1), `tsconfig.json` (`"strict": true`) |
| Vite 5 for the dev server and the build | `package.json` (`vite` ^5.3.4), `vite.config.ts` |
| Tailwind CSS v3 with dark mode driven by a class on the html element | `tailwind.config.ts` (`darkMode: 'class'`), `package.json` (`tailwindcss` ^3.4.7) |
| Static hosting under a sub-path: the base path is `/AI_Resume_Builder/` | `vite.config.ts` (`base`) |
| Browser storage (localStorage) is the only persistence. The whole resume, photo included, is kept under one key. | `src/store/useResumeStore.ts` |
| Web fonts (Inter, Playfair Display, JetBrains Mono) load from Google Fonts at runtime | `index.html` |
| Node.js 18 or newer for local work. CI uses Node 20. | `README.md` (Prerequisites), `.github/workflows/deploy.yml` (`node-version: 20`) |
| PDF generation runs in the browser: jsPDF and html2canvas | `package.json` (`jspdf` ^2.5.1, `html2canvas` ^1.4.1), `src/lib/pdfExport.ts`, `src/lib/atsPdfExport.ts` |
| Lucide icons and Zustand for state | `package.json` (`lucide-react` ^0.414.0, `zustand` ^4.5.4) |

## Organisational constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| One repository holds the app, its docs and its deploy workflow. | Repository layout (observed) |
| Deployment runs on push to `main` through GitHub Actions and GitHub Pages. | [ADR-0006](../04-adr/0006-static-hosting-on-github-pages.md), `.github/workflows/deploy.yml` |
| The project is MIT licensed. | `README.md` (License) |
| The README asks contributors to open an issue before major work. | `README.md` (Contributing) |

## Conventions

| Convention | Background / evidence |
|------------|-----------------------|
| The `@/` import alias points to `src/`. | `tsconfig.json` (`paths`), `vite.config.ts` (`resolve.alias`), `CLAUDE.md` |
| Pure logic lives in `src/lib`. React hooks that wrap it live in `src/hooks`. Components are grouped by feature under `src/components`. | `ARCHITECTURE.md`, `README.md` (Project structure), observed in the tree |
| All TypeScript interfaces are in `src/types/resume.ts`. | `README.md` (Data model), `src/types/resume.ts` |
| UI text is English. Dates are formatted for `en-US`. | `src/lib/utils.ts`, `index.html` (`lang="en"`) |
| No test script and no lint script are defined. | `package.json` (`scripts`: dev, build, preview only) |
| Build script is `tsc` followed by `vite build`. | `package.json` (`build`) |

**Evidence:** `package.json`, `tsconfig.json`, `vite.config.ts`, `tailwind.config.ts`, `index.html`, `README.md`, `.github/workflows/deploy.yml`, `CLAUDE.md`
