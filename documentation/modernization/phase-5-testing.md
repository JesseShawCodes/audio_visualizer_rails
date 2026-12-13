# Phase 5 — Testing and Code Quality

**Status:** Not started  
**Branch (planned):** `2026-modernization-phase-5`

## Objective

Make changes safer and prevent regressions across Rails, Vitest, and browser workflows.

## Inputs from Phase 1

- Vitest: 34 tests, strong coverage of JS modules.
- Rails: 3 Minitest cases; no system tests in repo despite CI job.
- CI omits Vitest; `bin/ci` omits Vitest as well.
- Yarn audit reports many transitive tooling advisories.

## Planned tasks

- Add Vitest to CI and `bin/ci`.
- Expand request/system coverage for core workflows.
- Keep/extend tests around audio analysis and visualizer math as architecture changes.
- Configure coverage reporting thresholds where useful.
- Enforce RuboCop; keep Brakeman and bundler-audit.
- Add frontend linting if warranted.
- Triage yarn audit findings.

## Suggested matrix

| Component | Approach |
|-----------|----------|
| Rails controllers/requests | Minitest |
| Audio analysis | Vitest |
| Visualization calculations | Vitest |
| Stimulus lifecycle | Vitest + jsdom |
| Full workflows | Capybara + Selenium (or drop unused CI job) |
