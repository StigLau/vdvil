# vdvil

Infrastructure for a DJ-mixing application (live at play.kompo.st). Java 21, Maven multi-module.

## What this project does

Turns a *composition* — a timeline of instructions that point at media (audio, images, lyrics) — into playable/rendered output. Core pieces: a JSON composition format, a cache that downloads and verifies media, and a set of renderers (audio, image, lyric, metronome) driven by a shared instructions/timing model.

See `DeveloperNotebook.md` for architecture notes (Dirigenten, downloaders, renderers, cache).

## Modules

Reactor modules (`pom.xml`):

| Module | Purpose |
|--------|---------|
| `renderer` | Core renderer interfaces + instruction/timing model, metronome |
| `renderer-v2` | Next-generation renderer |
| `audio-renderer` | Audio playback/mixing (JLayer MP3, Wave targets) |
| `image-renderer` | Image rendering (Swing) |
| `lyric-renderer` | Lyric rendering |
| `composition-handler` | Composition IO — JSON (Gson) and XML (XStream) |
| `json-parser` | Gson-based composition parser |
| `simple-cache` | Downloads and checksum-verifies media (S3-hosted test assets) |
| `binding-layer` | Bindings between composition model and renderers |
| `deprecated-utils` | Legacy helpers still used by the reactor |

**Not built** — don't spend time on them: `play-gui` (Scala), `play-gui-webstart-distribution` and `play-per-view` (all three commented out of the reactor), plus everything under `deprecated/` (not listed in the reactor at all).

## Build and test

```bash
mvn clean verify -P ex-integration   # what CI runs (excludes @Tag("IntegrationTest"))
mvn test                             # fast feedback
mvn -pl audio-renderer -am test      # single module + deps
mvn -q test -Dtest=CompositionJsonParserTest -Dsurefire.failIfNoSpecifiedTests=false  # single unit test (StoreTest is @Tag("IntegrationTest"))
```

Notes:
- Requires JDK 21+ (`maven.compiler.release=21`). CI matrix: JDK 21 and 25.
- Some tests in `simple-cache` / renderers fetch audio from `https://s3.amazonaws.com/dvl-test-music/...` — network needed.
- Debug logging: `-Dorg.slf4j.simpleLogger.defaultLogLevel=debug`.
- Dependency versions are declared only in the root `pom.xml`: shared libraries (xstream, gson) and internal modules in `<dependencyManagement>`, slf4j and junit (Jupiter) in the root `<dependencies>` block inherited by all modules. Bump versions there, not in module poms — sole exception is `jlayer` 1.0.1, pinned in `audio-renderer/pom.xml`.
- Tests use JUnit Jupiter (`@Test`, `@Tag`). Both the default config and the `ex-integration` profile exclude `IntegrationTest`-tagged tests (they need external audio assets). `@Tag("Deprecated")` tests still run.

## Conventions

- Java 21; no need for `--release`/source/target in module poms.
- Logging via SLF4J (`LoggerFactory.getLogger(...)`), not `System.out`.
- Keep `mvn -B clean test` green before pushing.
- Commits: short imperative subject; branch names `fix/…`, `feat/…`, `security/…`, `chore/…`.
- Workflow: branch → changes → commit → push → PR to `master`. Force-push is blocked by repo ruleset on existing branches; add commits instead of rewriting.
- Never commit `.idea/`, `.DS_Store`, `target/`, or downloaded media.

## Skills

Skills are markdown instruction files agents load before a matching task.

- **Project-local skills** live canonically in `.agents/skills/<name>/SKILL.md` (with `.claude/skills -> ../.agents/skills` symlink for Claude Code auto-discovery; on Windows with `core.symlinks=false`, read `.agents/skills/` directly). Read the matching skill before doing work in that area:

| Skill | Use when working on |
|-------|---------------------|
| `vdvil-maven-and-deps` | `pom.xml`, dependency bumps, `jlayer`, `json-parser`/`deprecated-utils`, Surefire tags |
| `vdvil-parser-and-xstream` | `ParseFacade`, `MultimediaParser`, Gson vs XStream, XML allowlists, `dvlref` |
| `vdvil-timing-and-renderers` | `OldRenderer` (v1) vs `Conductor` (v2), BPM/sample math, adding a renderer |
| `vdvil-store-and-cache` | `Store.get()`, `SimpleCacheImpl`, MD5 retry, `FileRepresentation.NULL`, `BackStage.cache()` |
| `vdvil-testing-and-binding` | `binding-layer`, `BackStage`, `VdvilWavConfig`/`VdvilAudioConfig`, JUnit tags, SLF4J |

- Some agent environments provide shared skills outside the repo; check your own skill directory. In particular, look for a `pragmatic-scripting` skill before writing helper scripts, CI steps, Makefile targets or QC glue: ship the smallest thing that catches the observed failure and don't build a framework.

## CI

- `.github/workflows/build-and-test.yml` — `mvn clean verify -P ex-integration` on JDK 21 and 25, on PRs to `master` and pushes to `master`.
- `.github/workflows/release.yml` — cuts and publishes a release on every PR merged to `master`.
- `.github/dependabot.yml` — weekly grouped Maven updates at repo root (excluding `deprecated/`, `play-gui*`, `play-per-view` — not built) and monthly `github-actions` updates.

## Notes for reviewers / agents

- `xstream` is used for XML composition parsing; it is security-sensitive — keep it at the patched version in root `dependencyManagement` and prefer Gson for new code.
- Don't upgrade `jlayer` (1.0.1, unmaintained since 2008) without replacing its usage.
- Ignore untracked `docs/` analysis artifacts unless the task says otherwise.
