# ADR-0005: Rule-based heuristic ATS scoring and keyword matching

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; no dated file in the repository shows it.

## Context

The app gives an ATS score and a job-description match. [ADR-0002](0002-client-only-spa-without-backend.md) rules out a server that could run a model. The scoring code is in `src/lib/atsScorer.ts`. It uses fixed weights, word lists from `src/constants/actionVerbs.ts` and `src/constants/atsKeywords.ts`, and regular expressions. The matcher in `src/lib/jdMatcher.ts` uses a stop word list and a list of multi-word tech phrases. The panel shows a disclaimer that the score is a heuristic.

## Decision

We score resumes and match job descriptions with deterministic, rule-based pure functions. They run in the browser and use word lists and regular expressions.

## Alternatives Considered

### Alternative 1: Language model call to review the resume
- **Pros**: Richer, more specific feedback.
- **Cons**: Needs a server or an API key in the browser. Sends resume text to a third party. Costs money per use.
- **Why not**: Conflicts with the no-backend decision and the privacy claim. (inferred)

### Alternative 2: Embedding similarity in the browser
- **Pros**: Matches synonyms, which keywords do not.
- **Cons**: Model download size. Harder to explain. Harder to test.
- **Why not**: (inferred) The repository did not add a model library.

### Alternative 3: Commercial ATS checker API
- **Pros**: Maintained rules.
- **Cons**: Resume text leaves the browser.
- **Why not**: Conflicts with the privacy claim. (inferred)

## Consequences

### Positive
- Scores are repeatable for the same input.
- Pure functions are simple to unit test.
- No cost and no network call.

### Negative
- Keyword rules miss synonyms. The matcher counts a term as found only if the same token, or a listed phrase, appears in the resume.
- Simple rules can be gamed by adding keywords.
- No tests yet. See [NFR-06](../requirements/traceability-matrix.md).

### Risks
- Users may treat the score as the result of a real ATS. The disclaimer in `src/components/ats/ATSPanel.tsx` addresses this. See [R-14](../architecture/11-risks-and-technical-debt.md).
