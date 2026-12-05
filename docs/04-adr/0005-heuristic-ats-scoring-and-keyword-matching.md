---
status: accepted
date: 2026-04-21
decision-makers: project maintainers
---

# Rule-based heuristic ATS scoring and keyword matching

## Context and Problem Statement

The app gives an ATS-style score and a job-description match. A server that could run a language
model is ruled out by [ADR-0002](0002-client-only-spa-without-backend.md). How should the app
score a resume and compare it with a job description without a backend?

## Decision Drivers

* No backend and no network call for resume content
* Repeatable results for the same input
* Simple enough to explain and to test

## Considered Options

* Deterministic, rule-based pure functions with word lists and regular expressions (chosen)
* Language model call to review the resume
* Embedding similarity in the browser
* Commercial ATS checker API

## Decision Outcome

Chosen option: "Deterministic, rule-based pure functions", because it runs in the browser, has no
cost and no network call, and gives the same result for the same input. The scorer in
`src/lib/atsScorer.ts` uses fixed weights, word lists from `src/constants/actionVerbs.ts` and
`src/constants/atsKeywords.ts`, and regular expressions. The matcher in `src/lib/jdMatcher.ts`
uses a stop word list and a list of multi-word tech phrases. The panel shows a disclaimer that the
score is a heuristic.

### Consequences

* Good, because scores are repeatable for the same input.
* Good, because pure functions are simple to unit test.
* Good, because there is no cost and no network call.
* Bad, because keyword rules miss synonyms. The matcher counts a term as found only if the same token, or a listed phrase, appears in the resume.
* Bad, because simple rules can be gamed by adding keywords.
* Bad, because there are no automated tests yet. See [NFR-06](../05-rtm/README.md#non-functional-requirements).

### Confirmation

`src/lib/atsScorer.ts` and `src/lib/jdMatcher.ts` import no React and no network API. The
disclaimer text is in `src/components/ats/ATSPanel.tsx`. A test for both pure functions would
confirm the behaviour. None exists yet.

## Pros and Cons of the Options

### Language model call to review the resume

* Good, because feedback can be richer and more specific.
* Bad, because it needs a server or an API key in the browser, sends resume text to a third party, and costs money per use (inferred).
* Bad, because it conflicts with the no-backend decision and the privacy claim (inferred).

### Embedding similarity in the browser

* Good, because it matches synonyms, which keyword rules do not.
* Bad, because the model download is large, and the result is harder to explain and to test (inferred).

### Commercial ATS checker API

* Good, because the rules are maintained by the vendor.
* Bad, because resume text leaves the browser, which conflicts with the privacy claim (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence:
`src/lib/atsScorer.ts`, `src/lib/jdMatcher.ts`, `src/constants/actionVerbs.ts`,
`src/constants/atsKeywords.ts`, `src/components/ats/ATSPanel.tsx`. The earliest git evidence is the
commit that added the scorer, 2026-04-21. The original reasoning was not recorded; points marked
(inferred) are reconstructed.

The six scoring categories have fixed maximum points: Contact Info 15, Section Coverage 20, Action
Verbs 20, Quantified Results 20, Keyword Match 15 and Format and Length 10. The grade bands are A
from 85, B from 70, C from 55, D from 40, and F below that. Users may read the score as the result of a
real ATS. The disclaimer addresses this. See [R-14](../02-arc42/11-risks-and-technical-debt.md).
