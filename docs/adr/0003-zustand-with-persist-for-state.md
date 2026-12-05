# ADR-0003: Zustand with persist middleware for state

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no dated file in the repository shows it.

## Context

The resume object is read by the form, the preview, the ATS panel, the job-description matcher and the export code. The UI also has state that many parts read: current step, active template, theme, zoom and the job description. The README requires auto-save to localStorage on every keystroke. The store lives in `src/store/useResumeStore.ts`.

## Decision

We keep all app state in one Zustand store. We persist four keys (resume data, active template, theme, template accents) to localStorage under one name, `ai-resume-builder-v1`. Other UI state is not persisted.

## Alternatives Considered

### Alternative 1: React Context with useReducer
- **Pros**: No extra dependency. Standard React.
- **Cons**: Any change re-renders every consumer of the context unless split. Persistence must be written by hand.
- **Why not**: The repository chose a store library with selectors and built-in persistence. (inferred)

### Alternative 2: Redux Toolkit
- **Pros**: Mature tooling and devtools.
- **Cons**: More boilerplate for a store with many actions.
- **Why not**: (inferred) The project keeps a small footprint.

## Consequences

### Positive
- Components subscribe to single fields with selectors, for example `useResumeStore((s) => s.activeTemplate)`.
- Persistence and partial saving are configured in one place.
- Store actions are short and easy to test (inferred).

### Negative
- The persist config has no `version` and no `migrate` function. A change to the saved shape has no upgrade path. See [R-03](../architecture/11-risks-and-technical-debt.md).
- Every change writes the full resume, including any photo data, to storage.

### Risks
- Storage quota errors are not handled in the store file. See [R-13](../architecture/11-risks-and-technical-debt.md).
- Imported JSON is written with the same action used for the demo data. See [R-16](../architecture/11-risks-and-technical-debt.md).
