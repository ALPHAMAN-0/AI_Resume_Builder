# 3. Context and scope

This section describes what surrounds the app and what is inside and outside its scope.

## Business context

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Job seeker | Resume fields, photo, a job description pasted as text, a JSON backup to import | The live preview, the ATS-style score, the job-description match, a PDF or JSON file |
| Google Fonts | A request for the font stylesheet (the visitor's IP address reaches Google) | Font CSS and font files. No resume data is sent. |
| GitHub Pages | A request for the app files | The built static files |

The app does not send resumes to recruiters, and it has no sharing feature. It does not fetch job
posts. The job description is typed or pasted by the user.

## Technical context

The app runs in the user's browser as static files. It reads and writes one localStorage key. It
loads fonts from Google Fonts. It creates PDF and JSON files that the browser saves to the user's
device. The C4 diagrams are in [C4 Level 1](../03-c4-model/01-system-context.md) and
[C4 Level 2](../03-c4-model/02-container.md).

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Browser localStorage | Key `ai-resume-builder-v1`, JSON text | Web Storage API, same browser only |
| Google Fonts | CSS and font files | HTTPS, read-only |
| File download (PDF and JSON) | PDF (jsPDF) and JSON | Browser download to the user's device |
| File upload (JSON and photo) | JSON file, image file | Browser file input |
| GitHub Pages and GitHub Actions | Static build output (`dist`) | GitHub Pages artifact, HTTPS |

The only network request made by the running app that the code shows is the Google Fonts request
(`index.html`). The request tells Google the visitor's IP address (see [R-09](11-risks-and-technical-debt.md)).

## Scope

- **Inside the system:** the form, the preview, the five templates, the ATS-style score, the job-description match, PDF and JSON export and import, theme and accent settings, and the demo resume.
- **Outside the system:** the hosting (GitHub Pages), the build and deploy (GitHub Actions), the font service (Google Fonts), and the ATS software that reads a downloaded PDF.
- **Not done by the system:** no sign-in, no sync between devices, no server-side storage, no AI model call, no sending of resumes, and no checks by real ATS systems.

**Evidence:** `index.html`, `src/store/useResumeStore.ts`, `src/lib/pdfExport.ts`, `src/lib/atsPdfExport.ts`, `src/lib/jsonPortability.ts`, `src/components/layout/TopBar.tsx`, `.github/workflows/deploy.yml`
