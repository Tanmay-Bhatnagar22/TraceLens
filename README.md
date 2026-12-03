<div align="center">

<img src="assets/Metadata.png" alt="TraceLens Logo" width="110" />

# TraceLens

**Security-focused metadata analysis, privacy inspection, sanitization, and forensic-support toolkit**

[![Version](https://img.shields.io/badge/version-2.0.0-blue.svg)](pyproject.toml)
[![Python](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Tests](https://img.shields.io/badge/tests-225%20passed-brightgreen.svg)](tests/)
[![GUI](https://img.shields.io/badge/GUI-Tkinter-informational.svg)](src/gui/)
[![CLI](https://img.shields.io/badge/CLI-argparse%20%2B%20Rich-orange.svg)](src/cli/)

[Overview](#overview) • [Preview](#application-preview) • [Quick Start](#quick-start) • [Architecture](#architecture-overview) • [Security & Privacy](#security-and-privacy) • [Documentation](#documentation)

</div>

---

## Overview

Digital files routinely embed hidden metadata—such as GPS coordinates, device serial numbers, author identities, internal network paths, and software revision histories. Sharing files without inspecting or sanitizing this metadata can leak sensitive personal, organizational, or operational information.

**TraceLens** is a local, deterministic Python toolkit (GUI + CLI) for inspecting, assessing, editing, and reporting file metadata. Unlike a basic metadata viewer, TraceLens combines multi-format extraction with a configurable YAML-driven privacy risk engine, heuristic anomaly detection, selective metadata write-back, local SQLite history tracking, and structured reporting.

**Who benefits:**
- **Privacy-conscious users & journalists:** Audit and reduce metadata exposure before publishing documents or media.
- **Security analysts & incident responders:** Screen batches of files for network paths, software traces, and timeline discrepancies.
- **Developers & learners:** Explore modular service-oriented Python architecture across Tkinter, CLI, SQLite, and rule engines.

---

## Application Preview

### Featured GUI Preview

<table>
  <tr>
    <td align="center" width="50%">
      <img src="Screenshots/gui_extractor_tab.png" alt="TraceLens GUI Extractor Tab displaying parsed PDF metadata fields" width="100%" />
      <br /><sub><b>Metadata Extraction</b> — Parsed properties in the Extractor Tab</sub>
    </td>
    <td align="center" width="50%">
      <img src="Screenshots/gui_risk_analyzer_tab.png" alt="TraceLens GUI Risk Analyzer Tab showing heuristic privacy risk gauge, triggered rules, and timeline" width="100%" />
      <br /><sub><b>Privacy Risk Assessment</b> — Heuristic risk score, rules, and timeline</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="Screenshots/gui_editor_tab.png" alt="TraceLens GUI Editor Tab showing editable metadata fields and save controls" width="100%" />
      <br /><sub><b>Metadata Editing</b> — Field-level editing and write-back controls</sub>
    </td>
    <td align="center" width="50%">
      <img src="Screenshots/gui_analytics_dashboard_chart.png" alt="TraceLens GUI Statistical Analyzer displaying Matplotlib format, volume, trend, and risk charts" width="100%" />
      <br /><sub><b>Visual Analytics Dashboard</b> — Format, volume, trend, and risk charts</sub>
    </td>
  </tr>
</table>

### Featured CLI Preview

<table>
  <tr>
    <td align="center" width="50%">
      <img src="Screenshots/cli_help_overview.png" alt="TraceLens CLI Help Overview showing command reference table and operational workflows" width="100%" />
      <br /><sub><b>CLI Workflow and Command Overview</b> — <code>tracelens help</code></sub>
    </td>
    <td align="center" width="50%">
      <img src="Screenshots/cli_analyze.png" alt="TraceLens CLI Risk Analysis output showing Rich risk score, reasons, and remediation panel" width="100%" />
      <br /><sub><b>CLI Risk Assessment</b> — <code>tracelens analyze</code></sub>
    </td>
  </tr>
</table>

<details>
<summary><b>Explore more GUI features (5 screenshots)</b></summary>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="Screenshots/image.png" alt="TraceLens Main Application Window showing tabbed interface and getting started guide" width="100%" />
      <br /><sub><b>Main Application Window</b> — Tabbed desktop workspace and quick start</sub>
    </td>
    <td align="center" width="50%">
      <img src="Screenshots/gui_preview_reports_tab.png" alt="TraceLens GUI Preview Tab showing rendered PDF report and zoom controls" width="100%" />
      <br /><sub><b>Report Preview and Export</b> — Live PDF rendering and export actions</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="Screenshots/gui_history_tab.png" alt="TraceLens GUI History Tab showing searchable SQLite records and export buttons" width="100%" />
      <br /><sub><b>History Management</b> — Search, filter, and export SQLite records</sub>
    </td>
    <td align="center" width="50%">
      <img src="Screenshots/gui_batch_processing.png" alt="TraceLens GUI Batch Processing Dialog showing recursive folder scan progress and risk breakdown" width="100%" />
      <br /><sub><b>Batch Processing</b> — Multi-file folder scan and risk summary</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="Screenshots/gui_analytics_dashboard_kpi.png" alt="TraceLens GUI Analytics KPI Dashboard showing total files, volume, formats, and risk cards" width="100%" />
      <br /><sub><b>Analytics KPI Dashboard</b> — Aggregate file, volume, and risk metrics</sub>
    </td>
    <td width="50%"></td>
  </tr>
</table>

</details>

<details>
<summary><b>Explore more CLI features (9 screenshots)</b></summary>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="Screenshots/cli_quick_start.png" alt="TraceLens CLI Quick Start panel showing common commands" width="100%" />
      <br /><sub><b>CLI Quick Start</b> — Startup command summary</sub>
    </td>
    <td align="center" width="50%">
      <img src="Screenshots/cli_extract.png" alt="TraceLens CLI extract command output with Rich metadata table" width="100%" />
      <br /><sub><b>Metadata Extraction</b> — <code>tracelens extract</code></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="Screenshots/cli_batch.png" alt="TraceLens CLI batch command output showing per-file progress and risk breakdown" width="100%" />
      <br /><sub><b>Batch Directory Scan</b> — <code>tracelens batch</code></sub>
    </td>
    <td align="center" width="50%">
      <img src="Screenshots/cli_sanitize.png" alt="TraceLens CLI sanitize command output on a PNG file with backup enabled" width="100%" />
      <br /><sub><b>Metadata Sanitization</b> — <code>tracelens sanitize</code> (format-dependent; see <a href="docs/SUPPORTED_FORMATS.md">Supported Formats</a> &amp; <a href="docs/FORENSIC_LIMITATIONS.md">Forensic Limitations</a>)</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="Screenshots/cli_edit.png" alt="TraceLens CLI edit command output updating metadata in database and file" width="100%" />
      <br /><sub><b>Field-Level Editing</b> — <code>tracelens edit</code></sub>
    </td>
    <td align="center" width="50%">
      <img src="Screenshots/cli_report.png" alt="TraceLens CLI report command output previewing TXT and PDF report generation" width="100%" />
      <br /><sub><b>Audit Report Generation</b> — <code>tracelens report</code></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="Screenshots/cli_search_history.png" alt="TraceLens CLI history command output listing recent SQLite extraction records" width="100%" />
      <br /><sub><b>History &amp; Search</b> — <code>tracelens history</code> / <code>search</code></sub>
    </td>
    <td align="center" width="50%">
      <img src="Screenshots/cli_analytics.png" alt="TraceLens CLI analytics command output showing risk breakdown and top threats" width="100%" />
      <br /><sub><b>CLI Analytics Summary</b> — <code>tracelens analytics</code></sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="Screenshots/cli_config_logs.png" alt="TraceLens CLI config command output showing version, database path, and log path" width="100%" />
      <br /><sub><b>Configuration &amp; Diagnostics</b> — <code>tracelens config</code> / <code>logs</code></sub>
    </td>
    <td width="50%"></td>
  </tr>
</table>

</details>

---

## Key Features

| Area | Implemented (v2.0.0) | Scope & Status Notes |
|---|---|---|
| **Metadata Extraction** | Multi-category parsing across documents, images, audio, video, archives, SQLite DBs, structured data, code, and binary fallback | SHA-256/MD5 hashes are computed in generic fallback extraction |
| **Privacy Risk Assessment** | Configurable YAML rules (`rules.yaml`), 0–100 score, `LOW`/`MEDIUM`/`HIGH` tiers, remediation tips | Heuristic exposure scoring, not definitive forensic proof |
| **Forensic-Support Analysis** | Chronological event timelines, timestamp inversion, multiple editing chains, stacked metadata block heuristics | Support indicators only; requires analyst context |
| **Editing & Sanitization** | Field-level editing (`edit`) and tag clearing (`sanitize`) with `.bak` backup option | **Partial:** Native write-back for PDF, PNG, DOCX, audio, text; JPEG/TIFF writes `UserComment` only; others use `.meta.json` sidecar |
| **Batch Processing** | Recursive directory scans via CLI (`batch`, `analyze`) and GUI (`BatchProcessDialog`) | Isolates per-file errors and aggregates risk counts |
| **Reporting & Analytics** | Export to PDF (ReportLab), TXT, JSON, XML, CSV, Excel; Matplotlib dashboard in GUI | GUI PDF preview requires Poppler on `PATH` |
| **History & Persistence** | Local SQLite database (`file_metadata.db`) with keyword, date, and type filtering | `LIKE` search on path/name; risk scores computed dynamically |
| **Dual Interfaces** | Tabbed Tkinter desktop GUI (`src/main.py`) and headless `argparse`/Rich CLI (`tracelens`) + interactive shell | Separate Windows PyInstaller builds & Inno Setup installers |
| **AI Assistant (TraceAi)** | *Planned (v3.0)* — Stub package only (`src/ai/`) | Not implemented in v2.0.0 |

---

## Quick Start

### Option 1: Windows Standalone Installers (No Python Required)

For Windows 10/11 (64-bit), download the release installers or build them locally:
- **GUI:** Run `TraceLens-GUI-Setup.exe` and launch **TraceLens GUI** from the Start Menu or Desktop.
- **CLI:** Run `TraceLens-CLI-Setup.exe` (adds `TraceLens` to user `PATH`), open a new terminal, and run:
  ```powershell
  TraceLens --version
  TraceLens --help
  ```

### Option 2: Install from Source (Python 3.10+)

```bash
git clone https://github.com/Tanmay-Bhatnagar22/TraceLens.git
cd TraceLens
python -m venv .venv
```

Activate the virtual environment and install dependencies:
```powershell
# Windows PowerShell
.venv\Scripts\Activate.ps1
pip install -e ".[dev,extras]"
```
```bash
# Linux / macOS
source .venv/bin/activate
pip install -e ".[dev,extras]"
```

Run the interfaces:
```bash
# Launch Tkinter GUI
python src/main.py

# Run CLI (or launch interactive shell with no arguments)
tracelens --help
```

See [docs/INSTALLATION.md](docs/INSTALLATION.md) for Linux/macOS system prerequisites (`python3-tk`, `poppler`) and local PyInstaller/Inno Setup build instructions.

---

## Usage Examples

```bash
# 1. Extract metadata and display full key-value table
tracelens extract sample_document.pdf --details

# 2. Assess privacy exposure, anomalies, and timeline
tracelens analyze sample_photo.jpg

# 3. Batch-scan a directory recursively without saving to the database
tracelens batch ./samples --no-save

# 4. Sanitize metadata (creates a .bak backup by default; check format support first)
tracelens sanitize sample_document.pdf

# 5. Generate TXT and PDF reports for a file or database record ID
tracelens report sample_document.pdf --format both --output-dir ./reports/
```

For all 13 commands, flags, and exit codes (`0`–`5`), see [docs/CLI_REFERENCE.md](docs/CLI_REFERENCE.md).

---

## Architecture Overview

TraceLens separates presentation (`gui/`, `cli/`) from core engines via a dependency-injected [ServiceContainer](src/core/services/container.py):

```mermaid
flowchart TD
    GUI["Tkinter GUI (src/main.py)"] --> SC["ServiceContainer (src/core/services/)"]
    CLI["argparse + Rich CLI (src/cli/cli.py)"] --> SC
    SC --> EXT["MetadataExtractor (src/core/extractor/)"]
    SC --> RISK["RiskEngine & Analyzer (src/core/risk/)"]
    SC --> EDIT["MetadataEditor (src/core/editor/)"]
    SC --> REP["MetadataReporter (src/core/reports/)"]
    SC --> DB["MetadataDatabase (src/core/database/)"]
    RISK --> YAML["rules.yaml (YAML Ruleset)"]
    DB --> SQLITE[("SQLite: file_metadata.db")]
```

Detailed pipeline diagrams and trade-offs are documented in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

---

## Technology Stack

- **Runtime & UI:** Python 3.10+, Tkinter (GUI), `argparse` + `rich` (CLI)
- **Metadata & Parsing:** `PyPDF2`, `Pillow`, `piexif`, `mutagen`, `python-docx`, `openpyxl`, `hachoir`, `PyYAML`
- **Reporting & Analytics:** `ReportLab` (PDF), `pandas`, `matplotlib`, `pdf2image` (GUI PDF preview)
- **Persistence & Testing:** `sqlite3` (standard library), `pytest`

---

## Supported Formats

TraceLens extracts metadata across **Documents** (PDF, DOCX, XLSX, PPTX, ODT/ODS/ODP), **Images** (JPEG, PNG, TIFF, GIF, BMP, WebP, SVG, ICO), **Audio** (MP3, FLAC, M4A, AAC, OGG, WAV, OPUS, WMA), **Video** (MP4, MOV, AVI, MKV, WEBM, etc.), **Archives** (ZIP, TAR/GZ/BZ2/XZ), **SQLite Databases**, **Structured Data & Source Code**, and **Generic Binaries** via Hachoir.

> **Important:** Extraction support does **not** imply in-place editing or full tag sanitization. See the verified compatibility matrix in [docs/SUPPORTED_FORMATS.md](docs/SUPPORTED_FORMATS.md).

---

## Security and Privacy

- **Local Processing:** All v2.0.0 extraction, risk scoring, editing, and reporting run locally with no external network requests or AI API calls.
- **Local Persistence:** Extracted metadata (including file paths and raw metadata JSON) is stored unencrypted in a local SQLite database (`%LOCALAPPDATA%\TraceLens\file_metadata.db` on Windows; `~/.local/share/TraceLens/file_metadata.db` on Linux/macOS; override via `TRACELENS_DB_PATH` or `--db-path`).
- **Destructive Actions & Evidence Safety:** `edit` and `sanitize` can modify files on disk (`.bak` backups are enabled by default in `sanitize`). Always analyze working copies—never original forensic evidence.
- **Scoring & Sanitization Limits:** Risk scores are heuristic exposure indicators, not proof of tampering. JPEG/TIFF sanitization currently updates `UserComment` without stripping existing EXIF IFDs.

Review [docs/SECURITY_ARCHITECTURE.md](docs/SECURITY_ARCHITECTURE.md), [docs/THREAT_MODEL.md](docs/THREAT_MODEL.md), and [docs/FORENSIC_LIMITATIONS.md](docs/FORENSIC_LIMITATIONS.md) before using TraceLens in sensitive workflows.

---

## Testing and Reliability

TraceLens uses **pytest** across unit, service, CLI, database, parser, risk-engine, reporting, and GUI test modules:

```bash
pytest -q
```

- **Verified local test run:** 225 passed (`PyPDF2` deprecation warning) when run against a writable `file_metadata.db`.
- **CI status:** No GitHub Actions workflows are currently configured in `.github/workflows/`.

See [docs/TESTING.md](docs/TESTING.md) for test categories and coverage gaps.

---

## Roadmap

- **Implemented (v2.0.0):** Service-oriented architecture, YAML rules engine, 13-command headless CLI + interactive shell, tabbed GUI + analytics dashboard, Windows GUI/CLI installers.
- **Planned Hardening:** Full EXIF IFD stripping for JPEG/TIFF sanitization, `.xlsx`/`.pptx` write-back evaluation, consistent SHA-256 hashing across all extractors, read-only evidence mode, and CI automation.
- **Future — TraceAi (v3.0, Planned):** Optional AI-assisted forensic triage and natural-language querying with explicit user consent, local PII redaction, and separation from deterministic scoring.

See [docs/ROADMAP.md](docs/ROADMAP.md) for details.

---

## Documentation

Browse the full documentation hub at [docs/README.md](docs/README.md):

- **Users:** [Installation](docs/INSTALLATION.md) • [User Guide](docs/USER_GUIDE.md) • [CLI Reference](docs/CLI_REFERENCE.md) • [GUI Guide](docs/GUI_GUIDE.md) • [Supported Formats](docs/SUPPORTED_FORMATS.md) • [Troubleshooting](docs/TROUBLESHOOTING.md)
- **Security & Forensics:** [Security Architecture](docs/SECURITY_ARCHITECTURE.md) • [Threat Model](docs/THREAT_MODEL.md) • [Forensic Limitations](docs/FORENSIC_LIMITATIONS.md) • [Risk Scoring](docs/RISK_SCORING.md) • [Data Storage](docs/DATA_STORAGE.md)
- **Developers:** [Architecture](docs/ARCHITECTURE.md) • [Configuration](docs/CONFIGURATION.md) • [Testing](docs/TESTING.md) • [Development](docs/DEVELOPMENT.md) • [Roadmap](docs/ROADMAP.md)

---

## Contributing, Support, and License

- **Contributing:** See [CONTRIBUTING.md](CONTRIBUTING.md) for branch workflow, style conventions, and PR expectations.
- **Bug Reports & Questions:** Open an issue on [GitHub Issues](https://github.com/Tanmay-Bhatnagar22/TraceLens/issues) or join [GitHub Discussions](https://github.com/Tanmay-Bhatnagar22/TraceLens/discussions).
- **Security Vulnerabilities:** Do not open public issues for unpatched vulnerabilities. See [SECURITY.md](SECURITY.md) or email `tanmaybhatnagar760@gmail.com`.
- **License:** [MIT License](LICENSE) — Copyright (c) 2026 Tanmay Bhatnagar.
