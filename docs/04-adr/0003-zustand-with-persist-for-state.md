---
status: accepted
date: 2026-04-21
decision-makers: project maintainers
---

# Zustand with persist middleware for state

## Context and Problem Statement

The resume object is read by the form, the preview, the ATS panel, the job-description matcher
and the export code. The UI also has state that many parts read: current step, active template,
theme, zoom and the job description. The README requires auto-save to localStorage on every
change. How should this state be held and saved?

## Decision Drivers

* Many components read the same resume object
* Auto-save on every change
* Small footprint with few dependencies

## Considered Options

* Zustand with the persist middleware (chosen)
* React Context with useReducer
* Redux Toolkit

## Decision Outcome

Chosen option: "Zustand with the persist middleware", because it gives one store with selectors
and built-in persistence to localStorage. The store lives in `src/store/useResumeStore.ts`.
It keeps all app state in one store and persists four keys (resume data, active template, theme,
template accents) under the name `ai-resume-builder-v1`. Other UI state is not persisted.

### Consequences

* Good, because components subscribe to single fields with selectors, for example `useResumeStore((s) => s.activeTemplate)`.
* Good, because persistence and partial saving are configured in one place.
* Good, because store actions are short and easy to test (inferred).
* Bad, because the persist config has no `version` and no `migrate` function, so a change to the saved shape has no upgrade path. See [R-03](../02-arc42/11-risks-and-technical-debt.md).
* Bad, because every change writes the full resume, including any photo data, to storage.
* Bad, because storage quota errors are not handled in the store file. See [R-13](../02-arc42/11-risks-and-technical-debt.md).
* Bad, because imported JSON is written with the same action used for the demo data. See [R-16](../02-arc42/11-risks-and-technical-debt.md).

### Confirmation

`src/store/useResumeStore.ts` calls `persist` with `name: 'ai-resume-builder-v1'` and a
`partialize` function that returns the four persisted keys. A code review of a change to the
persisted shape should check for a `version` and `migrate` pair (R-03).

## Pros and Cons of the Options

### React Context with useReducer

* Good, because it needs no extra dependency and is standard React.
* Bad, because any change re-renders every consumer of the context unless the context is split.
* Bad, because persistence must be written by hand (inferred).

### Redux Toolkit

* Good, because it has mature tooling and devtools.
* Bad, because it adds boilerplate for a store with many actions (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`src/store/useResumeStore.ts`, `package.json`. The earliest git evidence is the commit that added
the store, 2026-04-21. The original reasoning was not recorded; points marked (inferred) are
reconstructed.
