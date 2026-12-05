# 3. Context and scope

## Business context

- **Job seeker** builds a resume, checks it, and downloads it as PDF or JSON.
- **Job seeker** pastes a job description into the app. The text stays in the browser. The app does not fetch job posts.
- The app does not send resumes to recruiters, and it has no sharing feature.

## Technical context

The app runs in the user's browser as static files. It reads and writes one localStorage key. It loads
fonts from Google Fonts. It creates PDF and JSON files that the browser saves to the user's device.

```mermaid
flowchart LR
  user["Job seeker"]
  app["ResumeAI Pro single page app in the browser"]
  ls["localStorage key ai-resume-builder-v1"]
  fonts["Google Fonts stylesheet and font files"]
  files["Downloaded PDF and JSON files"]
  pages["GitHub Pages static hosting"]
  gha["GitHub Actions deploy workflow"]

  user -->|"edits form and pastes job description"| app
  app -->|"reads and writes resume data"| ls
  app -->|"requests web fonts"| fonts
  app -->|"saves on download"| files
  files -->|"user keeps"| user
  gha -->|"builds and deploys dist folder"| pages
  pages -->|"serves static files"| user
```

## External interfaces

| Interface | Direction | Data | Source |
|-----------|-----------|------|--------|
| Browser localStorage | read and write | Resume, template, theme, accent colours | `src/store/useResumeStore.ts` |
| Google Fonts | request, read-only | Font CSS and font files. No resume data is sent. | `index.html` |
| File download (PDF and JSON) | write to user's device | Resume content | `src/lib/pdfExport.ts`, `src/lib/atsPdfExport.ts`, `src/lib/jsonPortability.ts` |
| File upload (JSON and photo) | read from user's device | Resume JSON, image | `src/components/layout/TopBar.tsx`, `src/components/form/steps/PersonalInfoStep.tsx` |
| GitHub Pages and GitHub Actions | build and host | Static build output | `.github/workflows/deploy.yml` |

The only network request made by the running app that the code shows is the Google Fonts request.
The request tells Google the visitor's IP address (see [R-09](11-risks-and-technical-debt.md)).
</content>
