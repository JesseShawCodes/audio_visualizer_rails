# Phase 8 — Documentation and Final Hardening

**Status:** Not started  
**Branch (planned):** `2026-modernization-phase-8`

## Objective

Make the application understandable and maintainable long-term.

## Planned documentation set

```text
documentation/
├── architecture.md          # exists from Phase 1; keep updated
├── modernization-roadmap.md # exists from Phase 1; mark phases complete
├── development.md
├── testing.md
├── deployment.md
├── audio-engine.md
├── visualizers.md
└── troubleshooting.md
```

## Other tasks

- Rewrite README for current Makefile / env / Docker workflow.
- Remove obsolete configuration and unused code left from earlier phases.
- Review security and accessibility findings.
- Final regression against the Phase 1 must-not-regress list.
