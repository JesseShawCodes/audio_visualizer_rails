# Architecture Overview

**Application:** Visualizer (Audio Visualizer Rails)  
**Audit date:** 2026-12-12  
**Branch baseline:** `2026-modernization-phase-1`  
**Stack stance:** Keep as a Rails monolith with Hotwire + p5.js. Do not introduce a separate frontend framework unless requirements change substantially.

## Purpose

Create real-time visual experiences from audio. The Rails app serves a single-page visualizer workspace; almost all product behavior lives in the browser (Web Audio API + p5.js), coordinated by a Stimulus controller.

## High-level architecture

```text
Browser
├── Rails-rendered HTML (Visualizer#index)
├── Stimulus VisualizerController  (UI, playback, settings, lifecycle)
├── AudioEngine                    (AudioContext, analyser, file/media element)
├── p5.js sketch                   (canvas setup/draw/resize)
└── Visualizer modules             (particles | bars | circle)

Rails server
├── VisualizerController#index     (empty action; serves the page)
├── Propshaft + esbuild/Tailwind builds
├── PostgreSQL                     (provisioned; no app tables yet)
└── Solid Cache / Queue / Cable    (configured for production; unused by features)
```

## Request and runtime flow

1. User hits `/` → `VisualizerController#index` renders `app/views/visualizer/index.html.erb`.
2. Layout loads bundled `application.js` / `application.css`.
3. Stimulus connects `data-controller="visualizer"`.
4. `AudioEngine` creates `AudioContext` + `<audio>` element + FFT analyser (`fftSize = 256`).
5. Default track is set to `/audio/piano_song.mp3`.
6. p5 sketch draws each frame using analyser frequency data and the selected visualizer.
7. User can load a local audio file (file input or drag-and-drop), change mode/color/sensitivity/particle size, play/pause, and enter fullscreen.

## Rails layer inventory

| Area | Status |
|------|--------|
| Models | Only `ApplicationRecord`. No domain models. |
| Controllers | `ApplicationController`, `VisualizerController` |
| Views | `visualizer/index`, layouts, PWA stubs |
| Helpers | Empty `ApplicationHelper`, `VisualizerHelper` |
| Jobs / mailers | Scaffold only |
| Routes | `root`, health (`/up`), PWA routes |
| DB schema | Empty app schema (`version: 0`). Solid Queue/Cache/Cable schemas present as separate files |
| Auth | None |

### Routes

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/` | Visualizer workspace |
| GET | `/up` | Health check |
| GET | `/manifest` | PWA manifest |
| GET | `/service-worker` | PWA service worker |

### Controllers

- `ApplicationController` — enables `allow_browser versions: :modern`.
- `VisualizerController#index` — no server-side logic.

## Frontend layer inventory

```text
app/javascript/
├── application.js                 # Turbo + Stimulus entry
├── controllers/
│   ├── application.js             # Stimulus Application.start()
│   ├── index.js                   # registers visualizer controller
│   └── visualizer_controller.js   # UI + orchestration (~220 lines)
├── audio/
│   └── audio_engine.js            # Web Audio wrapper
└── visualizers/
    ├── particle_visualizer.js
    ├── bars_visualizer.js
    └── circle_visualizer.js
```

### Audio input

| Method | Supported today |
|--------|-----------------|
| Default hosted MP3 | Yes (`public/audio/piano_song.mp3`) |
| Local file upload | Yes (file input) |
| Drag-and-drop file | Yes (on canvas section) |
| Microphone | No |

### Audio analysis

- Web Audio API `AnalyserNode` with `getByteFrequencyData`.
- No separate waveform/`getByteTimeDomainData` path.
- Sensitivity is applied in the Stimulus draw loop by scaling frequency bins.

### Visualization modes

| Mode key | Class | Notes |
|----------|-------|-------|
| `particles` | `ParticleVisualizer` | Ambient particles + central pulse; honors `particleSize` |
| `bars` | `BarsVisualizer` | Frequency bars from bottom |
| `circle` | `CircleVisualizer` | Radial shape + spokes |

Registry today is an inline object inside `VisualizerController#initP5`. Keyboard shortcuts: `1` / `2` / `3` switch modes; `Space` play/pause; `F` fullscreen.

### Settings storage

All settings are in-memory on the Stimulus controller (`sensitivity`, `mode`, `isPlaying`, `baseColor`, `particleSize`). Nothing is persisted server-side or in `localStorage`.

## Data and infrastructure

| Concern | Implementation |
|---------|----------------|
| Database | PostgreSQL 16 (Compose). App DB has no tables. |
| Cache / jobs / cable | Solid\* gems + schema files; no feature usage |
| Assets | Propshaft; JS via esbuild; CSS via Tailwind 4 CLI |
| Containers | Docker Compose: `web`, `js`, `css`, `db` |
| Deploy | Kamal (`config/deploy.yml`) placeholder host/registry |
| CI | GitHub Actions: Brakeman, bundler-audit, RuboCop, Rails tests, system tests |

## Architectural boundary (current vs. target)

**Current:** Stimulus controller owns audio lifecycle, p5 lifecycle, settings, playback UI, and visualizer selection. Visualizer classes are already extracted for rendering.

**Target (Phase 4):** Keep Stimulus as the interface layer only; isolate audio input, analysis, and a visualizer registry so new modes do not require editing the controller’s draw loop.

## Must-not-regress functionality

These behaviors define the product baseline for later phases:

1. Page loads and modern browsers can open the visualizer; legacy browsers receive 406.
2. Default audio source loads from `/audio/piano_song.mp3`.
3. Play/pause works and updates the play icon.
4. Timeline progress and duration labels update during playback.
5. Sensitivity slider affects visualization intensity.
6. Visual mode select switches among particles, bars, and circle.
7. Color picker updates visualization color.
8. Particle size slider affects particle visualizer.
9. Local audio load via file picker and drag-and-drop.
10. Fullscreen toggle and keyboard shortcuts (`Space`, `F`, `1`–`3`).
11. Canvas resizes with the window.
12. Stimulus disconnect removes the p5 instance and keydown listener.
