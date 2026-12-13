# Modernization Roadmap

Persistent tracking document for the Audio Visualizer Rails modernization effort. The original planning narrative lives in [`Modernization.md`](../Modernization.md) at the repository root.

## Goals

- Keep the Rails monolith (Hotwire + Stimulus + p5.js + Tailwind).
- Improve architecture, testing, DX, CI/CD, and UI without rewriting for fashion.
- Ship each phase on its own branch with clear acceptance criteria.

## Phase status

| Phase | Branch | Focus | Status |
|-------|--------|-------|--------|
| 1 | `2026-modernization-phase-1` | Baseline and application audit | In progress |
| 2 | `2026-modernization-phase-2` | Developer experience and infrastructure | Not started |
| 3 | `2026-modernization-phase-3` | Rails and Ruby modernization | Not started |
| 4 | `2026-modernization-phase-4` | Frontend and visualization architecture | Not started |
| 5 | `2026-modernization-phase-5` | Testing and code quality | Not started |
| 6 | `2026-modernization-phase-6` | UI/UX modernization | Not started |
| 7 | `2026-modernization-phase-7` | CI/CD and deployment | Not started |
| 8 | `2026-modernization-phase-8` | Documentation and final hardening | Not started |

## Documentation index

| Document | Purpose |
|----------|---------|
| [architecture.md](./architecture.md) | Current architecture overview |
| [modernization/phase-1-audit.md](./modernization/phase-1-audit.md) | Phase 1 audit, debt, backlog, baseline results |
| [modernization/phase-2-infrastructure.md](./modernization/phase-2-infrastructure.md) | Phase 2 plan stub |
| [modernization/phase-3-rails.md](./modernization/phase-3-rails.md) | Phase 3 plan stub |
| [modernization/phase-4-visualization.md](./modernization/phase-4-visualization.md) | Phase 4 plan stub |
| [modernization/phase-5-testing.md](./modernization/phase-5-testing.md) | Phase 5 plan stub |
| [modernization/phase-6-ui-ux.md](./modernization/phase-6-ui-ux.md) | Phase 6 plan stub |
| [modernization/phase-7-cicd.md](./modernization/phase-7-cicd.md) | Phase 7 plan stub |
| [modernization/phase-8-documentation.md](./modernization/phase-8-documentation.md) | Phase 8 plan stub |

## Priorities

| Priority | Recommendation |
|----------|----------------|
| High | Modularize audio and visualization logic |
| High | Establish reliable automated testing (including Vitest in CI) |
| High | Improve developer onboarding / Docker reliability |
| High | Establish reliable CI/CD |
| Medium | Improve UI/UX |
| Medium | Review caching and background processing (currently unused) |
| Low | Introduce a separate frontend framework |
| Low | Introduce microservices |
| Low | Replace Kamal unless audit finds a compelling reason |

## Git workflow

```text
main
  ├── 2026-modernization-phase-1
  ├── 2026-modernization-phase-2
  ├── …
  └── 2026-modernization-phase-8
```

Each phase should produce: scoped tasks, acceptance criteria, verification notes, a completion summary, and a PR into the current baseline.
