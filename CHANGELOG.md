# Changelog

All notable changes to TraceLens are documented in this file following [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) conventions.

---

## [Unreleased]

### Documentation
- Modernized [README.md](README.md) into a concise product landing page.
- Added structured technical, user, security, and forensic-limitations documentation under [docs/](docs/README.md).
- Added [SECURITY.md](SECURITY.md) and [CHANGELOG.md](CHANGELOG.md); updated [CONTRIBUTING.md](CONTRIBUTING.md).

---

## [2.0.0] — 2026-11-26 (PR #1 / `version-2` merge)

> [!NOTE]
> Version `2.0.0` is defined in `pyproject.toml`, `src/__init__.py`, and Windows installer scripts; a corresponding Git tag has not yet been created.

### Added
- **Service Layer:** Introduced `ServiceContainer` and six application services (`ExtractionService`, `RiskAnalysisService`, `MetadataEditorService`, `HistoryService`, `ReportService`, `AnalyticsService`).
- **YAML Risk & Forensic Engine:** Added configurable `rules.yaml`, `yaml_parser.py` (`yaml.safe_load` + pure-Python fallback), `rule_models.py`, `RiskEngine`, and anomaly detectors (`timestamp_inversion`, `multiple_editing_chains`, `stacked_metadata_blocks`).
- **Headless CLI Overhaul:** Rebuilt CLI with `argparse` + `rich`, 13 subcommands, standardized exit codes (`0`–`5`), interactive `tracelens>` REPL shell, and lazy-loaded Tkinter proxies so CLI runs headless.
- **Modular GUI:** Split Tkinter UI into 5 tab components (`ExtractorTab`, `EditorTab`, `RiskTab`, `PreviewTab`, `HistoryTab`), `BatchProcessDialog`, and `StatisticsDashboard` (Matplotlib).
- **Centralized Logging:** Added `logging_config.py` with rotating log files (`5 MB` × 3 backups), `1000`-entry ring buffer, and `TRACELENS_LOG_*` environment variable overrides.
- **Windows Packaging & Installers:** Added PyInstaller `onedir` specs (`packaging/TraceLens.spec`, `packaging/TraceLens-cli.spec`) and Inno Setup 6 installers (`TraceLens-GUI-Setup.exe`, `TraceLens-CLI-Setup.exe`).
- **Expanded Format Support:** Integrated Hachoir fallback alongside `PyPDF2`, `Pillow`, `piexif`, `mutagen`, `python-docx`, `openpyxl`, and `pdf2image`.

### Changed
- Default SQLite database and log paths moved to user-writable OS directories (`%LOCALAPPDATA%\TraceLens\` on Windows; `~/.local/share/TraceLens/` on Linux/macOS).

---

## [1.0.0] — 2026-03-26 (`v1.0.0`)

### Added
- Initial TraceLens desktop and CLI release with core metadata extraction, editing, SQLite history storage (`db.py`), basic risk analysis, and PDF/structured report exports.
