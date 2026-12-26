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

**Not built** (commented out of the reactor — don't spend time on them):
`play-gui` (Scala), `play-gui-webstart-distribution`, `play-per-view`, and everything under `deprecated/`.

## Build and test

```bash
mvn clean verify -P ex-integration   # what CI runs (excludes @IntegrationTest / @Deprecated groups)
mvn test                             # fast feedback
mvn -pl audio-renderer -am test      # single module + deps
mvn -q test -Dtest=StoreTest         # single test
```

Notes:
- Requires JDK 21+ (`maven.compiler.release=21`). CI matrix: JDK 21 and 25.
- Some tests in `simple-cache` / renderers fetch audio from `https://s3.amazonaws.com/dvl-test-music/...` — network needed.
- Debug logging: `-Dorg.slf4j.simpleLogger.defaultLogLevel=debug`.
- Dependencies are versioned in the root `pom.xml` `<dependencyManagement>` (gson, xstream, slf4j, junit). Bump versions there, not in module poms. Tests use JUnit (Jupiter) via `@Test`/`@Nested`/`@Tag`.

## Conventions

- Java 21; no need for `--release`/source/target in module poms.
- Logging via SLF4J (`LoggerFactory.getLogger(...)`), not `System.out`.
- Keep `mvn -B clean test` green before pushing.
- Commits: short imperative subject; branch names `fix/…`, `feat/…`, `security/…`, `chore/…`.
- Workflow: branch → changes → commit → push → PR to `master`. Force-push is blocked by repo ruleset on existing branches; add commits instead of rewriting.
- Never commit `.idea/`, `.DS_Store`, `target/`, or downloaded media.

## Skills

Skills are markdown instruction files agents load before a matching task.

- **Project-local skills** live in `.agents/skills/<name>/SKILL.md` (create when a workflow becomes repeatable). Reference them by path.
- **Shared workspace skills** (Pi / Claude environments) live in `~/.pi/agent/skills/`:
  - `pragmatic-scripting` — read before writing any helper script, CI step, Makefile target, or QC glue. Ship the smallest thing that catches observed failures; don't build a framework.
  - `agent-network` (in `~/.pi/remote/skills/`) — only when the remote-pi peer mesh tools (`list_peers`, `agent_send`) are available.

If a task matches a skill, read its `SKILL.md` first.

## CI

- `.github/workflows/build-and-test.yml` — `mvn clean verify -P ex-integration` on JDK 21 and 25 for PRs to `master`.
- `.github/workflows/release.yml` — release on merge to `master`.
- `.github/dependabot.yml` — weekly grouped Maven updates at repo root; `deprecated/`, `play-gui*`, `play-per-view` are excluded because they are not built.

## Notes for reviewers / agents

- `xstream` is used for XML composition parsing; it is security-sensitive — keep it at the patched version in root `dependencyManagement` and prefer Gson for new code.
- Don't upgrade `jlayer` (1.0.1, unmaintained since 2008) without replacing its usage.
- Ignore untracked `docs/` analysis artifacts unless the task says otherwise.
