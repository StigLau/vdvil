## Project overview

vdvil is the infrastructure for a DJ-mixing application: it parses *compositions* (timelines of instructions referencing audio/image/lyric media), caches the media, and renders/plays the result. Java 21, Maven multi-module build, version `0.23.x`.

Key components: `renderer` (core instruction/timing model), `renderer-v2`, `audio-renderer` (JLayer MP3 + WAV targets), `image-renderer`, `lyric-renderer`, `composition-handler` (JSON via Gson, XML via XStream), `json-parser`, `simple-cache` (downloads + checksum verification), `binding-layer`, `deprecated-utils`.

Not part of the reactor — do not modify unless asked: `deprecated/`, `play-gui`, `play-gui-webstart-distribution`, `play-per-view`.

See `DeveloperNotebook.md` for architecture notes and `AGENTS.md` for the full project guide.

## Build and test

```bash
mvn clean verify -P ex-integration   # CI command (excludes IntegrationTest and Deprecated tags)
mvn test                             # fast local run
mvn -pl <module> -am test            # one module plus dependencies
```

- Requires JDK 21+ (`maven.compiler.release=21`); CI runs JDK 21 and 25.
- Some tests download audio from `https://s3.amazonaws.com/dvl-test-music/...`.
- Debug logging: `-Dorg.slf4j.simpleLogger.defaultLogLevel=debug`.

## Conventions

- Dependency versions are declared only in the root `pom.xml` (`<dependencyManagement>` for xstream/gson and internal modules, root `<dependencies>` for slf4j/junit). Don't pin versions in module poms — sole exception: `jlayer` 1.0.1 in `audio-renderer/pom.xml`.
- Tests use JUnit Jupiter (`@Test`, `@Tag`); most test classes end in `Test`.
- Logging uses SLF4J, not `System.out`.
- Keep `mvn -B clean test` green; branch from `master` and open a PR (never push to `master`, force-push is blocked).
- Never commit `.idea/`, `.DS_Store`, `target/`, or downloaded media.
- `xstream` is security-sensitive (XML deserialization) — keep the patched version from root `dependencyManagement`; prefer Gson for new code.

## Skills

Skills are markdown instruction sets to read before matching work. Project skills live in `.agents/skills/<name>/SKILL.md` — read the matching one first. If your environment provides a shared `pragmatic-scripting` skill, use it before writing helper scripts, CI steps or Makefile targets: keep automation minimal and driven by observed failures.
