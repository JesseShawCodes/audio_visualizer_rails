# Phase 1 — Baseline and Application Audit

**Objective:** Understand what we have before changing anything.  
**Branch:** `2026-modernization-phase-1`  
**Audit date:** 2026-12-12  
**Status:** Complete (audit documentation; no product code changes)

## Acceptance criteria

- [x] Document current architecture
- [x] Identify Rails models, controllers, views, and routes
- [x] Inventory JavaScript controllers and p5.js implementation
- [x] Review Gemfile and package.json dependencies
- [x] Identify outdated, unused, or redundant dependencies
- [x] Review database schema and migrations
- [x] Review existing RSpec/Vitest coverage (note: backend is Minitest, not RSpec)
- [x] Identify security vulnerabilities and configuration risks
- [x] Establish baseline application functionality / must-not-regress list
- [x] Produce deliverables listed below

## Deliverables

| Deliverable | Location |
|-------------|----------|
| Architecture overview | [`../architecture.md`](../architecture.md) |
| Dependency inventory | This document § Dependency inventory |
| Technical debt inventory | This document § Technical debt |
| Modernization backlog | This document § Modernization backlog |
| Baseline test results | This document § Baseline verification |
| Roadmap tracker | [`../modernization-roadmap.md`](../modernization-roadmap.md) |

---

## Application inventory

### Rails surface area

| Component | Files / notes |
|-----------|---------------|
| Models | `app/models/application_record.rb` only |
| Controllers | `application_controller.rb`, `visualizer_controller.rb` |
| Views | `visualizer/index.html.erb`, layouts, PWA views |
| Helpers | Empty modules |
| Routes | Root visualizer, health, PWA |
| Migrations | None for app tables; schema version `0` |
| Seeds | Empty template |
| Tests (Rails) | 2 controller/integration test files, 3 tests total |

### JavaScript surface area

| Module | Role |
|--------|------|
| `controllers/visualizer_controller.js` | DOM bindings, settings, p5 orchestration, shortcuts |
| `audio/audio_engine.js` | AudioContext, MediaElementSource, AnalyserNode, `loadFile` |
| `visualizers/particle_visualizer.js` | Particle + pulse mode |
| `visualizers/bars_visualizer.js` | Frequency bars |
| `visualizers/circle_visualizer.js` | Radial pulse |
| Vitest suite | 7 files, 34 tests |

### Audio / visualization answers (roadmap questions)

| Question | Answer |
|----------|--------|
| What audio input methods are supported? | Default hosted MP3; local file picker; drag-and-drop. No microphone. |
| How many visualization modes exist? | Three: particles, bars, circle |
| Is p5.js handling audio analysis, rendering, or both? | Rendering only. Analysis is Web Audio via `AudioEngine`. |
| How are visualization settings stored? | In-memory on Stimulus controller only |
| Are there architectural bottlenecks? | Yes — `VisualizerController` concentrates UI + audio resume + p5 draw loop + registry. Incomplete cleanup (blob URLs, AudioContext). Volume slider unbound; timeline not seekable. |
| What does the test suite cover? | Vitest covers audio engine, visualizers, Stimulus controller heavily. Rails covers index success + modern browser gate only. No system tests present despite CI job. |
| Unused dependencies / legacy patterns? | See dependency and debt sections |

---

## Dependency inventory

### Runtime versions

| Tool | Declared / locked |
|------|-------------------|
| Ruby | `.ruby-version` → `3.4.7` |
| Node | `.node-version` → `25.0.0` |
| Rails | `8.1.3` |
| PostgreSQL (Compose) | `16-alpine` |

### Ruby gems (direct)

| Gem | Locked | Assessment |
|-----|--------|------------|
| rails | 8.1.3 | Core — keep |
| propshaft | 1.3.2 | Core — keep |
| pg | 1.6.3 | Core — keep |
| puma | 8.0.2 | Core — keep |
| jsbundling-rails | 1.3.1 | Core — keep |
| cssbundling-rails | 1.4.3 | Core — keep |
| turbo-rails | 2.0.23 | Core — keep |
| stimulus-rails | 1.3.4 | Core — keep |
| jbuilder | 2.15.1 | **Unused** — no JSON API views |
| solid_cache | 1.0.10 | Configured; no app feature usage |
| solid_queue | 1.4.0 | Configured; no jobs beyond scaffold |
| solid_cable | 4.0.0 | Configured; no Action Cable features |
| bootsnap | 1.24.5 | Keep |
| kamal | 2.11.0 | Deploy tooling — keep pending Phase 7 |
| thruster | 0.1.21 | Production asset acceleration — keep |
| image_processing | 1.14.0 | **Unused** — no Active Storage variants |
| bundler-audit | 0.9.3 | Keep |
| brakeman | 8.0.4 | Keep |
| rubocop-rails-omakase | 1.1.0 | Keep |
| simplecov | 0.22.0 | Keep |
| rspec-rails | 7.1.1 | **Unused / redundant** — suite is Minitest |
| capybara | 3.40.0 | Declared; no system tests in `test/` |
| selenium-webdriver | 4.44.0 | Declared; no system tests in `test/` |
| web-console | (dev) | Keep |
| debug | (dev/test) | Keep |

**Roadmap correction:** `Modernization.md` lists “Backend testing: RSpec 7”. The repository runs **Minitest** via `rails/test_help`. `rspec-rails` is present in the Gemfile but unused (no `spec/` directory).

### JavaScript packages

| Package | Resolved | Assessment |
|---------|----------|------------|
| @hotwired/stimulus | 3.2.2 | Core |
| @hotwired/turbo-rails | 8.0.23 | Core |
| p5 | 1.11.13 | Core |
| esbuild | 0.21.5 | Build |
| tailwindcss / @tailwindcss/cli | 4.3.0 | Build |
| vitest | 4.1.8 | Test — peer warns missing `vite` |
| @vitest/coverage-v8 | 4.1.8 | Coverage |
| jsdom | 29.1.1 | Test |
| @testing-library/dom | 10.4.1 | Test |
| vitest-canvas-mock | 1.1.4 | Test |

### Lockfile / package manager notes

- Both `yarn.lock` and `package-lock.json` exist. Compose/Dockerfile use Yarn. Dual lockfiles risk drift.
- Dependabot covers Bundler and GitHub Actions only — **not** npm/yarn.

---

## Database and migrations

| Artifact | Finding |
|----------|---------|
| `db/schema.rb` | Empty (`ActiveRecord::Schema[8.1]`, version `0`) |
| App migrations | None |
| `db/cache_schema.rb` | Solid Cache |
| `db/queue_schema.rb` | Solid Queue |
| `db/cable_schema.rb` | Solid Cable |
| Seeds | No-op |

Implication: PostgreSQL is required for boot/dev Compose, but the product does not persist user or visualization state.

---

## Testing inventory

### Frontend (Vitest)

| File | Focus |
|------|-------|
| `audio_engine_test.js` | Init, loadFile, resume, autoplay, getData |
| `visualizer_controller_test.js` | Connect/disconnect, modes, settings, file load |
| `*_visualizer_test.js` | draw() behavior for each mode |
| `application_test.js` / entrypoints | Bootstrapping smoke |

Baseline run (2026-12-12, host Node):

```text
Test Files  7 passed (7)
Tests       34 passed (34)
Coverage    Statements 100% | Branches 88.46% | Functions 100% | Lines 100%
```

### Backend (Minitest)

| File | Tests |
|------|-------|
| `visualizer_controller_test.rb` | GET `/` success |
| `application_controller_test.rb` | Modern UA allowed; IE11 → 406 |

No model tests, no system/Capybara specs checked in. CI still defines a `system-test` job calling `test:system`.

### CI gaps

- GitHub Actions **does not run Vitest**.
- `bin/ci` runs Rails tests + RuboCop + security, but not `yarn test`.
- `yarn audit` is in `bin/ci` but not in `.github/workflows/ci.yml`.

---

## Security and configuration risks

| Risk | Severity | Notes |
|------|----------|-------|
| Content Security Policy commented out | Medium | `config/initializers/content_security_policy.rb` fully disabled |
| Dev DB password documented in README / Compose | Low–Medium | Expected for local Docker; Phase 2 should clarify env isolation |
| Large audio assets in git | Medium (repo hygiene) | `public/audio/piano_song.mp3` (~12 MB) and duplicate root `Nicolas Jaar - piano song 2.mp3` (~12 MB) tracked |
| Kamal deploy host/registry placeholders | Medium (ops) | `192.168.0.1`, `localhost:5555` — not production-ready |
| Yarn audit (dev transitive) | Low for prod runtime | 44 advisories (6 low / 22 moderate / 16 high) largely via Vitest/vite/undici/postcss tooling — not shipped browser bundles, but should be triaged in Phase 5/7 |
| Blob URL leaks | Low | `AudioEngine#loadFile` uses `URL.createObjectURL` without `revokeObjectURL` |
| AudioContext / media graph not closed on disconnect | Low–Medium | Stimulus disconnect removes p5 + key listener but not AudioContext |
| `.kamal/secrets` present | Review | Confirm no real secrets committed (Phase 7) |
| No authentication | N/A | Single-page public visualizer; acceptable for current scope |

Docker Compose image build failed during this audit (`apt-get` 404 against Debian trixie mirrors for `ruby:3.4.7-slim`). Treat as a Phase 2 blocker for reproducible local Rails/security CLI runs via Compose.

---

## Technical debt inventory

### High impact

1. **Stimulus god-controller** — UI, audio resume, p5 lifecycle, and visualizer registry coupled in one file.
2. **Docker build currently broken** — Compose image build fails on base package install (mirror 404); blocks Makefile-driven Rails tests.
3. **CI does not run frontend tests** — 34 Vitest tests exist but are invisible to PR checks.
4. **Unused `rspec-rails` while documenting/using Minitest** — confusing dual-framework signal.

### Medium impact

5. Dual package lockfiles (`yarn.lock` + `package-lock.json`).
6. Unused gems: `jbuilder`, `image_processing`, likely `rspec-rails`; Cap/Selenium unused until system tests exist.
7. Volume control in the footer has **no Stimulus binding**.
8. Timeline UI is display-only (no seek).
9. Incomplete Turbo lifecycle cleanup for Web Audio resources.
10. Console `log` noise in mode/color change handlers.
11. Empty helpers / unused Solid\* feature surface relative to product needs.
12. Dependabot missing npm/yarn ecosystem.

### Low impact

13. Duplicate large MP3 at repository root vs `public/audio/`.
14. `startUpdateLoop` stub method unused.
15. PWA routes exist but manifest link in layout is commented out.
16. README documents raw Postgres password; Makefile targets are Compose-oriented (`visualizer-start`) rather than the `make setup/dev/test` shape suggested in the roadmap.
17. Vitest peer dependency warning: missing `vite`.

---

## Must-not-regress baseline (functionality)

Preserve these behaviors across later phases:

1. Root page renders for modern browsers; blocks unsupported browsers.
2. Default track `/audio/piano_song.mp3` is available.
3. Play/pause with icon state sync.
4. Progress time labels and timeline width update while playing.
5. Sensitivity, color, particle size, and mode selection affect rendering.
6. File picker and drag-and-drop load local audio and update file name.
7. Modes: particles / bars / circle.
8. Fullscreen and keyboard shortcuts (`Space`, `F`, `1`–`3`).
9. Canvas resize on window resize.
10. Disconnect cleans up p5 instance (extend cleanup in Phase 4 without regressing navigation).

---

## Modernization backlog (prioritized)

Items are mapped to later phases. Phase 1 does not implement them.

### Phase 2 — DX / infrastructure

- [ ] Fix Docker base image / apt reliability for local Compose builds
- [ ] Standardize `make setup`, `make dev`, `make test`, `make lint`, `make build`
- [ ] Remove or reconcile `package-lock.json` vs Yarn
- [ ] Isolate credentials via `.env.example`; stop documenting production-like secrets as the primary path
- [ ] Ensure asset watchers make first paint reliable without manual rebuilds
- [ ] Align Ruby/Node version story for host + container

### Phase 3 — Rails

- [ ] Remove unused gems (`jbuilder`, `image_processing`, unused test gems if still unused)
- [ ] Decide Minitest vs RSpec; remove the unused framework
- [ ] Review Solid\* necessity for a mostly client-side app
- [ ] Confirm schema/migration story remains coherent if models are added

### Phase 4 — Visualization architecture

- [ ] Split audio input vs analysis vs rendering
- [ ] Introduce visualizer registry
- [ ] Lifecycle: close AudioContext, revoke blob URLs, Turbo-safe cleanup
- [ ] Wire volume control; optional timeline seek
- [ ] Optional microphone input
- [ ] Reduce controller responsibilities to interface concerns

### Phase 5 — Testing / quality

- [ ] Add Vitest to CI and `bin/ci`
- [ ] Add Capybara workflows for core happy path (or remove empty system-test job)
- [ ] Frontend linting if desired
- [ ] Triage yarn audit findings (especially tooling transitive deps)
- [ ] Coverage gates for critical audio math / controllers

### Phase 6 — UI/UX

- [ ] Cohesive design system; immersive canvas-first layout
- [ ] Better empty/error/loading states for audio permissions and decode failures
- [ ] Mobile/tablet control layout
- [ ] Accessibility (keyboard already partial; improve labeling/focus)

### Phase 7 — CI/CD

- [ ] Run JS tests + audits in GitHub Actions
- [ ] Validate production asset compile and Docker build in CI
- [ ] Real Kamal hosts, registry, secrets, health checks
- [ ] Dependabot for npm/yarn

### Phase 8 — Docs / hardening

- [ ] Rewrite README around Makefile + env docs
- [ ] Expand `documentation/` with development, testing, deployment, audio-engine, visualizers
- [ ] Remove obsolete samples / duplicate assets
- [ ] Final regression against must-not-regress list

---

## Baseline verification

### Commands run during Phase 1

| Check | Result |
|-------|--------|
| `yarn test` | **PASS** — 7 files, 34 tests |
| `yarn coverage` | **PASS** — stmts/lines/funcs 100%, branches 88.46% |
| `yarn audit` | **Findings** — 44 vulns (6 low / 22 moderate / 16 high), mostly transitive test tooling |
| `docker compose up --build` | **FAIL** — Debian apt 404 while building `ruby:3.4.7-slim` base packages |
| `bin/rails test` / Brakeman / bundler-audit via Compose | **Blocked** by Docker build failure |
| Host Ruby `3.4.7` | Not preinstalled; `rbenv install 3.4.7` **failed to compile** on macOS 26.7.1/arm64 during audit |

### Environment notes

- Colima was started successfully; Postgres image pulled.
- Application image build did not complete.
- Frontend baseline is green on host Node `v24.21.0` (project declares Node `25.0.0`).

When Docker builds are restored (Phase 2), re-run:

```bash
make visualizer-start
make test-all
make lint
docker compose exec web bin/brakeman --no-pager
docker compose exec web bin/bundler-audit
```

and record results as an addendum to this file.

---

## Phase 1 completion summary

Phase 1 established a factual baseline of the monolith: a thin Rails shell around a browser audio/visualization engine with solid Vitest coverage and thin Rails tests. Major follow-ups are Docker reliability, CI inclusion of JS tests, dependency cleanup (especially unused RSpec), and modularizing the Stimulus/audio/p5 boundary in Phase 4—without abandoning Rails/Hotwire/p5.
