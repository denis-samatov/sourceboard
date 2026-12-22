# Security Policy

## Supported Versions

SourceBoard is currently in early development (`0.1.x`). Security fixes are applied on `main`.

| Version | Supported |
|---|---|
| `0.1.x` / `main` | Yes |

## Trust Boundary & Security Model

SourceBoard is designed as a **local-first tool for trusted archives** run on your own workstation.

### Implemented Safeguards

- **Loopback-only default** — `sourceboard serve` binds to `127.0.0.1` by default and validates incoming `Host` headers (`TrustedHostMiddleware`) to mitigate DNS rebinding attacks.
- **Bounded image-search uploads** — `POST /api/search/image` limits image payloads to **10 MiB**, bounds the full multipart request body to **10 MiB + 64 KiB** before parsing/spooling (including chunked requests), and times out uploads after **10 seconds** (`src/sourceboard/api/api.py`).
- **Extraction resource guards** — Before XML/OCR/model execution, `src/sourceboard/ingestion/extract.py` rejects:
  - DOCX archives declaring more than **128 MiB** total expanded entry size.
  - Images exceeding **40 million pixels** (also applied to image search queries).
- **Validated chunking parameters** — `Settings` rejects non-positive/boolean text chunk sizes and non-finite or non-positive media window durations to prevent non-progressing extraction loops.

### Out of Scope / Known Limitations

- The preflight checks above are **resource guards, not a parser sandbox**. They do not guarantee protection against hostile PDFs, XML bombs, malicious media files, or vulnerabilities inside native decoders (`ffmpeg`, `tesseract`, `poppler`, `Pillow`, `pypdf`).
- Exposing `sourceboard serve` directly to untrusted networks or operating it as a multi-tenant/remote file-processing service is unsupported.
- SHA-256 hashes detect file changes after indexing; they do not verify document authenticity or origin.

See [docs/RUNBOOK.md](docs/RUNBOOK.md) for operational hardening and reproducible acceptance guidance.

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for unpatched security vulnerabilities.

Instead, report vulnerabilities privately through GitHub Security Advisories:

- Navigate to <https://github.com/denis-samatov/sourceboard/security/advisories/new> and submit a private report.

Include, where possible:

- A description of the vulnerability and its potential impact.
- Minimal reproduction steps or a proof-of-concept using synthetic data (no private archives or credentials).
- Affected commit SHA or version, Python version, OS, and enabled extras (`ml`, `asr`).
