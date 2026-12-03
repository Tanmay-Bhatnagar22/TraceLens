# Testing

TraceLens uses **pytest** for unit and integration testing across core engines, services, CLI, database, reporting, and GUI components.

---

## Running the Test Suite

```bash
# Run all tests
pytest -q

# Verbose output
pytest -v

# Run with coverage (requires pytest-cov)
pytest --cov=src --cov-report=term-missing
```

> [!NOTE]
> `test_db.py::test_metadata_database_init` asserts that the database basename is `file_metadata.db`. If you override `TRACELENS_DB_PATH` during test runs, end the path with `file_metadata.db`.

### Verified Local Execution
Running `.venv\Scripts\python.exe -m pytest -q` against a writable `file_metadata.db` produced:
- **Result:** `225 passed, 1 warning in 10.01s` (`PyPDF2` deprecation warning).
- **CI Status:** No GitHub Actions workflows are currently configured in `.github/workflows/`.

---

## Test Suite Breakdown

| Test File | Scope |
|---|---|
| `tests/test_cli.py` | CLI parser, help system, validation, exit codes, interactive REPL, and all 13 commands |
| `tests/test_extractor.py` | Format extractors, generic fallback, checksums, and error handling |
| `tests/test_editor.py` | Metadata text parsing, validation, DB updates, and file write-back |
| `tests/test_risk_engine.py` | YAML parser, `rules.yaml` schema, rule conditions, timeline, and anomalies |
| `tests/test_risk_analyzer.py` | `PrivacyForensicAnalyzer` facade, batch summaries, and fallback timestamps |
| `tests/test_db.py` | SQLite initialization, CRUD, filtering, stats, and optimization |
| `tests/test_report.py` | Text/PDF report generation and JSON/XML/CSV/Excel exports |
| `tests/test_logging.py` | Rotating file handler, ring buffer, env vars, and `tracelens logs` |
| `tests/test_gui.py` | Main GUI window initialization and menu actions |
| `tests/test_gui_tabs.py` | Extractor, Editor, Risk, Preview, and History tab components |
| `tests/test_batch_process_dialog.py` | Batch dialog filtering, deduplication, worker thread, and exports |
| `tests/test_statistics_dashboard.py` | Dashboard metrics, filtering, tabs, and mousewheel bindings |
| `tests/test_main.py` | `src/main.py` entry point and exception propagation |

---

## Known Testing Gaps

- No automated CI pipeline runs tests on pull requests or pushes.
- `pytest-cov` is not included in `pyproject.toml` `[project.optional-dependencies].dev` (must be installed separately for `--cov`).
- GUI tests rely on headless/mocked Tkinter interactions and do not exercise real Poppler PDF image rendering unless Poppler is installed.
- Fuzzing / malformed binary corpus testing for third-party parsers (`PyPDF2`, `Pillow`, `hachoir`, `piexif`, `mutagen`) is not part of the suite.
