# 6. Runtime view

Three scenarios cover the main runtime paths. They are read from the code. They were not run.

## Scenario 1: edit a field and auto-save

Each field calls a store action. The store updates the resume. The persist middleware writes the
saved slice to localStorage. Components that read the resume re-render. The ATS score is recalculated
in a `useMemo`.

```mermaid
sequenceDiagram
  actor User
  participant Field as Form step field
  participant Store as useResumeStore
  participant LS as localStorage
  participant Panel as ATSPanel
  participant Score as scoreResume

  User->>Field: types a character
  Field->>Store: setPersonalInfo with the new value
  Store->>LS: persist resumeData, activeTemplate, theme, templateAccents
  Store-->>Panel: new resumeData triggers re-render
  Panel->>Score: useATSScore calls scoreResume in useMemo
  Score-->>Panel: total score, grade, category results
  Panel-->>User: score ring and top improvements update
```

Source: `src/components/form/steps/PersonalInfoStep.tsx`, `src/store/useResumeStore.ts`, `src/hooks/useATSScore.ts`, `src/lib/atsScorer.ts`.

## Scenario 2: match a job description

The user pastes text into the job description box. The store keeps the text in memory only. It is not
saved to localStorage. `useJDMatch` runs the matcher whenever the text or the resume changes.

```mermaid
sequenceDiagram
  actor User
  participant Box as JDMatcher textarea
  participant Store as useResumeStore
  participant Hook as useJDMatch
  participant Matcher as matchJobDescription

  User->>Box: pastes job description
  Box->>Store: setJobDescription with the text
  Store-->>Hook: jobDescription changed
  Hook->>Matcher: matchJobDescription with text and resume
  Matcher->>Matcher: tokenise phrases and words, drop stop words
  Matcher-->>Hook: match percent, matched terms, missing terms ranked
  Hook-->>Box: render percent, counts and top ten missing terms
```

Source: `src/components/ats/JDMatcher.tsx`, `src/hooks/useJDMatch.ts`, `src/lib/jdMatcher.ts`.

## Scenario 3: export a PDF

Export starts from the Download PDF button or from Ctrl or Cmd plus P. The hook sets the busy state
and calls `exportToPDF`. The ATS Optimized template takes the text path. Every other template takes
the capture path.

```mermaid
sequenceDiagram
  actor User
  participant Trigger as TopBar button or AppShell shortcut
  participant Hook as usePDFExport
  participant Export as exportToPDF in pdfExport.ts
  participant ATS as exportATSPdf
  participant Visual as visual export path
  participant Browser as browser download

  User->>Trigger: clicks Download PDF or presses Ctrl or Cmd plus P
  Trigger->>Hook: handleExport
  Hook->>Export: exportToPDF with name, template and data
  alt ATS Optimized template
    Export->>ATS: write text lines with jsPDF
    ATS->>Browser: save file with the ATS suffix
  else Other templates
    Export->>Visual: show hidden print root
    Visual->>Visual: wait for document fonts and 300 ms
    Visual->>Visual: capture with html2canvas at scale 3
    Visual->>Visual: cut pages at whitespace rows, add JPEG slices with jsPDF
    Visual->>Browser: save file and hide print root again
  end
```

Source: `src/components/layout/AppShell.tsx`, `src/hooks/usePDFExport.ts`, `src/lib/pdfExport.ts`, `src/lib/atsPdfExport.ts`.
