# TorresVisual

GitHub profile card: `today.py` fills `dark_mode.svg` and `light_mode.svg`; a daily workflow commits them.

## Checks

`py -3.13 -m pytest tests`, from the repo root. 3.13 is the CI version; use it also where an issue says `python -m pytest`, since plain `python` has no pytest.

## Git

- Commit directly on `main` as `type(area): summary`. Pushing is allowed.
- The workflow commits the SVGs, `README.md` and `cache/` to `main` daily: run `git pull --rebase` before pushing.
- `tests/`, `scripts/`, `docs/`, `assets/` and `conftest.py` are local-only: leave them untracked. CI runs no tests.

## Ask first

- Running `today.py` against the real API (it rewrites the SVGs and `cache/`).
- Triggering the workflow, or touching `PAT_TOKEN`.

## Public output

The repo and its workflow logs are public, and the card counts private repositories: keep repository names and raw API responses out of logs and commits.
