# Troubleshooting

Common issues observed in the TraceLens codebase and their verified resolutions.

---

## Installation & Environment

### `ModuleNotFoundError: No module named 'tkinter'` (Linux)
- **Cause:** Python on Linux often packages Tkinter separately from the core interpreter.
- **Fix:**
  - Debian / Ubuntu: `sudo apt-get install python3-tk`
  - Fedora / RHEL: `sudo dnf install python3-tkinter`
  - macOS (Homebrew): `brew install python-tk@3.11` (match your Python version)

### `.venv\Scripts\Activate.ps1 cannot be loaded because running scripts is disabled` (Windows PowerShell)
- **Cause:** PowerShell execution policy blocks local activation scripts.
- **Fix:** Run `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser` or invoke Python directly via `.venv\Scripts\python.exe`.

### `TraceLens` command not found after running `TraceLens-CLI-Setup.exe`
- **Cause:** Existing terminal windows do not reload user `PATH` changes.
- **Fix:** Open a **new** Command Prompt or PowerShell window and run `TraceLens --version`.

---

## Runtime & Features

### PDF Preview Fails (`PDFInfoNotInstalledError` / Poppler missing)
- **Cause:** `pdf2image` requires Poppler binaries on the system `PATH` to render PDF pages in the GUI Preview Tab.
- **Fix:** Install Poppler (`poppler-utils` on Debian/Ubuntu, `brew install poppler` on macOS, or Windows Poppler binaries added to `PATH`). PDF export via ReportLab still works without Poppler.

### `sqlite3.OperationalError: unable to open database file` or `database is locked`
- **Cause:** Non-writable database directory (e.g., restricted environment) or concurrent processes writing to `file_metadata.db`.
- **Fix:**
  - Close other running TraceLens instances.
  - Specify a writable path via `--db-path /path/to/file_metadata.db` or `TRACELENS_DB_PATH`.
  - Run `tracelens config optimize` to run SQLite maintenance.

### Metadata Write-Back Fails or Creates a `.meta.json` File Instead
- **Cause:** Target file is read-only/locked, or its format does not have in-place write-back support (e.g., `.xlsx`, `.pptx`, video, archives, executables).
- **Fix:** Ensure write permissions on the file, close any viewer holding a file lock, and check [SUPPORTED_FORMATS.md](SUPPORTED_FORMATS.md) for native write-back support.

### GUI **Tools → Backup Database** Fails
- **Cause:** In v2.0.0, **Tools → Backup Database** attempts to copy `"metadata.db"` from the current working directory rather than `%LOCALAPPDATA%\TraceLens\file_metadata.db`.
- **Fix:** Back up `%LOCALAPPDATA%\TraceLens\file_metadata.db` (Windows) or `~/.local/share/TraceLens/file_metadata.db` (Linux/macOS) directly. Check `tracelens config` to see your active database path.
