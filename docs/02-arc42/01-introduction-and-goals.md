# 1. Introduction and goals

This section says what ResumeAI Pro is for, what it must do, and which qualities matter most.

## Purpose

ResumeAI Pro helps job seekers in technology build a recruiter-ready resume in the browser. The user
can check the resume against an ATS-style heuristic score and against a pasted job description. The
user then exports the result as PDF or JSON. The README describes the target users as high-tech job
seekers. No account is needed and no resume data is sent to a server (see
[ADR-0002](../04-adr/0002-client-only-spa-without-backend.md)).

The package name is `ai-resume-builder` (`package.json`). The page title is "AI Resume Builder — Pro"
(`index.html`). The in-app brand is "Resume Pro" (`src/components/layout/TopBar.tsx`).

## Requirements overview

The main features are listed below. The full list with IDs, design links, code paths and status is in
the [RTM](../05-rtm/README.md) under [functional requirements](../05-rtm/README.md#functional-requirements).

- Six-step form for personal info, experience, projects, skills, education and certifications (FR-01).
- Live preview with a switcher for five templates (FR-02).
- Real-time ATS-style score with six weighted categories and a grade (FR-05).
- Job-description match with the missing keywords ranked by frequency (FR-06).
- PDF export. The ATS Optimized template gives a PDF with a text layer (FR-07, FR-08).
- Auto-save, JSON export and import, and a demo resume (FR-10 to FR-12).

## Quality goals

| Priority | Quality goal | Motivation | Requirement |
|----------|--------------|------------|-------------|
| 1 | Security and privacy (ISO 25010: security) | Resume content stays in the browser. The README makes this a product claim. (`README.md`) | [NFR-01](../05-rtm/README.md#non-functional-requirements), [QS-01](10-quality-requirements.md) |
| 2 | Compatibility with ATS parsers (ISO 25010: compatibility) | The ATS Optimized template exports a PDF with real text. (`src/lib/atsPdfExport.ts`) | [FR-07](../05-rtm/README.md#functional-requirements), [QS-02](10-quality-requirements.md) |
| 3 | Usability: immediate feedback (ISO 25010: usability) | The preview and the scores update on each edit. (`src/hooks/useATSScore.ts`) | [FR-05](../05-rtm/README.md#functional-requirements), [QS-03](10-quality-requirements.md) |
| 4 | Visual fidelity of the exported PDF (ISO 25010: compatibility) | The other templates export as they look on screen. (`src/lib/pdfExport.ts`) | [NFR-03](../05-rtm/README.md#non-functional-requirements), [QS-04](10-quality-requirements.md) |
| 5 | Maintainability (ISO 25010: maintainability) | The code is split into layers. Automated tests are not in place yet (inferred goal). | [NFR-06](../05-rtm/README.md#non-functional-requirements), [QS-06](10-quality-requirements.md) |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Job seeker (End user) | Build, check and export a resume quickly, without an account |
| Maintainer (repository owner) | Keep the app working, deployed and documented |
| Contributor | The README invites issues, a Vitest setup, more keyword banks, templates and accessibility work |
| Recruiter and ATS software (indirect) | Parse the exported PDF. They do not use the app. (inferred) |

**Evidence:** `README.md`, `package.json`, `index.html`, `src/components/layout/TopBar.tsx`, `src/lib/atsPdfExport.ts`, `src/store/useResumeStore.ts`
