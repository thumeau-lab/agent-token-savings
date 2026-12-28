# AGENTS.md

`ats`: offline Go CLI and dashboard that reads AI coding agents' local logs to show prompt-cache
savings and leaks, plus the Python tools and measurements behind it.

## Layout

- `cli/`: Go module (`go 1.27`), entry point `cli/cmd/ats`, packages under `cli/internal/`.
- `tests/`: pytest suite for the Python tools (`tests/test_tools.py`).
- `tools/`: stdlib-only Python measurement scripts (`claude_cache_ratio.py`, `hermes_usage.py`...).
- `bench/`: lever benchmarks; raw outputs land in `results/`.
- `docs/`: `levers.md`, `measurements.md`, `providers.md` (cache rules per provider).
- `.github/workflows/`: `ci.yml` (tests on 3 OS), `release.yml` + `.goreleaser.yaml` (binaries).

## Test commands (source of truth: `.github/workflows/ci.yml`)

From the repo root:

```bash
(cd cli && go vet ./... && go test ./...)
python3 -m pytest -q tests
```

Both must pass under `LANG=C` and `LANG=fr_FR.UTF-8`: the CLI output is bilingual.

## Conventions

- English in code, comments and commits; `README.fr.md` mirrors `README.md`, update both.
- Commits: `ats: ...` for the CLI, `ci: ...` for workflows, present tense, no emoji.
- ASCII punctuation; keep French accents in French text.
- Match the style of the package you touch; nothing beyond what the card asks.
- Golden tests run on Linux, macOS and Windows: paths with `/`, no CRLF assumptions.

## Forbidden

- No `git push`, tag or release: `release.yml` publishes on tag.
- No secret, token or real user log in the repo; test fixtures are synthetic.
- Never turn prompt caching off, not even to test (see `SETUP.md`).

## Further reading

- `README.md` / `README.fr.md`: usage, what each agent's logs look like, install.
- `SETUP.md`: step-by-step guide for an agent optimising a user's setup.
- `docs/`: method and measurements; `results/`: raw numbers they cite.
