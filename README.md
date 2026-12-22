<div align="center">

# SourceBoard

**Local-first multimodal evidence board for verifying claims against documents, images, audio, and video.**

[![CI](https://github.com/denis-samatov/sourceboard/actions/workflows/ci.yml/badge.svg)](https://github.com/denis-samatov/sourceboard/actions/workflows/ci.yml)
![Python 3.12 | 3.13](https://img.shields.io/badge/python-3.12%20%7C%203.13-3776AB?logo=python&logoColor=white)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-4c1)](LICENSE)
![Code style: Ruff](https://img.shields.io/badge/code%20style-ruff-D7FF64?logo=ruff&logoColor=black)
[![Model: EmbeddingGemma 2](https://img.shields.io/badge/model-EmbeddingGemma%202-4285F4)](https://huggingface.co/google/embeddinggemma-2)

[Quick Start](#quick-start) · [Walkthrough](docs/demo.md) · [Architecture](#architecture) · [Configuration](#configuration) · [Runbook](docs/RUNBOOK.md) · [Security](SECURITY.md) · [Contributing](CONTRIBUTING.md)

</div>

---

SourceBoard helps researchers, journalists, and analysts gather verifiable evidence to back or challenge claims. Search by question, claim, or image to pinpoint relevant fragments across documents, interviews, videos, and screenshots. Open any result directly in the original file at its exact page or timecode, attach it to a claim with an explicit evidence role and context-check status, and export a cited dossier.

Semantic search is powered by [EmbeddingGemma 2](https://huggingface.co/google/embeddinggemma-2), embedding text, images, and audio into a unified vector space. Indexing, speech recognition, and OCR run entirely on your local machine—source files never leave disk. An Internet connection is required only once to download model weights (and is not required at all in lexical-only mode).

> [!IMPORTANT]
> Search similarity is **not** a probability of truth. Evidence roles (`supports`, `qualifies`, `contradicts`, `context`) and context verification are assigned strictly by human judgment.

---

## Key Capabilities

- **Multimodal Folder Indexing** — Ingests PDFs (text layer, scanned OCR, rendered pages), DOCX, TXT/MD, images (OCR + visual index), audio/video (transcripts, sampled frames, acoustic audio embeddings), and SRT/VTT subtitles. Sidecar subtitles matching a media file's base name (`talk.srt`, `talk.en.srt` next to `talk.mp4`) are automatically attached as its transcript.
- **Incremental Updates & Embedding Recovery** — Unchanged files are skipped on rescan only when vectors required by the active embedder are already present. Transient embedding failures are retried on the next scan without altering byte versions or retained evidence excerpts. Missing or disconnected files stay searchable in the catalog while flagged as unavailable.
- **Hybrid Search (FTS5 + Vectors)** — Combines SQLite FTS5 full-text search (with prefix matching for inflected forms) and per-modality vector similarity merged via Reciprocal Rank Fusion (RRF), preventing dense video frames from crowding out document pages. Supports `lexical`, `vector`, and `hybrid` modes plus media-type filters.
- **Image Search** — Upload via file picker, drag-and-drop, or clipboard paste—for example, locating the exact moment a slide appeared in a recorded presentation.
- **Claims & Verification Tracking** — Link excerpts to theses with roles, notes, and a "context checked" toggle. Use **Find Evidence** (powered by the `FactChecking` prompt) and **Alternative View** (candidates from previously unused sources; not an exhaustive contradiction search). SHA-256 changes, missing fragments, or substantive claim edits automatically flag links for re-check while preserving prior quote snapshots.
- **Cited Dossier Exports** — Export Markdown dossiers grouped by claim and role (with quotes, page numbers, and timecodes), CSV cut-lists for audio/video editors, or full JSON dumps.
- **Offline Retrieval Evaluation** — Run `sourceboard eval` on custom JSONL task sets to compare `hit@k` and MRR across `lexical`, `vector`, and `hybrid` modes.

## Supported Formats & Optional Dependencies

| Media Type | Extensions | Extracted Artifacts | Optional Extras / Binaries |
|---|---|---|---|
| PDF documents | `.pdf` | Text layer, scanned OCR, page renders | `tesseract`, `pdftoppm` (poppler), `--extra ml` for visual indexing |
| Word documents | `.docx` | Paragraph text (preflight expanded-size guard: 128 MiB) | Base install |
| Plain text & Markdown | `.txt`, `.md`, `.markdown` | Text chunks | Base install |
| Images | `.jpg`, `.jpeg`, `.png`, `.webp`, `.gif`, `.bmp`, `.tif`, `.tiff` | OCR text, visual embeddings (pixel guard: 40M px) | `tesseract`, `--extra ml` |
| Subtitles | `.srt`, `.vtt` | Timecoded transcript cues (auto-paired with media) | Base install |
| Audio & video | `.mp3`, `.wav`, `.m4a`, `.aac`, `.flac`, `.ogg`, `.opus`, `.mp4`, `.mov`, `.m4v`, `.mkv`, `.webm`, `.avi` | Sidecar subtitles or local ASR transcript, sampled video frames, acoustic audio embeddings | `ffmpeg`, `--extra asr` (faster-whisper), `--extra ml` |

## Installation

Requires **Python 3.12+** and [uv](https://docs.astral.sh/uv/).

**Base install (lexical search via SQLite FTS5 + hash fallback):**

```bash
uv sync --locked
```

**Full install (semantic multimodal search + local speech recognition):**

```bash
uv sync --locked --extra ml --extra asr
```

- `ml`: EmbeddingGemma 2 (`sentence-transformers >= 6.1.0`, `transformers >= 5.19`, `torch >= 2.6`, `torchvision >= 0.21`). Without this extra, SourceBoard runs in lexical-only mode and indicates this in the web UI.
- `asr`: `faster-whisper >= 1.1` for local transcription of audio/video without sidecar subtitles. Transcripts are cached.
- Optional system binaries: `ffmpeg` (frame extraction, audio, duration), `tesseract` (OCR), and `pdftoppm` from poppler (PDF page rendering).
  - macOS: `brew install ffmpeg tesseract poppler`
  - Debian/Ubuntu: `sudo apt-get install ffmpeg tesseract-ocr tesseract-ocr-rus poppler-utils`

Model weights (~1.5 GB) are downloaded from Hugging Face on first run. Set `HF_HOME` to store weights in a custom location, `SOURCEBOARD_MODEL` to pin a local Hugging Face snapshot, and `HF_HUB_OFFLINE=1` for offline operation after initial download.

## Quick Start

Start the web UI against a folder of local source files:

```bash
uv run sourceboard serve --folder ~/Projects/investigation/sources
```

Open <http://127.0.0.1:8765>. The server binds to loopback (`127.0.0.1`) by default and validates incoming `Host` headers (DNS rebinding protection). Keep it bound locally when working with source archives.

To try SourceBoard on the bundled fictional factory-closure corpus (meeting minutes, scanned resolution, DOCX memo, slide deck, interview with subtitles, recorded public hearing, and commentary):

```bash
uv run sourceboard demo ~/sourceboard-demo
uv run sourceboard serve --folder ~/sourceboard-demo
```

On macOS, demo interviews are voiced with `say`. On systems without `say`, subtitles with estimated timecodes and silent video are generated.

<details>
<summary>Claim-to-citation workflow (see full <a href="docs/demo.md">walkthrough</a>)</summary>

1. Add a claim/thesis in the right-hand panel.
2. Search by keyword, natural-language question, or image (drag-and-drop / paste).
3. Open a result in the viewer at its original page or timecode to inspect surrounding context.
4. Attach the excerpt to the claim, assign an evidence role (`supports`, `qualifies`, `contradicts`, `context`), and mark context as checked.
5. Export a cited Markdown dossier, CSV marker list, or JSON dump.

</details>

### CLI Reference

| Command | Description |
|---|---|
| `sourceboard serve [--folder DIR] [--host HOST] [--port PORT]` | Launch the local web UI and HTTP API (default: `127.0.0.1:8765`). |
| `sourceboard index [FOLDERS...]` | Add folders and run an incremental index scan. |
| `sourceboard search QUERY [--limit N] [--modality M] [--mode MODE] [--task TASK] [--json]` | Run a query from the terminal. |
| `sourceboard eval TASKS.jsonl [--k K] [--modes ...]` | Compute `hit@k` and MRR across search modes on a JSONL task suite. |
| `sourceboard export [--format markdown\|csv\|json] [-o FILE]` | Export claims and linked evidence. |
| `sourceboard demo TARGET` | Generate the fictional sample corpus in `TARGET`. |

Global flags: `--data-dir`, `--embedder` (`auto` | `gemma` | `hash`), `--dim` (`768` | `512` | `256` | `128`), `--device` (`cpu` | `mps` | `cuda`), and `-v` / `--verbose`.

```bash
uv run sourceboard index ~/sources
uv run sourceboard search "how many bus routes remain after closure" --limit 5
uv run sourceboard eval ~/sourceboard-demo/eval/tasks.jsonl --k 5
uv run sourceboard export --format markdown -o dossier.md
```

Evaluation task format (JSONL, one task per line; `source` matches as a path suffix; `page` and `t` in seconds with ±2s tolerance are optional):

```json
{"query": "discounted transit fare", "expected": [{"source": "documents/resolution_47.pdf", "page": 2}]}
```

#### Evaluation Metric Compatibility

`hit@k` is the fraction of queries with **any** annotated expected item in the top `k`. The existing `recall@k` JSON key remains a compatibility alias for that query hit rate—it is **not** the fraction of all relevant items retrieved. MRR uses the first relevant hit. Synthetic demo scores do not establish quality on a real archive.

## Configuration

Settings are read from environment variables with CLI flag overrides (`--data-dir`, `--embedder`, `--dim`, `--device`). Changing the model or embedding dimensionality triggers automatic reindexing on the next scan.

| Environment Variable | Default | Description |
|---|---|---|
| `SOURCEBOARD_DATA_DIR` | `~/.sourceboard` | Index database, extracted frames, page renders, and transcript cache |
| `SOURCEBOARD_EMBEDDER` | `auto` | `gemma`, `hash` (lexical fallback), or `auto` |
| `SOURCEBOARD_MODEL` | `google/embeddinggemma-2` | Hugging Face model ID or local immutable snapshot path |
| `SOURCEBOARD_DIM` | `768` | Embedding dimensionality: `768`, `512`, `256`, or `128` (MRL) |
| `SOURCEBOARD_DEVICE` | auto | `cpu`, `mps`, or `cuda` |
| `SOURCEBOARD_EMBED_IMAGES` | `1` | Set to `0` to disable loading the image encoder |
| `SOURCEBOARD_EMBED_AUDIO` | `1` | Set to `0` to disable loading the audio encoder |
| `SOURCEBOARD_ASR` | `1` | Set to `0` to disable automatic speech recognition |
| `SOURCEBOARD_ASR_MODEL` | `small` | `faster-whisper` model checkpoint |
| `SOURCEBOARD_OCR` | `1` | Set to `0` to disable OCR on scanned PDFs and images |
| `SOURCEBOARD_OCR_LANGS` | `rus+eng` | Tesseract language packs |
| `SOURCEBOARD_RENDER_PDF_PAGES` | `1` | Set to `0` to disable PDF page rendering |
| `SOURCEBOARD_FRAME_INTERVAL` | `10` | Video frame sampling interval in seconds |
| `SOURCEBOARD_TRANSCRIPT_WINDOW` | `30` | Transcript chunk window size in seconds |
| `SOURCEBOARD_AUDIO_WINDOW` | `30` | Acoustic audio chunk window size in seconds |

See [docs/CONFIGURATION.md](docs/CONFIGURATION.md) for full details and model-cache settings.

## Architecture

```mermaid
flowchart TD
    Media["Documents, images, audio & video"] --> Extract["ingestion/extract.py<br/>(pypdf, docx, OCR, subtitles, ASR, ffmpeg)"]
    Extract --> Embed["ingestion/embed.py<br/>(EmbeddingGemma 2 / HashEmbedder)"]
    Embed --> DB[("core/db.py<br/>SQLite + FTS5 + vectors")]
    DB --> Search["search/search.py<br/>(FTS5 + per-modality vectors, RRF)"]
    DB --> Board["board/board.py<br/>(Claims, roles, verification, re-check)"]
    Search --> API["api/api.py & api/web/<br/>(FastAPI + static UI)"]
    Board --> API
    Board --> Export["board/export.py<br/>(Markdown, CSV, JSON)"]
```

| Subpackage | Responsibility |
|---|---|
| `src/sourceboard/core/` | SQLite schema & transactions (`db.py`), runtime settings (`config.py`), multi-project registry (`projects.py`). |
| `src/sourceboard/ingestion/` | Extraction (`extract.py`), embeddings (`embed.py`), incremental indexing & recovery (`indexer.py`), reprint deduplication (`copies.py`). |
| `src/sourceboard/search/` | Hybrid FTS5 + vector search with RRF (`search.py`) and offline evaluation (`evaluate.py`). |
| `src/sourceboard/board/` | Claims, evidence roles, staleness/re-check tracking (`board.py`), and dossier export (`export.py`). |
| `src/sourceboard/api/` | FastAPI server with loopback/upload guards (`api.py`) and zero-build static browser UI (`api/web/`). |
| `src/sourceboard/cli/` | CLI entrypoint (`cli.py`) and synthetic demo corpus generator (`demo.py`). |

Approximate vector footprint: 100k vectors × 768 × float32 ≈ 307 MB (excluding metadata and derived media). See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the module map and database schema.

## Limitations & Security Boundaries

- **Hashes do not prove authenticity** — SHA-256 detects file modifications after indexing, not source provenance or truthfulness.
- **Copies are not corroboration** — Multiple reprints or syndications of the same press release do not count as independent sources; full provenance modeling is not yet supported.
- **Heuristic defaults** — Chunking windows and thresholds (`text_chunk_chars`, window durations) are baseline starting points; calibrate them on real archives with `sourceboard eval`.
- **Acoustic audio vs. speech** — Audio embeddings capture acoustic similarity, not verbatim words. Quotable citations require transcripts (sidecar subtitles or `faster-whisper`).
- **DOCX pagination** — DOCX files lack native page numbers; exported citations list the file name, with surrounding context viewable in the UI.
- **Local compute costs** — On CPU, initial model loading takes 15–20 seconds. Long video archives are bounded by speech-transcription throughput.
- **Trusted local archive boundary** — HTTP image uploads (10 MiB / +64 KiB multipart / 10 s timeout), DOCX expanded size (128 MiB), and image dimensions (40M px) have preflight resource guards, but these are **not** a hostile-parser sandbox. Do not expose SourceBoard as a remote file-processing service. See [SECURITY.md](SECURITY.md) and [docs/RUNBOOK.md](docs/RUNBOOK.md).

## Documentation

| Document | Contents |
|---|---|
| [Walkthrough (`docs/demo.md`)](docs/demo.md) | Step-by-step claim-to-citation workflow using the offline fictional corpus |
| [Architecture (`docs/ARCHITECTURE.md`)](docs/ARCHITECTURE.md) | Module map, subpackage responsibilities, and SQLite schema |
| [Configuration (`docs/CONFIGURATION.md`)](docs/CONFIGURATION.md) | Environment variables, CLI overrides, and model weight management |
| [Runbook (`docs/RUNBOOK.md`)](docs/RUNBOOK.md) | Deployment, benchmarking, binary troubleshooting, acceptance, and backup/restore |
| [Security Policy (`SECURITY.md`)](SECURITY.md) | Trust boundary, implemented resource guards, and vulnerability reporting |
| [Contributing (`CONTRIBUTING.md`)](CONTRIBUTING.md) | Local development setup, offline tests, lint rules, and PR workflow |
| [Changelog (`CHANGELOG.md`)](CHANGELOG.md) | Release and milestone history |

## Development

Tests use the lexical `HashEmbedder` and require neither model downloads nor network access. Run the same checks as CI:

```bash
uv run ruff check src tests
uv run ruff format --check src tests
uv run pytest -q
uv run sourceboard --help
uv build
```

## License

Licensed under the [Apache License 2.0](LICENSE).
