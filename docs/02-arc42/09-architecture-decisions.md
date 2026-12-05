# 9. Architecture decisions

This section lists every architecture decision record. Each one follows the MADR format described in
the [ADR index](../04-adr/README.md).

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](../04-adr/0002-client-only-spa-without-backend.md) | Client-only single-page app without a backend | accepted | 2026-04-21 |
| [0003](../04-adr/0003-zustand-with-persist-for-state.md) | Zustand with persist middleware for state | accepted | 2026-04-21 |
| [0004](../04-adr/0004-two-pdf-export-pipelines.md) | Two PDF export pipelines | accepted | 2026-04-21 |
| [0005](../04-adr/0005-heuristic-ats-scoring-and-keyword-matching.md) | Rule-based heuristic ATS scoring and keyword matching | accepted | 2026-04-21 |
| [0006](../04-adr/0006-static-hosting-on-github-pages.md) | Static hosting on GitHub Pages | accepted | 2026-04-21 |

**Evidence:** `docs/04-adr/README.md`, `.github/workflows/deploy.yml`, `src/store/useResumeStore.ts`
