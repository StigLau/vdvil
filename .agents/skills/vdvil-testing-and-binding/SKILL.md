---
name: vdvil-testing-and-binding
description: Use when writing JUnit Jupiter tests, wiring BackStage/VdvilAudioConfig/VdvilWavConfig in binding-layer, running deterministic offline WAV tests, or checking SLF4J logging compliance.
---

# vdvil Testing & Binding Layer

## When to Use
- Writing or categorizing JUnit Jupiter tests (`@Tag("IntegrationTest")` vs unit tests).
- Wiring parsers and renderers through `binding-layer` (`BackStage`, `VdvilAudioConfig`, `VdvilWavConfig`).
- Running deterministic offline/WAV render checks instead of live audio playback.
- Reviewing logging conventions across modules.

## Core Rules / Invariants
- **`binding-layer` is the composition root:**
  - `VdvilAudioConfig` wires live playback (`ImageRenderer`, `LyricRenderer`, `AudioRenderer(new AudioPlaybackTarget())`) and all 6 parsers.
  - `VdvilWavConfig` wires deterministic temp-file output (`AudioRenderer(new WaveFileTarget(resultingFile))`, `deleteOnExit()`) and exposes `checksum()` (`MD5.md5Hex`) for asserting rendered WAV output. It registers the 4 composition/audio parsers (no image parsers).
  - `BackStage` orchestrates `prepare(...)` -> `addComposition(...)` -> `filterByTime(...)` -> `cache(...)` -> `player.appendInstructions(...)`.
- **JUnit Jupiter tag conventions:**
  - Tag tests with `@Tag("IntegrationTest")` if they fetch media from `https://s3.amazonaws.com/dvl-test-music/...`, require network access, or open audio hardware / GUI devices.
  - For Surefire exclusion rules (`IntegrationTest` excluded everywhere; `@Tag("Deprecated")` runs everywhere), see `vdvil-maven-and-deps`.
- **Logging standard:** always use SLF4J (`LoggerFactory.getLogger(getClass())`), never `System.out`, `System.err`, or `printStackTrace()`.

## Common Pitfalls
- **Existing stdout / `printStackTrace` violations — do not copy them:**
  - `audio-renderer/src/main/java/no/vdvil/renderer/audio/AudioRendererV2.java` (`System.out.println`)
  - `composition-handler/src/main/java/no/lau/vdvil/parser/json/CompositionSerializedJson.java` (`System.out.println`)
  - `renderer-v2/src/main/java/no/lau/vdvil/timing/RunnableResolutionTimer.java` (`printStackTrace`)
- **Prefer `VdvilWavConfig` over `VdvilAudioConfig` in tests:** `VdvilAudioConfig` creates Swing/audio playback targets that fail or hang in headless CI.
- **Shared `Store.get()` singleton state:** see `vdvil-store-and-cache` — mutating transports or exhausting retries in one test leaks into later tests in the same JVM.
- **Debug logging flag:** pass `-Dorg.slf4j.simpleLogger.defaultLogLevel=debug` to surface swallowed parser failures in `ParseFacade`.

## Quick Verification
```bash
# CI test suite (excludes IntegrationTest, runs unit + Deprecated)
mvn clean verify -P ex-integration

# Single test with debug logging
mvn -q test -Dtest=CompositionJsonParserTest -Dsurefire.failIfNoSpecifiedTests=false -Dorg.slf4j.simpleLogger.defaultLogLevel=debug

# Check for new System.out / printStackTrace violations
grep -rn -E 'System\.out|System\.err|printStackTrace' \
  renderer renderer-v2 audio-renderer image-renderer lyric-renderer \
  composition-handler simple-cache binding-layer deprecated-utils --include='*.java' | grep '/src/main/'
```
