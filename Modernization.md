Audio Visualizer Rails — Modernization Roadmap

> **Living docs:** Phase tracking and audit deliverables are maintained under [`documentation/`](./documentation/modernization-roadmap.md). Phase 1 audit: [`documentation/modernization/phase-1-audit.md`](./documentation/modernization/phase-1-audit.md).

I’d approach this as a phased modernization project rather than a complete rewrite.

The goal would be to turn Audio Visualizer Rails into a modern, maintainable Rails application while preserving its original purpose: creating interesting visual experiences from audio.

I took an initial look at your GitHub repository⁠￼.

A few things stand out immediately:

* It’s already containerized with Docker Compose.
* It uses PostgreSQL.
* It has a Rails application with a modern asset pipeline configuration (Propshaft).
* It includes a JavaScript build process for application assets and CSS.
* It has Vitest configured, which gives us an opportunity to establish frontend testing alongside Rails tests.
* It includes Kamal deployment infrastructure.

That’s a reasonable starting point. I wouldn’t throw away that infrastructure just to make the application look newer.

I’d organize the work into eight phases, with each phase producing a meaningful, independently reviewable improvement.

1. Current architecture and starting point

Based on the repository’s configuration, here’s the initial technical inventory.

Area	Current implementation
Backend	Ruby on Rails 8.1.3
Database	PostgreSQL
Application server	Puma
Frontend framework	Hotwire (Turbo + Stimulus)
Visualization	p5.js 1.11
CSS	Tailwind CSS 4
JavaScript bundler	esbuild
Asset pipeline	Propshaft
Backend testing	RSpec 7
Frontend testing	Vitest
Code quality	RuboCop
Security	Brakeman, Bundler Audit
Containerization	Docker Compose
Deployment	Kamal
Background processing	Solid Queue
Caching	Solid Cache

Sources: Gemfile⁠￼, package.json⁠￼.

My architectural recommendation

I’d keep this as a Rails monolith.

I don’t see a compelling reason to introduce React, Next.js, or a separate API backend simply for modernization.

The existing combination is quite appropriate:

* Rails handles application state, persistence, and server-rendered pages.
* Stimulus handles interactive controls.
* p5.js handles the actual audio visualization.
* Turbo handles navigation and page interactions.
* PostgreSQL stores application data.

One important architectural boundary I’d establish is separating the visualization engine from the Rails interface.

For example:

app/
├── controllers/
├── models/
├── views/
├── javascript/
│   ├── application.js
│   ├── controllers/
│   │   ├── audio_controller.js
│   │   └── visualizer_controller.js
│   └── visualizer/
│       ├── audio_engine.js
│       ├── audio_analyzer.js
│       ├── visualizer_engine.js
│       └── visualizers/
│           ├── waveform.js
│           ├── spectrum.js
│           └── particles.js
└── assets/

This is a proposed structure, not a claim about your current implementation.

The idea is to avoid putting audio processing, visualization rendering, and DOM interactions into one large Stimulus controller.

2. The eight modernization phases

Modernization at a glance

* Phase 1 — Baseline and application audit
    Understand the existing application, dependencies, architecture, and functionality.
    Foundation
* Phase 2 — Developer experience and infrastructure
    Standardize Docker, environment configuration, scripts, and local development.
* Phase 3 — Rails and Ruby modernization
    Review Rails conventions, dependencies, application structure, and database design.
* Phase 4 — Frontend and visualization architecture
    Modernize JavaScript organization, audio processing, and p5.js integration.
    Core application
* Phase 5 — Testing and code quality
    Establish meaningful backend, frontend, and browser-level coverage.
* Phase 6 — UI/UX modernization
    Improve the application’s interface, responsiveness, and overall experience.
* Phase 7 — CI/CD and deployment
    Automate verification, security checks, and production deployment.
* Phase 8 — Documentation and final hardening
    Finalize technical documentation and establish a sustainable maintenance process.
    Release readiness

Phase 1 — Baseline and application audit

Objective: Understand what we have before changing anything.

Tasks:

* Document the current application architecture.
* Identify all Rails models, controllers, views, and routes.
* Inventory JavaScript controllers and p5.js implementation.
* Review Gemfile and package.json dependencies.
* Identify outdated, unused, or redundant dependencies.
* Review database schema and migrations.
* Review existing RSpec and Vitest coverage.
* Identify security vulnerabilities and configuration risks.
* Establish baseline application functionality.

Deliverables:

* Architecture overview.
* Dependency inventory.
* Technical debt inventory.
* Modernization backlog.
* Baseline test results.

An important part of this phase is identifying which functionality must not regress. We should have a clear understanding of how audio gets into the application, how it’s processed, and how visualizations are generated.

Phase 2 — Developer experience and infrastructure

Objective: Make the application easy to develop, test, and maintain.

Tasks:

* Review Dockerfile and Docker Compose configuration.
* Standardize Ruby, Node, and package manager versions.
* Review development versus production environment variables.
* Ensure database initialization works reliably.
* Standardize Rails and JavaScript commands through Makefile.
* Review asset compilation and development watch processes.
* Ensure application startup doesn’t depend on manually rebuilding assets.
* Document setup and troubleshooting.

Potential improvements:

I’d like to see a developer workflow where these commands are predictable:

make setup
make dev
make test
make lint
make build

The exact commands would be determined by the existing Makefile.

One thing I’d specifically revisit is the development database configuration. The README currently documents PostgreSQL credentials directly. We should make sure development credentials are clearly isolated and production secrets are managed separately.

Phase 3 — Rails and Ruby modernization

Objective: Establish a clean, maintainable Rails foundation.

You’re already on Rails 8.1.3, so this shouldn’t be a major framework migration.

Tasks:

* Review Rails application configuration.
* Review model responsibilities and associations.
* Review controller responsibilities.
* Remove unused dependencies.
* Review database indexes and constraints.
* Review migration consistency.
* Establish consistent validation and error-handling patterns.
* Review Active Job and Solid Queue configuration.
* Review caching strategy.
* Audit authentication and authorization if applicable.

I’d avoid introducing service objects everywhere just for architectural fashion.

Instead, I’d focus on clear responsibilities and extract complex operations only where they genuinely improve maintainability.

Phase 4 — Frontend and audio visualization architecture

Objective: Make the visualization engine modular and extensible.

This is arguably the most important application-specific phase.

I’d like to establish three distinct layers:

Audio input layer

File input · Microphone input · AudioContext

Audio analysis layer

Web Audio API · FFT · Frequency data · Waveform data

Visualization layer

p5.js · Rendering · Animation · Visual presets

Interface layer

Stimulus · Controls · Playback · Configuration

Potential implementation tasks:

* Separate audio input from audio analysis.
* Isolate visualization rendering from application state.
* Create reusable visualization components.
* Standardize visualization configuration.
* Introduce consistent lifecycle management for AudioContext.
* Handle microphone permissions and audio file errors.
* Ensure animations respond correctly to resizing.
* Prevent unnecessary canvas recreation.
* Ensure cleanup when navigating with Turbo.
* Optimize rendering performance.

I’d also consider a visualization registry so new visualizers can be introduced without modifying the central audio engine.

For example:

const visualizers = {
  waveform: WaveformVisualizer,
  spectrum: SpectrumVisualizer,
  particles: ParticleVisualizer
};

This creates a foundation for expanding the application without accumulating complexity.

Phase 5 — Testing and code quality

Objective: Make changes safer and prevent regressions.

You already have a good foundation with RSpec, Vitest, Capybara, and Selenium.

I’d build on that rather than replace the testing stack.

Tasks:

* Review existing RSpec configuration.
* Establish model and controller/request test coverage.
* Add tests for audio analysis utilities.
* Add tests for visualization calculations.
* Test Stimulus controller lifecycle behavior.
* Add browser-level tests for core user workflows.
* Configure coverage reporting.
* Establish RuboCop enforcement.
* Configure Brakeman and Bundler Audit.
* Add frontend linting if not already configured.

Suggested testing priorities:

Component	Testing approach
Rails models	RSpec
Controllers/requests	RSpec
Audio analysis	Vitest
Visualization calculations	Vitest
Stimulus controllers	Vitest + jsdom
Full application workflows	Capybara + Selenium

I would prioritize tests around the audio engine because that’s where regressions could be particularly difficult to identify through ordinary Rails tests.

Phase 6 — UI/UX modernization

Objective: Give the application a cohesive, modern interface.

I’d treat this as a product-design exercise rather than simply upgrading CSS.

Potential improvements:

* Establish a consistent design system.
* Improve typography and spacing.
* Create a more intuitive audio input experience.
* Introduce visualization selection controls.
* Add color and appearance customization.
* Improve mobile and tablet layouts.
* Improve loading, error, and empty states.
* Add keyboard accessibility.
* Ensure visualizations resize correctly.

Visualization workspace

Immersive, canvas-focused experience.

Control interface

Clean playback and visualization controls.

My preference would be a dark, minimalist interface with the visualization taking center stage.

I wouldn’t overcomplicate it with dashboards, excessive navigation, or unnecessary application features.

Phase 7 — CI/CD and deployment

Objective: Establish a reliable path from development to production.

Tasks:

* Review existing GitHub Actions workflows.
* Configure automated Rails tests.
* Configure automated Vitest tests.
* Run RuboCop and security checks in CI.
* Verify production asset compilation.
* Validate Docker production builds.
* Review Kamal configuration.
* Configure production environment variables and secrets.
* Verify database migration and rollback procedures.
* Establish deployment health checks.

I’d establish a pipeline resembling:

Pull Request
    |
    v
Dependency Installation
    |
    v
Rails Tests
    |
    v
JavaScript Tests
    |
    v
Linting + Security
    |
    v
Production Build
    |
    v
Merge to Main
    |
    v
Production Deployment

I’d retain Kamal unless the deployment audit identifies a compelling reason to change it.

Phase 8 — Documentation and final hardening

Objective: Make the application understandable and maintainable long-term.

Tasks:

* Rewrite the README.
* Document architecture and major components.
* Document audio processing and visualization lifecycle.
* Document environment variables.
* Document local development.
* Document testing procedures.
* Document deployment and rollback procedures.
* Remove obsolete configuration and unused code.
* Review security and accessibility findings.
* Perform a final regression test.

Suggested documentation structure:

documentation/
├── architecture.md
├── development.md
├── testing.md
├── deployment.md
├── audio-engine.md
├── visualizers.md
└── troubleshooting.md

3. Recommended implementation order

I’d use a six-week implementation schedule, assuming approximately 5–8 hours of development per week.

This is a planning estimate, not a commitment to finish everything within six weeks.

Week	Focus	Phases
1	Application audit and baseline	1
2	Infrastructure and Rails cleanup	2–3
3	Visualization architecture	4
4	Testing and code quality	5
5	UI/UX improvements	6
6	CI/CD and documentation	7–8

Some phases will overlap. For example, I’d introduce tests as we refactor the visualization engine rather than waiting until all architectural work is finished.

4. How I’d organize the Git workflow

I’d mirror the phased approach you’ve been using with your other modernization work.

Use a dedicated branch for each phase:

main
  |
  ├── 2026-modernization-phase-1
  ├── 2026-modernization-phase-2
  ├── 2026-modernization-phase-3
  ├── 2026-modernization-phase-4
  ├── 2026-modernization-phase-5
  ├── 2026-modernization-phase-6
  ├── 2026-modernization-phase-7
  └── 2026-modernization-phase-8

Each phase should have:

* A defined scope.
* A list of implementation tasks.
* Clear acceptance criteria.
* Tests and verification.
* A completion summary.
* A pull request or merge into the next development baseline.

I’d also maintain a documentation/modernization-roadmap.md file so the project has a persistent record of its modernization objectives.

5. What I would prioritize — and what I wouldn’t

There are a few decisions I’d make deliberately.

Priority	Recommendation
High	Modularize audio and visualization logic
High	Establish reliable automated testing
High	Improve developer onboarding
High	Establish reliable CI/CD
Medium	Improve UI/UX
Medium	Review caching and background processing
Low	Introduce a separate frontend framework
Low	Introduce microservices
Low	Replace the existing deployment infrastructure

One thing worth emphasizing: don’t modernize technology just for the sake of modernizing technology.

Rails 8, Hotwire, Stimulus, Tailwind, and p5.js are already a perfectly reasonable combination. The biggest opportunity is improving the architecture, testing, and maintainability around them.

6. First milestone: a proper technical audit

Before I would start Phase 1 implementation, I’d want to inspect the actual application code more deeply.

My initial GitHub review confirms the framework and tooling, but doesn’t yet establish the precise state of your audio engine, models, controllers, existing visualizers, or test coverage.

I’d want to answer these questions:

* What audio input methods are currently supported?
* How many visualization modes exist?
* Is p5.js handling audio analysis, rendering, or both?
* How are visualization settings stored?
* Are there existing architectural bottlenecks?
* What does the current test suite actually cover?
* Are there unused dependencies or legacy implementation patterns?

Proposed modernization project structure

A potential repository organization for tracking the effort.

documentation/
├── modernization-roadmap.md
├── architecture.md
├── modernization/
│   ├── phase-1-audit.md
│   ├── phase-2-infrastructure.md
│   ├── phase-3-rails.md
│   ├── phase-4-visualization.md
│   ├── phase-5-testing.md
│   ├── phase-6-ui-ux.md
│   ├── phase-7-cicd.md
│   └── phase-8-documentation.md
└── ...

Recommended starting point

Complete Phase 1 before making architectural changes.

My recommendation for the next step: Upload a ZIP of the repository (excluding .git, node_modules, and other generated dependencies). I can then perform a proper code-level audit and turn this roadmap into a concrete Phase 1 implementation plan, including specific files to modify, dependencies to address, and prioritized GitHub issues.

That will let us modernize the actual application rather than simply modernize its technology stack.
