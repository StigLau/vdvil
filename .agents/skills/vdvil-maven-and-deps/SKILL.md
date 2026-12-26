---
name: vdvil-maven-and-deps
description: Maven reactor layout, centralized version management in root pom.xml, jlayer exception, json-parser/deprecated-utils quirks, unbuilt modules, and Surefire @Tag("IntegrationTest") vs @Tag("Deprecated") execution rules.
tags: [maven, pom, dependencies, surefire, reactor, jlayer]
status: production-ready
---

# vdvil Maven & Dependencies

## When to Use
- Adding, bumping, or auditing dependencies or Maven plugins.
- Adding a module, moving classes between modules, or investigating why a module is skipped.
- Running or debugging `mvn test` / `mvn verify` / CI builds (`.github/workflows/build-and-test.yml`).

## Core Rules / Invariants
- **Centralize versions in root `pom.xml` only:**
  - Shared libraries (`com.thoughtworks.xstream:xstream` `1.4.21`, `com.google.code.gson:gson` `2.15.0`) and all internal reactor modules live in root `<dependencyManagement>`.
  - `org.slf4j:slf4j-api`, `org.slf4j:slf4j-simple` (`provided`), and `org.junit.jupiter:junit-jupiter` (`test`) live in root `<dependencies>` and are inherited by every module.
  - Module `pom.xml` files omit `<version>` for managed dependencies and omit compiler source/target (`<maven.compiler.release>21</maven.compiler.release>` is set at root).
- **Sole version-pinning exception:** `javazoom:jlayer:1.0.1` is pinned in `audio-renderer/pom.xml`. Do **not** upgrade or remove it without replacing its usage (unmaintained since 2008).
- **XStream is security-sensitive:** keep `com.thoughtworks.xstream:xstream` at the patched version in root `<dependencyManagement>` and never downgrade it.
- **Active reactor modules (10):** `renderer`, `renderer-v2`, `composition-handler`, `audio-renderer`, `lyric-renderer`, `image-renderer`, `simple-cache`, `json-parser`, `binding-layer`, `deprecated-utils`.
- **Unbuilt modules — do not spend time on them:**
  - Commented out of root `<modules>`: `play-gui`, `play-gui-webstart-distribution`, `play-per-view`.
  - Not in the reactor at all: everything under `deprecated/`.

## Common Pitfalls
- **`json-parser` directory vs artifactId:** the directory is `json-parser/`, its `<artifactId>` is `json-renderer`, and it contains **zero Java sources** (only `pom.xml`). JSON parsers actually live in `composition-handler` (`CompositionJsonParser`) and `audio-renderer` (`AudioJsonParser`).
- **`deprecated-utils` is still active:** despite the name, it is in the reactor and provides `no.vdvil.renderer.audio.AudioXMLParser`, which `binding-layer` (`VdvilAudioConfig`, `VdvilWavConfig`) still registers.
- **Surefire `@Tag` override behavior:**
  - Default `maven-surefire-plugin` config in root `pom.xml` sets `<excludedGroups>Deprecated</excludedGroups>`.
  - The `ex-integration` profile **replaces** that configuration with `<excludedGroups>IntegrationTest</excludedGroups>` — it does **not** merge the two lists.
  - Therefore `mvn clean verify -P ex-integration` (CI) **runs** `@Tag("Deprecated")` tests (currently `CompositionTest`) and **skips** `@Tag("IntegrationTest")` tests.
  - Plain `mvn clean test` runs `@Tag("IntegrationTest")` (requires network/audio hardware) and skips `@Tag("Deprecated")`.
- **Dependency bumps belong in root `pom.xml`:** adding `<version>` in a child pom silently drifts from Dependabot's root-level updates.

## Quick Verification
```bash
# Exact CI command (JDK 21 & 25): skips IntegrationTest, runs Deprecated
mvn clean verify -P ex-integration

# Fast feedback on a single module + reactor dependencies
mvn -pl audio-renderer -am test

# Check that no child pom duplicates managed versions
grep -rn '<version>' */pom.xml | grep -v 'SNAPSHOT' | grep -v '1.0.1'

# Confirm json-parser still has no sources
find json-parser -not -path '*/target/*' -type f
```
