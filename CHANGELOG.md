# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Package metadata (`authors`, `keywords`, `classifiers`, and `[project.urls]`) in `pyproject.toml`.
- Community and governance files: `CONTRIBUTING.md`, `SECURITY.md`, `CHANGELOG.md`, GitHub issue forms, and pull request template.

### Changed

- Overhauled `README.md` with CI/license/model badges, navigation bar, supported formats matrix, CLI reference table, complete configuration table, Mermaid architecture diagram, and documentation map.
- Synchronized `docs/CONFIGURATION.md` with `src/sourceboard/core/config.py` (`SOURCEBOARD_MODEL`, `SOURCEBOARD_RENDER_PDF_PAGES`, float window types, and CLI override table).
- Replaced the ASCII diagram in `docs/ARCHITECTURE.md` with a Mermaid flowchart and added cross-links.
- Numbered and cross-linked the operational sections in `docs/RUNBOOK.md` and added a README back-link in `docs/demo.md`.

## [0.1.0] - 2026-11-22

### Added

- Local multimodal evidence board with folder indexing (PDF, DOCX, TXT/MD, images, audio/video, SRT/VTT), hybrid search (SQLite FTS5 + EmbeddingGemma 2 / `HashEmbedder` via RRF), image search, claims with evidence roles and re-check tracking, and Markdown/CSV/JSON exports.
- Modular subpackage layout (`core`, `ingestion`, `search`, `board`, `api`, `cli`), Apache-2.0 `LICENSE`, `.gitattributes`, CI matrix (Linux/macOS, Python 3.12/3.13) with locked installs and wheel smoke test, PR-size workflow, and core docs (`ARCHITECTURE.md`, `CONFIGURATION.md`, `RUNBOOK.md`).
- Automatic retry of incomplete embeddings on unchanged sources without altering byte versions or retained evidence excerpts (PR #3).
- Bounded `POST /api/search/image` multipart upload size (10 MiB + 64 KiB) and 10-second body timeout (PR #3).
- Preflight extraction resource guards (128 MiB DOCX expanded size limit, 40M-pixel image limit) and `Settings` validation for positive chunk sizes and finite positive media windows (PR #4).
- End-to-end offline evidence walkthrough in `docs/demo.md` and updated `README.md` navigation.

### Changed

- Clarified evaluation metric reporting so `hit@k` names the query hit rate accurately while retaining `recall@k` as a backward-compatible JSON alias (PR #3).
- Raised minimum dependency floors for `pypdf` (`>=6.21.2`) and `pillow` (`>=13.0.0`) (PR #3).

[Unreleased]: https://github.com/denis-samatov/sourceboard/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/denis-samatov/sourceboard/releases/tag/v0.1.0
