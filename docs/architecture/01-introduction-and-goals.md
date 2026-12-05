# 1. Introduction and goals

## Purpose

ResumeAI Pro helps job seekers in technology build a recruiter-ready resume in the browser. The user
can check the resume against an ATS-style heuristic score and against a pasted job description. The
user then exports the result as PDF. The README describes the target users as high-tech job seekers.
No account is needed and no data is sent to a server (see [ADR-0002](../adr/0002-client-only-spa-without-backend.md)).

The package name is `ai-resume-builder` (`package.json`). The page title is "AI Resume Builder — Pro"
(`index.html`). The in-app brand is "Resume Pro" (`src/components/layout/TopBar.tsx`).

## Key features

- Six-step form for personal info, experience, projects, skills, education and certifications. ([FR-01](../requirements/traceability-matrix.md))
- Live preview with a template switcher. ([FR-02](../requirements/traceability-matrix.md))
- Real-time ATS score with six weighted categories. ([FR-05](../requirements/traceability-matrix.md))
- Job-description match with missing keywords. ([FR-06](../requirements/traceability-matrix.md))
- PDF export, with a text-layer PDF for the ATS template. ([FR-07](../requirements/traceability-matrix.md), [FR-08](../requirements/traceability-matrix.md))
- Auto-save, JSON export and import, and a demo resume. ([FR-10](../requirements/traceability-matrix.md) to [FR-12](../requirements/traceability-matrix.md))

Full list: [traceability matrix](../requirements/traceability-matrix.md).

## Top quality goals

1. **Privacy.** Resume content stays in the browser. ([QS-01](10-quality-requirements.md))
2. **ATS readability.** The ATS Optimized template exports a PDF with real text. ([QS-02](10-quality-requirements.md))
3. **Immediate feedback.** The preview and the scores update on each edit. ([QS-03](10-quality-requirements.md))
4. **Visual fidelity.** The other templates export as they look on screen. ([QS-04](10-quality-requirements.md))
5. **Maintainability (inferred goal).** The code is split into layers. Automated tests are not in place yet. ([NFR-06](../requirements/traceability-matrix.md))

## Stakeholders

| Stakeholder | Interest |
|-------------|----------|
| Job seekers (end users) | Build, check and export a resume quickly, without an account |
| Repository maintainers (GitHub owner ALPHAMAN-0) | Keep the app working, deployed and documented |
| Contributors | The README invites issues, a Vitest setup, more keyword banks, templates and accessibility work |
| Recruiters and ATS software (indirect) | Parse the exported PDF. They do not use the app. (inferred) |
</content>
