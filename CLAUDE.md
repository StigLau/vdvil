# vdvil — Claude Code instructions

@AGENTS.md

## Claude-specific notes

- Read a skill's `SKILL.md` before matching work; project skills live in `.agents/skills/<name>/SKILL.md`.
- Build/test with `mvn -B clean test`; use `mvn -q test -Dtest=<Class> -Dsurefire.failIfNoSpecifiedTests=false` for a single test class.
- Never push directly to `master` or force-push (repo ruleset blocks deletion/force-push). Branch from `master`, push the branch, open a PR.
- Delegate QC of non-trivial PRs to a second model where available; apply findings selectively and verify `mvn clean test` after.
- Do not touch unbuilt modules (`deprecated/`, `play-gui`, `play-gui-webstart-distribution`, `play-per-view`) unless explicitly asked.
- Prefer concise responses; discuss changes larger than ~10 LOC before implementing unless told to just do it.
