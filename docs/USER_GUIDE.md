# User Guide

This guide walks through standard TraceLens workflows across both the CLI and GUI, from initial inspection to reporting and safe metadata sanitization.

> [!WARNING]
> **Evidence Preservation Notice:** Commands and actions that modify files (`edit`, `sanitize`, or **Write Back to File** in the GUI) alter files on disk. Always work on **copies** of sensitive or evidentiary files—never on originals.

---

## Standard 5-Stage Workflow

TraceLens is structured around five operational stages:

1. **Ingest (`extract` / `batch`)** — Parse metadata from files and optionally persist records to SQLite (`file_metadata.db`).
2. **Audit (`analyze`)** — Evaluate extracted metadata against `rules.yaml` to compute a heuristic privacy risk score (`0–100`), triggered rules, anomaly warnings, and an event timeline.
3. **Remediate (`sanitize` / `edit`)** — Strip or update supported metadata tags (creating `.bak` backups where enabled) or write companion `.meta.json` sidecars.
4. **Document (`report` / `export`)** — Render `.txt` and `.pdf` audit reports for a file or database record, or export filtered history to JSON, CSV, XML, Excel, or PDF.
5. **Monitor (`search` / `history` / `analytics`)** — Query historical scans, review aggregate risk metrics, and manage stored records.

---

## Workflow 1: Inspecting a File & Assessing Privacy Risk

### CLI
```bash
# Extract metadata and print the full key-value table
tracelens extract sample_photo.jpg --details

# Evaluate privacy exposure, timeline events, and anomalies
tracelens analyze sample_photo.jpg

# Run without writing to the local SQLite database
tracelens extract sample_photo.jpg --no-save
tracelens analyze sample_photo.jpg --no-save
```

### GUI
1. Launch the GUI (`python src/main.py` or **TraceLens GUI**).
2. In the **Extractor** tab, click **Browse** to select a file and click **Extract Metadata**.
3. Switch to the **Risk Analyzer** tab to inspect the `0–100` score, risk tier (`LOW`, `MEDIUM`, `HIGH`), triggered rules, remediation tips, and chronological timeline.

---

## Workflow 2: Batch Scanning Directories

### CLI
```bash
# Recursively extract and summarize all files in a folder
tracelens batch ./samples

# Non-recursive scan without persisting to SQLite
tracelens batch ./samples --flat --no-save

# Batch risk analysis filtered to files scoring >= 50
tracelens analyze ./samples --threshold 50
```

### GUI
1. Open **Tools → Batch Process** from the top menu bar.
2. Add files or select a folder (recursive or flat) and optional format filters.
3. Start processing to track live per-file progress and export batch results to CSV or JSON.

---

## Workflow 3: Editing & Sanitizing Metadata

> [!CAUTION]
> Before running `sanitize` or `edit`, verify how your target file format is handled in the [Supported Formats Matrix](SUPPORTED_FORMATS.md). For example, JPEG/TIFF sanitization currently updates `ExifIFD.UserComment` without stripping existing GPS or camera IFDs, and unsupported binary formats create a `.meta.json` sidecar instead of modifying the binary.

### Previewing Sanitization (`--dry-run`)
```bash
tracelens sanitize ./release_folder --dry-run
```

### Sanitizing Supported Files
```bash
# Creates <file>.bak before modifying the file (default)
tracelens sanitize document.pdf

# Skip .bak backup creation (irreversible)
tracelens sanitize document.pdf --no-backup
```

### Surgical Field Editing
```bash
# Update specific fields in both the file and SQLite record
tracelens edit document.pdf -s Author="Redacted" -s Title="Public Release"

# Merge fields from a JSON file
tracelens edit sample.docx --metadata-file updates.json

# Update only the database record without touching the physical file
tracelens edit sample_photo.jpg -s Camera="Redacted" --no-write-file
```

### GUI Editing
1. Extract a file in the **Extractor** tab.
2. Open the **Editor** tab, modify editable fields (immutable system headers such as `File Name`, `File Size`, `File Type`, `Extracted At`, and `Modified On` are preserved), and click **Save Changes** (database) or **Write Back to File** (disk).

---

## Workflow 4: Generating Reports & Exporting History

### Single-File or Record Reports
```bash
# Generate both .txt and .pdf reports from a file
tracelens report document.pdf --format both --output-dir ./reports/

# Generate a PDF report from an existing SQLite record ID
tracelens report 17 --format pdf --output-dir ./reports/
```

### Bulk History Exports
```bash
# Export matching PDF records to Excel
tracelens export excel --file-type pdf --query "confidential" -o audit.xlsx

# Export all history to JSON
tracelens export json --limit 0 -o history_dump.json
```

### GUI Reporting & Analytics
- Use the **Preview & Reports** tab to preview PDFs (requires Poppler on `PATH`) and export reports.
- Use **Tools → Statistics Dashboard** to view Matplotlib risk distributions, format counts, file size histograms, and extraction timelines.

---

## Workflow 5: Searching & Managing Local History

```bash
# Search by keyword
tracelens search "invoice" --file-type pdf --limit 10

# View database summary stats
tracelens history stats

# Delete a specific record or clear all history
tracelens history delete 17 --yes
tracelens history clear --yes

# Compact SQLite database
tracelens config optimize
```

For full CLI options, see [CLI_REFERENCE.md](CLI_REFERENCE.md).
