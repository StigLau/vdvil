---
name: vdvil-timing-and-renderers
description: Use when modifying v1 (OldRenderer/AbstractRenderer, 44100 Hz samples) or v2 (Conductor/ResolutionTimer/BeatTimeConverter, beats) renderers, adding a new renderer, or debugging BPM/sample timing and playback state.
---

# vdvil Timing & Renderers

## When to Use
- Writing or modifying any renderer (`renderer`, `renderer-v2`, `audio-renderer`, `image-renderer`, `lyric-renderer`).
- Debugging beat drift, cropped durations, early/late cues, or playback hang/stop issues.
- Working with `Instruction`, `OldRenderer`, `AbstractRenderer`, `Instructions`, `TimeSourceRenderer`, `InstructionPlayer`, `Conductor`, `ResolutionTimer`, `BeatTimeConverter`, `CompositionAdapter`, or `BackStage.filterByTime()`.

## Core Rules / Invariants
- **Two distinct timing models exist side by side:**
  - **v1 (`renderer` module):** `OldRenderer` coordinates `AbstractRenderer` instances using **sample units** at `Instruction.RESOLUTION = 44100` Hz. `InstructionPlayer` wraps `OldRenderer`.
  - **v2 (`renderer-v2` module):** `Conductor` + `ResolutionTimer` + `BeatTimeConverter` schedule instructions in **beats**. Convert v1 `MultimediaPart[]` into v2 `Instruction[]` via `CompositionAdapter.cacheAndconvert(store, parts)`.
- **Checklist for adding a new renderer (v1):**
  1. Extend `AbstractRenderer` (not just `Renderer` — `OldRenderer.addRenderer` ignores non-`AbstractRenderer` instances).
  2. Implement `notify(Instruction, long)`, `isRendering()`, and `stop(Instruction)`.
  3. Return `true` from `requestTimeSource()` only if your renderer actively drives `notifyTime(int)` and `notifyFinished()` on `_renderer`; otherwise `OldRenderer` falls back to `TimeSourceRenderer`.
  4. Use SLF4J (`LoggerFactory.getLogger(...)`), not `System.out`.
  5. Wire it into `VdvilAudioConfig.getRenderers()` (or `VdvilWavConfig` if offline/WAV).

## Known Bugs & Caveats (do not preserve as intended behavior)
The items below are existing defects/quirks in the codebase — be aware of them when debugging, and prefer fixing them with regression tests rather than relying on them:
- **BPM / sample math:**
  - `AudioDescription.asInstruction(Float masterBpm)` adds `bpmCueDifference` to **both** `_start` and `_duration` (`compositionInstruction.start() + bpmCueDifference` and `compositionInstruction.duration() + bpmCueDifference`), lengthening duration when shifting start.
  - `BeatTimeConverter` uses **integer division** in `convertToBeat(long)` (`time * speed / (60 * timer.resolution())`) and `calculateResolution(int)` (`ResolutionTimer.resolution * 60 / speed`), truncating non-integer BPM/interval ratios.
  - `InstructionPlayer.play()` computes `duration = untilStart.durationCalculation() * Instruction.RESOLUTION / 1000` (already flagged with a `TODO` in source).
- **`OldRenderer` & `Instructions`:**
  - `OldRenderer.stop()` clears `played`/`stopped` and unlocks `_instructions`, but does **not** reset `_rendering = false` (only `notifyFinished()` resets it).
  - `Instructions.lock()` returns `null` if already locked — callers like `OldRenderer.appendInstructions()` iterate the return value without a null check.
- **`TimeSourceRenderer` threading:** `_thread` is non-`volatile`; `run()` catches `InterruptedException` and only logs at `TRACE` instead of breaking out, relying on `_thread != null` becoming visible across threads.
- **`BackStage.filterByTime()` mutates in place:** when cropping a part that straddles `filter.fromBeat` or `filter.toBeat`, it casts `part.compositionInstruction()` to `MutableCompositionInstruction` and mutates `cueDifference` and `duration` directly on the input object, so re-filtering the same `Composition` compounds the mutations.

## Quick Verification
```bash
# Run unit tests for both v1 and v2 timing/rendering
mvn -pl renderer,renderer-v2 -am test

# Run v2 timing & rendering tests directly (TimingSyncronizationTest in binding-layer is @Tag("IntegrationTest"))
mvn -pl renderer-v2 -am test -Dtest=SimpleRenderingTest,TimingTest -Dsurefire.failIfNoSpecifiedTests=false
```
