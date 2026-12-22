# Contributing to SourceBoard

Thank you for your interest in contributing to SourceBoard!

## Prerequisites

- Python **3.12** or **3.13**
- [uv](https://docs.astral.sh/uv/)
- Optional system binaries for local media work: `ffmpeg`, `tesseract`, and `pdftoppm` (`poppler`)

## Local Development Setup

```bash
git clone https://github.com/denis-samatov/sourceboard.git
cd sourceboard
uv sync --locked
```

For optional semantic search or speech-recognition development, add `--extra ml` and/or `--extra asr`.

## Running Checks

Unit tests use the deterministic lexical `HashEmbedder` and do not require network access or model downloads. Before opening a pull request, run the same checks as [CI](.github/workflows/ci.yml):

```bash
uv run ruff check src tests
uv run ruff format --check src tests
uv run pytest -q
uv run sourceboard --help
uv build
```

## Guidelines

- **Keep tests offline and deterministic.** Never add network calls or model weight downloads to the default `pytest` suite.
- **Keep epistemic boundaries explicit.** Do not describe search similarity as a probability of truth, and preserve caveats when touching evaluation, security, or provenance behavior.
- **Stay within scope.** Avoid adding new dependencies or unrelated refactors in the same pull request.
- **Preserve backward compatibility** for existing CLI flags, JSON export fields, and evaluation keys (`recall@k` remains an alias for `hit@k`).

## Git and Pull Request Workflow

1. Create a feature branch from `main` using a descriptive prefix (`feat/`, `fix/`, `docs/`, `refactor/`, `test/`, or `chore/`). Do not push directly to `main`.
2. Write one logical change per commit. Commit subjects must:
   - Start with a capital letter in the imperative mood (e.g., `Add`, `Fix`, `Document`).
   - Be at most 72 characters long with no trailing period.
   - Avoid `Co-Authored-By:` trailers.
3. Keep pull requests focused and under **1,000 changed lines** (excluding `*.md`, `docs/**`, `tests/**`, and `uv.lock`, enforced by `.github/workflows/pr-size.yml`).
4. Ensure all CI checks pass across Linux and macOS (Python 3.12 and 3.13) before requesting review.

## License

By contributing to SourceBoard, you agree that your contributions will be licensed under the [Apache License 2.0](LICENSE).
