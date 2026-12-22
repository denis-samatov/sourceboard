# SourceBoard Configuration Guide

SourceBoard is configured via environment variables and CLI flags. CLI flags take precedence over environment variables.

## Environment Variables

| Variable | Type | Default | Description |
|---|---|---|---|
| `SOURCEBOARD_DATA_DIR` | Path | `~/.sourceboard` | Root directory for SQLite databases, extracted frames, page renders, and cache. |
| `SOURCEBOARD_EMBEDDER` | String | `auto` | Embedding engine: `auto`, `gemma`, or `hash` (lexical fallback). |
| `SOURCEBOARD_MODEL` | String | `google/embeddinggemma-2` | Hugging Face model ID or local immutable snapshot path. |
| `SOURCEBOARD_DIM` | Integer | `768` | Embedding dimensionality: `768`, `512`, `256`, or `128` (Matryoshka representation). |
| `SOURCEBOARD_DEVICE` | String | `auto` | Compute device: `auto` (selects `cuda` > `mps` > `cpu`), or explicit `cpu`, `mps`, `cuda`. |
| `SOURCEBOARD_EMBED_IMAGES` | Boolean (0/1) | `1` | Enable or disable image encoder loading. |
| `SOURCEBOARD_EMBED_AUDIO` | Boolean (0/1) | `1` | Enable or disable acoustic audio encoder loading. |
| `SOURCEBOARD_ASR` | Boolean (0/1) | `1` | Enable or disable automated speech recognition. |
| `SOURCEBOARD_ASR_MODEL` | String | `small` | Faster-Whisper model checkpoint (e.g., `tiny`, `base`, `small`, `medium`, `large-v3`). |
| `SOURCEBOARD_OCR` | Boolean (0/1) | `1` | Enable or disable OCR text extraction for scanned documents and images. |
| `SOURCEBOARD_OCR_LANGS` | String | `rus+eng` | Tesseract language pack codes (e.g. `eng`, `rus+eng`). |
| `SOURCEBOARD_RENDER_PDF_PAGES` | Boolean (0/1) | `1` | Enable or disable rendering PDF pages to images for visual preview and indexing. |
| `SOURCEBOARD_FRAME_INTERVAL` | Float | `10.0` | Video frame sampling step in seconds (must be finite and positive). |
| `SOURCEBOARD_TRANSCRIPT_WINDOW` | Float | `30.0` | Transcript snippet window length in seconds (must be finite and positive). |
| `SOURCEBOARD_AUDIO_WINDOW` | Float | `30.0` | Acoustic audio snippet window length in seconds (must be finite and positive). |

Boolean variables accept `1`, `true`, `yes`, or `on` (case-insensitive) as truthy values; other non-empty strings evaluate to `false`.

## CLI Overrides

The following global flags override their corresponding environment variables for a single invocation:

| CLI Flag | Overrides | Accepted Values |
|---|---|---|
| `--data-dir` | `SOURCEBOARD_DATA_DIR` | Filesystem path |
| `--embedder` | `SOURCEBOARD_EMBEDDER` | `auto`, `gemma`, `hash` |
| `--dim` | `SOURCEBOARD_DIM` | `768`, `512`, `256`, `128` |
| `--device` | `SOURCEBOARD_DEVICE` | `cpu`, `mps`, `cuda` |

Changing the model ID or embedding dimensionality triggers automatic reindexing on the next scan.

## Model Weight Management

- Weights are downloaded from Hugging Face Hub on initial startup (~1.5 GB).
- Use `HF_HOME=/path/to/custom/cache` to designate a custom download folder.
- Use `SOURCEBOARD_MODEL=/path/to/snapshot` to pin an approved local Hugging Face snapshot instead of the moving default model ID.
- Set `HF_HUB_OFFLINE=1` to run completely offline once weights have been cached locally.

## Related Documentation

- [README](../README.md) — Overview, installation, and CLI reference.
- [Operations & Runbook](RUNBOOK.md) — Deployment, evaluation, resource guards, and backup/restore.
