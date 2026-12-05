# 12. Glossary

| Term | Meaning in this repository |
|------|----------------------------|
| ADR | Architecture decision record. A short numbered note about one decision. See [adr/README.md](../adr/README.md). |
| arc42 | The architecture documentation template used in this folder. See [arc42.org](https://arc42.org). |
| ATS | Applicant tracking system. Software that stores and filters job applications. |
| ATS Optimized | The template with zero graphics. Its PDF has real text. Code name `ats-minimal`. |
| Accent colour | The highlight colour per template. Set for Modern Tech, Creative Pro and Elegant Cream. |
| Action verb | A strong opening word for a bullet, such as "Led" or "Built". Word list in `src/constants/actionVerbs.ts`. |
| Weak phrase | An opening phrase the app flags, such as "Responsible for". Same file as action verbs. |
| Bullet | One line of achievement text in an experience or project entry. |
| Creative Pro | The two-column template with a coloured sidebar. Code name `two-column-creative`. |
| Elegant Cream | The template with a cream header and a profile photo. Code name `elegant-cream`. |
| Grade | A letter from A to F derived from the total ATS score. |
| Heuristic | A rule of thumb, not a guarantee. The ATS score is one. |
| Keyword bank | A list of terms per role type, used by the keyword match score. Source: `src/constants/atsKeywords.ts`. |
| html2canvas | A library that draws a DOM element onto a canvas. Used for visual PDFs. |
| jsPDF | A library that writes PDF files in the browser. Used for both PDF paths. |
| JD | Job description. The text a user pastes to compare with the resume. |
| localStorage | Browser storage that keeps data across page loads on one device. |
| Mermaid | A text syntax for diagrams. Renders on GitHub. |
| Modern Tech | The two-column template with an indigo header. Code name `modern-tech`. |
| NFR | Non-functional requirement. Used in the [traceability matrix](../requirements/traceability-matrix.md). |
| FR | Functional requirement. Used in the [traceability matrix](../requirements/traceability-matrix.md). |
| Persist middleware | The Zustand add-on that saves selected state to storage and restores it on load. |
| Print root | A hidden copy of the active template, rendered for PDF capture. Element ID `resume-print-root`. |
| Quality scenario | A concrete example of a quality goal, with stimulus and response. See [10-quality-requirements.md](10-quality-requirements.md). |
| RTM | Requirements traceability matrix. See [traceability matrix](../requirements/traceability-matrix.md). |
| Role type | One of seven categories detected from the job title, used to choose a keyword bank. |
| Stop word | A common word the matcher ignores, such as "the" or "and". |
| Tailwind CSS | A utility-class CSS framework. Version 3 here. |
| Template | A render component that lays out a resume in one style. Five exist. |
| Text-layer PDF | A PDF with selectable text. Parsers can read it. |
| Vite | The build tool and dev server. |
| Zustand | A small state library for React. |
