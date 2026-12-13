# Phase 2 — Developer Experience and Infrastructure

**Status:** Not started  
**Branch (planned):** `2026-modernization-phase-2`  
**Depends on:** Phase 1 audit

## Objective

Make the application easy to develop, test, and maintain.

## Inputs from Phase 1

- Docker Compose image build currently fails (`apt` 404 on `ruby:3.4.7-slim` base).
- Makefile uses Compose-oriented targets (`visualizer-start`, etc.), not `setup` / `dev` / `test` / `lint` / `build`.
- Dual lockfiles (`yarn.lock` + `package-lock.json`).
- README embeds Postgres credentials; Node host version may drift from `.node-version`.

## Planned tasks

- Review Dockerfile and Docker Compose configuration; restore reliable builds.
- Standardize Ruby, Node, and package manager versions.
- Review development vs production environment variables; add `.env.example`.
- Ensure database initialization works reliably.
- Standardize Rails and JavaScript commands through Makefile.
- Review asset compilation and development watch processes.
- Ensure startup does not depend on manually rebuilding assets.
- Document setup and troubleshooting.

## Acceptance criteria (draft)

- [ ] `docker compose up --build` succeeds on a clean machine
- [ ] Documented one-command setup path works
- [ ] `make test` / `make test-js` (or equivalent) run against a healthy stack
- [ ] Single JS package manager / lockfile policy documented and enforced
