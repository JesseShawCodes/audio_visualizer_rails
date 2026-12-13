# Phase 3 — Rails and Ruby Modernization

**Status:** Not started  
**Branch (planned):** `2026-modernization-phase-3`

## Objective

Establish a clean, maintainable Rails foundation on Rails 8.1.x without unnecessary service-object churn.

## Inputs from Phase 1

- No domain models or app tables.
- Unused gems: `jbuilder`, `image_processing`, `rspec-rails` (suite is Minitest).
- Solid Cache/Queue/Cable configured but unused by product features.
- Controllers are thin; most complexity is client-side.

## Planned tasks

- Review Rails application configuration.
- Remove unused dependencies after confirming no references.
- Choose a single test framework story (keep Minitest; remove unused RSpec).
- Review Solid\* necessity and configuration.
- Review indexes/constraints only if models are introduced.
- Audit auth/authorization only if scope expands beyond a public visualizer.

## Acceptance criteria (draft)

- [ ] Gemfile reflects actual usage
- [ ] Test framework documentation matches the suite in `test/`
- [ ] No behavior regressions to the visualizer page
