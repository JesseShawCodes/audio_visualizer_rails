# Phase 4 — Frontend and Visualization Architecture

**Status:** Not started  
**Branch (planned):** `2026-modernization-phase-4`

## Objective

Make the visualization engine modular and extensible while preserving must-not-regress behaviors from Phase 1.

## Target layers

1. **Audio input** — file, optional microphone, AudioContext ownership  
2. **Audio analysis** — FFT / frequency (and optionally waveform) data  
3. **Visualization** — p5 rendering + preset registry  
4. **Interface** — Stimulus controls and playback UI only  

## Inputs from Phase 1

- Visualizer classes already exist; registry is inline in Stimulus.
- `VisualizerController` still owns p5 draw loop and sensitivity scaling.
- No microphone; blob URLs not revoked; AudioContext not closed on disconnect.
- Volume slider unbound; timeline not seekable.

## Planned tasks

- Separate audio input from analysis.
- Isolate visualization rendering from application state.
- Introduce a visualizer registry.
- Standardize visualization configuration.
- Consistent AudioContext lifecycle and Turbo cleanup.
- Handle file/decode/permission errors.
- Prevent unnecessary canvas recreation; keep resize correct.
- Wire volume (and optionally seek) controls.

## Acceptance criteria (draft)

- [ ] New visualizer can be added without editing core audio engine
- [ ] Stimulus controller no longer contains rendering math
- [ ] Disconnect/navigation cleans up audio + canvas resources
- [ ] Phase 1 must-not-regress checklist still passes
