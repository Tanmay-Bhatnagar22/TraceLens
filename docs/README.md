# TraceLens Documentation

Welcome to the TraceLens documentation hub. Use the guides below based on your role and task.

> [!NOTE]
> TraceLens v2.0.0 is a local, deterministic metadata analysis and privacy inspection toolkit. Planned **TraceAi (v3.0)** capabilities are documented separately in the [Roadmap](ROADMAP.md) and are not part of v2.0.0.

## For Users

| Document | Description |
|---|---|
| [Installation Guide](INSTALLATION.md) | Windows installers, standalone executables, source setup, and system prerequisites (`tkinter`, `poppler`). |
| [User Guide](USER_GUIDE.md) | End-to-end workflows for extraction, privacy auditing, editing, sanitization, batch scans, and reporting. |
| [CLI Reference](CLI_REFERENCE.md) | Complete reference for all 13 `tracelens` commands, global flags, exit codes (`0`–`5`), and interactive shell. |
| [GUI Guide](GUI_GUIDE.md) | Walkthrough of the 5 GUI tabs, Batch Processing dialog, Analytics Dashboard, and menu actions. |
| [Supported Formats](SUPPORTED_FORMATS.md) | Verified extraction, in-place write-back, and sanitization compatibility matrix. |
| [Troubleshooting](TROUBLESHOOTING.md) | Solutions for common installation, dependency, permission, and SQLite database issues. |

## For Security & Digital Forensics Practitioners

| Document | Description |
|---|---|
| [Security Architecture](SECURITY_ARCHITECTURE.md) | Control-by-control assessment of input validation, parser safety, YAML loading, SQLite, and persistence. |
| [Threat Model](THREAT_MODEL.md) | STRIDE-based threat model covering malformed inputs, parser risks, local DB exposure, and future AI risks. |
| [Forensic Limitations](FORENSIC_LIMITATIONS.md) | Evidentiary boundaries, absence of chain-of-custody/write-blocking, hashing scope, and working-copy guidance. |
| [Risk Scoring](RISK_SCORING.md) | `rules.yaml` schema, category weights, severity thresholds, anomaly heuristics, and false-positive caveats. |
| [Data Storage & Privacy](DATA_STORAGE.md) | SQLite schema, default storage paths, retention, cleanup commands, and privacy exposure considerations. |

## For Developers & Contributors

| Document | Description |
|---|---|
| [Architecture](ARCHITECTURE.md) | Layered system design, `ServiceContainer`, core pipelines, design trade-offs, and extensibility. |
| [Configuration](CONFIGURATION.md) | Environment variables (`TRACELENS_DB_PATH`, `TRACELENS_LOG_*`), logging setup, and `rules.yaml` customization. |
| [Testing](TESTING.md) | Pytest suite organization (225 tests), execution commands, and known coverage/CI gaps. |
| [Development](DEVELOPMENT.md) | Developer environment setup, code conventions, and PyInstaller / Inno Setup packaging workflows. |
| [Roadmap](ROADMAP.md) | Implemented v2.0.0 capabilities, proposed hardening, forensic improvements, and TraceAi v3.0 design notes. |

## Release Notes & Root Policies

- [Windows CLI v2.0.0 Release Notes](TraceLens%20CLI%20v2.0.0.txt)
- [Windows GUI v2.0.0 Release Notes](TraceLens%20GUI%20v2.0.0.txt)
- [Changelog](../CHANGELOG.md) • [Contributing](../CONTRIBUTING.md) • [Security Policy](../SECURITY.md) • [License](../LICENSE)
