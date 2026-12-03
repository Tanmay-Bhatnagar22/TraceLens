# CLI Reference

The TraceLens CLI (`tracelens`) is a headless `argparse` + `rich` interface decoupled from Tkinter.

---

## Invocation

```bash
# Installed editable/package entry point
tracelens [GLOBAL_OPTIONS] COMMAND [ARGS]...

# Direct module invocation from source
python src/cli/cli.py [GLOBAL_OPTIONS] COMMAND [ARGS]...

# Interactive REPL shell (when invoked with no arguments)
tracelens
```

![CLI Quick Start](../Screenshots/cli_quick_start.png)

---

## Global Options

| Flag | Description |
|---|---|
| `-h`, `--help` | Display the canonical workflow pipeline and command reference (or per-command help with `tracelens <command> --help`). |
| `-V`, `--version` | Print `TraceLens 2.0.0` and exit. |
| `-v`, `--verbose` | Enable verbose diagnostic logging (`INFO`/`DEBUG`) and full tracebacks on unexpected errors. |
| `-q`, `--quiet` | Suppress banners and non-essential output. |
| `--db-path PATH` | Override the default SQLite database path for the command. |

---

## Exit Codes

| Code | Constant | Meaning |
|---|---|---|
| `0` | `EXIT_SUCCESS` | Command completed successfully. |
| `1` | `EXIT_GENERAL_ERROR` | General or unexpected runtime error. |
| `2` | `EXIT_INVALID_ARGS` | Invalid command, missing argument, or invalid parameter value. |
| `3` | `EXIT_FILE_ERROR` | File or directory missing, wrong type, or unreadable. |
| `4` | `EXIT_DATABASE_ERROR` | SQLite lookup or persistence failure. |
| `5` | `EXIT_REPORT_ERROR` | Report generation or dataset export failure. |

---

## Commands

### `extract`
Extract raw metadata properties from one or more files and store records in SQLite.
```text
tracelens extract FILE [FILE ...] [--no-save] [--details | --full] [--recursive | --flat]
```
- `--no-save`: Extract metadata without saving to SQLite.
- `--details`, `--full`: Display the full key-value metadata table.
- `--recursive` / `--flat`: Toggle recursive directory scanning.

![CLI Extract Output](../Screenshots/cli_extract.png)

### `batch`
Process all files in a directory with per-file progress and risk aggregation.
```text
tracelens batch DIRECTORY [--recursive | --flat] [--no-save]
```
- `--recursive` (default) / `--flat`: Scan subdirectories or top-level only.
- `--no-save`: Do not persist extracted records to SQLite.

![CLI Batch Processing Output](../Screenshots/cli_batch.png)

### `analyze`
Run YAML-based privacy risk assessment, anomaly detection, and timeline analysis.
```text
tracelens analyze FILE [FILE ...] [--recursive | --flat] [--threshold SCORE] [--no-save]
```
- `--threshold SCORE`: Minimum risk score (`0–100`) to include in results.
- `--no-save`: Do not persist extracted metadata during analysis.

> [!NOTE]
> Risk scores and anomaly warnings are heuristic privacy exposure indicators, not definitive proof of tampering. See [RISK_SCORING.md](RISK_SCORING.md).

![CLI Risk Analysis Output](../Screenshots/cli_analyze.png)

### `sanitize`
Strip identifying metadata tags from target files or folders.
```text
tracelens sanitize TARGET [TARGET ...] [--backup | --no-backup] [--recursive | --flat] [--dry-run]
```
- `--backup` (default) / `--no-backup`: Create a `.bak` copy before modifying files.
- `--dry-run`: Preview sanitization targets without modifying files.

> [!NOTE]
> Sanitization behavior varies by format (e.g., PNG `tEXt` chunks are cleared, whereas JPEG/TIFF currently updates `ExifIFD.UserComment` without stripping existing EXIF IFDs, and unsupported binaries write a `.meta.json` sidecar). Review [SUPPORTED_FORMATS.md](SUPPORTED_FORMATS.md) and [FORENSIC_LIMITATIONS.md](FORENSIC_LIMITATIONS.md) before modifying sensitive files.

![CLI Sanitize Output](../Screenshots/cli_sanitize.png)

### `edit`
Update, replace, or insert specific metadata keys in a file and/or SQLite record.
```text
tracelens edit FILE [-s KEY=VALUE ...] [--metadata-file JSON_FILE] [--write-file | --no-write-file] [--save-db | --no-save-db]
```
- `-s`, `--set KEY=VALUE`: Repeatable key-value update.
- `--metadata-file JSON_FILE`: Merge key-value updates from a JSON file.
- `--write-file` (default) / `--no-write-file`: Control physical file write-back.
- `--save-db` (default) / `--no-save-db` (`--no-db`): Control SQLite persistence.

![CLI Edit Output](../Screenshots/cli_edit.png)

### `report`
Generate `.txt` and/or `.pdf` audit reports from a database record ID or file path.
```text
tracelens report ID [-f {txt,pdf,both}] [--output-dir DIR]
```
- `ID`: Integer SQLite record ID or target file path.
- `-f`, `--format`: `txt`, `pdf`, or `both` (default: `both`).
- `--output-dir DIR`: Destination directory (defaults to current working directory when frozen, or project root from source).

![CLI Report Generation Output](../Screenshots/cli_report.png)

### `export`
Export filtered database history records.
```text
tracelens export FORMAT [-o PATH] [--query QUERY] [--file-type TYPE] [--date-filter PERIOD] [--sort ORDER] [--limit N]
```
- `FORMAT`: `json`, `xml`, `csv`, `excel`, or `pdf`.
- `-o`, `--output PATH`: Destination file path.
- `--limit N`: Maximum records (`0` for no limit).

### `search`
Search historical SQLite records by keyword across file names and paths.
```text
tracelens search QUERY [--file-type TYPE] [--date-filter PERIOD] [--sort ORDER] [--limit N]
```
- `--date-filter PERIOD`: `'All Time'`, `'Today'`, `'This Week'`, `'This Month'`, `'Last 30 Days'`.
- `--sort ORDER`: `'Date (Newest)'`, `'Date (Oldest)'`, `'Name (A-Z)'`.
- `--limit N`: Maximum records to display (default: `20`).

### `history`
Inspect, filter, and manage historical SQLite records.
```text
tracelens history [SUBCOMMAND] [ID] [--limit N] [--query QUERY] [--file-type TYPE] [--date-filter PERIOD] [--sort ORDER] [--yes | -y]
```
- `SUBCOMMAND`: Optional `delete` (requires `ID`), `clear`, or `stats`.
- `--limit N`: Default `10`.
- `--yes`, `-y`: Skip confirmation prompt for `delete` or `clear`.

![CLI History and Search Output](../Screenshots/cli_search_history.png)

### `analytics`
Compute and display aggregate metadata analytics and risk distributions.
```text
tracelens analytics [--query QUERY] [--file-type TYPE] [--date-range {all,today,week,month,year}]
```

![CLI Analytics Output](../Screenshots/cli_analytics.png)

### `config`
Inspect active runtime paths (database, logs) or optimize the SQLite database.
```text
tracelens config [optimize]
```

![CLI Config and Logs Output](../Screenshots/cli_config_logs.png)

### `logs`
Inspect recent log lines, print the active log file path, or clear logs.
```text
tracelens logs [-n LINES] [--clear] [-p | --path]
```
- `-n`, `--lines LINES`: Default `50`.

### `help`
Display the canonical workflow pipeline or topic-specific help.
```text
tracelens help [COMMAND]
```

![CLI Help Overview](../Screenshots/cli_help_overview.png)
