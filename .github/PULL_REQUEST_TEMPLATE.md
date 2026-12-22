## Summary

<!-- Briefly explain what changed and why. -->

## Type of change

- [ ] Bug fix
- [ ] Feature
- [ ] Documentation
- [ ] Refactor / chore
- [ ] Tests / CI

## Verification

<!-- List the commands you ran locally and summarize their results. -->

- [ ] `uv run ruff check src tests`
- [ ] `uv run ruff format --check src tests`
- [ ] `uv run pytest -q`
- [ ] `uv run sourceboard --help`
- [ ] `uv build` (if packaging or metadata changed)

## Checklist

- [ ] Changes stay focused and within the PR size limit (≤ 1,000 lines excluding docs, tests, and lockfiles).
- [ ] Documentation updated if behavior, configuration, or CLI flags changed.
- [ ] Tests remain offline and deterministic (no network calls or model downloads).
