# Phase 7 — CI/CD and Deployment

**Status:** Not started  
**Branch (planned):** `2026-modernization-phase-7`

## Objective

Establish a reliable path from development to production.

## Inputs from Phase 1

- GitHub Actions runs Brakeman, bundler-audit, RuboCop, Rails tests, system tests.
- Vitest and yarn audit are not in Actions.
- System-test job likely no-ops / fails empty depending on Rails defaults.
- Kamal config uses placeholder host (`192.168.0.1`) and registry (`localhost:5555`).
- Docker production Dockerfile exists but Compose build was broken at audit time.

## Planned pipeline shape

```text
PR → install → Rails tests → Vitest → lint/security → production build → merge → deploy
```

Retain Kamal unless a later audit finds a compelling alternative.
