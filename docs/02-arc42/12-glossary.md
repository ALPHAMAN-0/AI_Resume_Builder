# 12. Glossary

This section defines the domain terms and the acronyms used in these docs. The terms are sorted
alphabetically.

| Term | Definition |
|------|------------|
| Accent colour | The highlight colour per template. Set for Modern Tech, Creative Pro and Elegant Cream. |
| Action verb | A strong opening word for a bullet, such as "Led" or "Built". Word list in `src/constants/actionVerbs.ts`. |
| ADR | Architecture decision record. A short numbered note about one decision. See the [ADR index](../04-adr/README.md). |
| arc42 | The architecture documentation template used in this folder. See [arc42.org](https://arc42.org). |
| ATS | Applicant tracking system. Software that stores and filters job applications. |
| ATS Optimized | The template with zero graphics. Its PDF has real text. Code name `ats-minimal`. |
| Bullet | One line of achievement text in an experience or project entry. |
| C4 model | A set of architecture diagrams at four zoom levels: context, container, component and code. See the [C4 pages](../03-c4-model/README.md). |
| Container (C4) | A part that runs or stores data separately, such as the single-page app or the localStorage store. Not the same as a Docker container. |
| Creative Pro | The two-column template with a coloured sidebar. Code name `two-column-creative`. |
| Elegant Cream | The template with a cream header and a profile photo. Code name `elegant-cream`. |
| FR | Functional requirement. Used in the [traceability matrix](../05-rtm/README.md). |
| Grade | A letter from A to F derived from the total ATS score. |
| Heuristic | A rule of thumb, not a guarantee. The ATS score is one. |
| html2canvas | A library that draws a DOM element onto a canvas. Used for visual PDFs. |
| JD | Job description. The text a user pastes to compare with the resume. |
| jsPDF | A library that writes PDF files in the browser. Used for both PDF paths. |
| Keyword bank | A list of terms per role type, used by the keyword match score. Source: `src/constants/atsKeywords.ts`. |
| localStorage | Browser storage that keeps data across page loads on one device. |
| Mermaid | A text syntax for diagrams. Renders on GitHub. |
| MADR | Markdown Architectural Decision Records, the format used for the ADRs. See [adr.github.io/madr](https://adr.github.io/madr/). |
| Modern Tech | The two-column template with an indigo header. Code name `modern-tech`. |
| NFR | Non-functional requirement. Used in the [traceability matrix](../05-rtm/README.md). |
| Persist middleware | The Zustand add-on that saves selected state to storage and restores it on load. |
| Print root | A hidden copy of the active template, rendered for PDF capture. Element ID `resume-print-root`. |
| Quality scenario | A concrete example of a quality goal, with stimulus and response. See [section 10](10-quality-requirements.md). |
| Role type | One of seven categories detected from the job title (swe, data, ml, devops, security, pm, general), used to choose a keyword bank. |
| RTM | Requirements traceability matrix. See the [traceability matrix](../05-rtm/README.md). |
| Stop word | A common word the matcher ignores, such as "the" or "and". |
| Tailwind CSS | A utility-class CSS framework. Version 3 here. |
| Template | A render component that lays out a resume in one style. Five exist. |
| Text-layer PDF | A PDF with selectable text. Parsers can read it. |
| Vite | The build tool and dev server. |
| Weak phrase | An opening phrase the app flags, such as "Responsible for". Same file as action verbs. |
| Zustand | A small state library for React. |
