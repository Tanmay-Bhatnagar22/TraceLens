# Architecture

TraceLens v2.0.0 uses a layered, service-oriented architecture that separates presentation (`gui/`, `cli/`) from application orchestration (`core/services/`), domain engines (`core/extractor/`, `core/risk/`, `core/editor/`, `core/reports/`), and persistence (`core/database/`).

---

## System Overview

```mermaid
flowchart TB
    subgraph Presentation["Presentation Layer"]
        GUI["Tkinter GUI (src/gui/)"]
        CLI["argparse + Rich CLI (src/cli/)"]
    end

    subgraph Services["Service & Facade Layer (src/core/services/)"]
        SC["ServiceContainer"]
        EXS["ExtractionService"]
        RIS["RiskAnalysisService"]
        EDS["MetadataEditorService"]
        HIS["HistoryService"]
        RPS["ReportService"]
        ANS["AnalyticsService"]
        SC --> EXS & RIS & EDS & HIS & RPS & ANS
    end

    subgraph Core["Core Domain Layer (src/core/)"]
        EXT["MetadataExtractor"]
        ENG["RiskEngine & PrivacyForensicAnalyzer"]
        EDT["MetadataEditor"]
        REP["MetadataReporter"]
        YAML["rules.yaml + yaml_parser.py"]
        ENG --> YAML
    end

    subgraph Data["Persistence & Logging"]
        DB["MetadataDatabase (SQLite)"]
        LOG["logging_config.py (Rotating File + Ring Buffer)"]
        FS["Target Files / .meta.json / Reports"]
    end

    GUI --> SC
    CLI --> SC
    EXS --> EXT & DB
    RIS --> ENG
    EDS --> EDT & DB
    HIS --> DB
    RPS --> REP
    ANS --> DB & ENG
    EDT --> FS
    REP --> FS
```

---

## Directory Structure

```text
TraceLens/
├── src/
│   ├── main.py                  # GUI entry point
│   ├── cli/                     # Headless CLI (cli.py, output.py, validation.py)
│   ├── config/                  # Centralized logging (logging_config.py)
│   ├── core/
│   │   ├── database/            # SQLite manager (db.py)
│   │   ├── editor/              # Write-back & sidecar engine (editor.py)
│   │   ├── extractor/           # Format-specific & Hachoir extractors (extractor.py)
│   │   ├── reports/             # PDF, TXT, JSON, XML, CSV, Excel (report.py)
│   │   ├── risk/                # YAML parser, rule models, RiskEngine, rules.yaml
│   │   └── services/            # ServiceContainer & 6 application services
│   ├── gui/                     # Tkinter main window, 5 tabs, BatchDialog, Dashboard
│   ├── models/                  # Dataclasses (metadata, risk, reports, analytics)
│   ├── utils/                   # Logger helpers
│   ├── ai/                      # Planned v3.0 TraceAi stub
│   └── *.py                     # Root backward-compatibility shims
├── tests/                       # 13 pytest test modules (225 tests)
├── packaging/                   # PyInstaller .spec files (GUI & CLI)
├── installer/                   # Inno Setup .iss scripts (GUI & CLI)
├── assets/                      # Icons and branding (Metadata.ico, Metadata.png)
└── docs/                        # Documentation
```

---

## ServiceContainer & Layer Responsibilities

[ServiceContainer](../src/core/services/container.py) acts as the dependency-injection facade for both CLI and GUI:

- **`ExtractionService`:** Validates paths, dispatches `MetadataExtractor`, and optionally persists records to `MetadataDatabase`.
- **`RiskAnalysisService`:** Evaluates extracted metadata via `PrivacyForensicAnalyzer` / `RiskEngine`, supporting fallback timestamps (`Extracted At`, `Modified On`).
- **`MetadataEditorService`:** Parses editor text, validates required headers (`File Name`) and non-empty metadata, writes to SQLite or disk, and implements `strip_sensitive_metadata` (`sanitize`).
- **`HistoryService`:** Queries, filters, deletes, clears, and retrieves database statistics.
- **`ReportService`:** Generates `.txt` and `.pdf` reports and exports filtered datasets.
- **`AnalyticsService`:** Aggregates historical records and dynamically computes risk distributions.

`ServiceContainer.process_file_pipeline(file_path, persist=True, analyze_risk=True)` executes extraction followed by risk assessment in a single call.

---

## Core Processing Pipelines

### 1. Metadata Extraction Pipeline
1. Validate file existence and type (`_validate_file_path`).
2. Dispatch by extension or MIME type (`PDF`, `IMAGE_EXTENSIONS`, `AUDIO_EXTENSIONS`, `OFFICE_EXTENSIONS`, `ARCHIVE_EXTENSIONS`, `STRUCTURED_DATA_EXTENSIONS`, `CODE_EXTENSIONS`, `DATABASE_EXTENSIONS`, `VIDEO_EXTENSIONS`).
3. Fall back to `extract_text_metadata` or `_extract_hachoir_fallback` → `extract_generic_metadata` (which computes `SHA-256` and `MD5` checksums).
4. Optionally store the JSON payload in SQLite `metadata`.

### 2. Risk Assessment Pipeline
1. Load `rules.yaml` via `yaml_parser.py` (`yaml.safe_load` or pure-Python fallback) into `RuleSet` dataclasses.
2. Evaluate enabled rules (`key_contains`, `value_regex`, or custom checker) against flattened metadata keys/values.
3. Build a chronological timeline from candidate timestamp keys (`capture`, `created`, `modified`, etc.) and `fallback_timestamps`.
4. Run anomaly detectors (`timestamp_inversion`, `multiple_editing_chains`, `stacked_metadata_blocks`).
5. Sum rule scores + anomaly penalty, cap at `max_score` (100), map to `LOW` / `MEDIUM` / `HIGH`, and attach remediation guidance.

### 3. Metadata Editing & Sanitization Pipeline
1. Parse `Key: Value` text or CLI `--set` / `--metadata-file` inputs.
2. Separate immutable headers (`File Name`, `File Size`, `File Type`, `Extracted At`, `Modified On`) from editable metadata.
3. For disk writes, `MetadataEditorService` optionally creates `<file>.bak`; `MetadataEditor` creates a temporary `.backup` during write-back for rollback on error.
4. Dispatch by extension (`.pdf`, `.jpg`/`.jpeg`/`.tiff`/`.tif`/`.png`, audio, text, `.docx`) or fall back to `<file>.meta.json`.

---

## Design Decisions, Trade-Offs & Limitations

- **Import-time DB singleton:** `src/core/database/db.py` instantiates `db_manager = MetadataDatabase()` at module import time for backward compatibility. CLI and tests override this via `TRACELENS_DB_PATH` or `--db-path`.
- **Lazy Tkinter proxies in `report.py`:** `_LazyFileDialog` and `_LazyMessageBox` defer `tkinter` imports so the headless CLI runs without a display server or Tkinter installed.
- **Dynamic risk scoring:** Risk scores are not stored as SQLite columns; `AnalyticsService` recomputes them dynamically from `full_metadata` using the active `rules.yaml`, allowing rule changes to apply retroactively at the cost of CPU time on large histories.
- **Compatibility shims:** Top-level `src/db.py`, `src/editor.py`, `src/extractor.py`, `src/report.py`, and `src/risk_analyzer.py` re-export `src/core/*` modules for legacy imports.
