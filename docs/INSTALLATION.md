# Installation Guide

This guide covers installing TraceLens v2.0.0 from Windows standalone installers, portable executables, or Python source.

---

## System Requirements

| Requirement | Details |
|---|---|
| **Python (source install)** | Python 3.10 or higher (`requires-python = ">=3.10"` in [pyproject.toml](../pyproject.toml)) |
| **Operating System** | Windows 10 / 11 (64-bit) for standalone installers & `.exe` bundles; Python source runs on Windows, Linux, and macOS |
| **GUI Toolkit** | Tkinter (bundled on Windows; separate system package on many Linux distributions) |
| **PDF Preview (optional)** | Poppler binaries on `PATH` (only required for live PDF page image rendering in the GUI Preview Tab) |

---

## Option 1: Windows Standalone Installers (Recommended for Windows Users)

TraceLens provides separate per-user Windows installers (powered by Inno Setup 6) that bundle Python and all runtime dependencies—no Python installation or administrator privileges required.

### TraceLens GUI (`TraceLens-GUI-Setup.exe`)

1. Download `TraceLens-GUI-Setup.exe` from the release assets (or build locally into `dist/v2/installer/`).
2. Run the installer. Default per-user install path: `%LOCALAPPDATA%\Programs\TraceLens`.
3. Optionally select **Create a desktop icon**.
4. Launch via **Start Menu → TraceLens GUI** or the Desktop shortcut.

### TraceLens CLI (`TraceLens-CLI-Setup.exe`)

1. Download `TraceLens-CLI-Setup.exe` from the release assets.
2. Run the installer. Default per-user install path: `%LOCALAPPDATA%\Programs\TraceLens-CLI`.
3. Keep **Add TraceLens CLI to your user PATH** checked so `TraceLens` is available from any terminal.
4. Open a **new** Command Prompt or PowerShell window and verify:
   ```powershell
   TraceLens --version
   TraceLens --help
   ```

> [!NOTE]
> Uninstalling either edition removes the application binaries, shortcuts, and installer-added `PATH` entries while preserving your SQLite database and logs in `%LOCALAPPDATA%\TraceLens\`.
> Release checksums are not currently published in the repository; if you obtain binaries from a third party, verify their origin before execution.

---

## Option 2: Portable Windows Executables (`onedir`)

If you use the portable `onedir` archives (`dist/v2/TraceLens/` for GUI or `dist/v2/cli/TraceLens/` for CLI):
- Keep `TraceLens.exe` together with its sibling `_internal/` directory in the same folder.
- **GUI:** Double-click `TraceLens.exe` (windowed mode, no console window).
- **CLI:** Run `.\TraceLens.exe` from PowerShell or Command Prompt (or run with no arguments to enter the interactive `tracelens>` shell).

---

## Option 3: Install from Source

### 1. Clone and Create a Virtual Environment

```bash
git clone https://github.com/Tanmay-Bhatnagar22/TraceLens.git
cd TraceLens
python -m venv .venv
```

Activate the environment:
```powershell
# Windows PowerShell
.venv\Scripts\Activate.ps1
```
```cmd
:: Windows Command Prompt
.venv\Scripts\activate.bat
```
```bash
# Linux / macOS
source .venv/bin/activate
```

### 2. Install Dependencies

Install core, optional write-back, and test dependencies in editable mode:
```bash
pip install -e ".[dev,extras]"
```

Or install directly from `requirements.txt`:
```bash
pip install -r requirements.txt
```

Core packages installed: `PyPDF2`, `Pillow`, `pandas`, `reportlab`, `hachoir`, `pdf2image`, `matplotlib`, `rich`, `click`, `typer`, `pyyaml`.  
Optional `extras`: `piexif`, `mutagen`, `python-docx`, `openpyxl`.

### 3. System Prerequisites (Linux / macOS)

- **Tkinter (for GUI):**
  - Debian / Ubuntu: `sudo apt-get install python3-tk`
  - Fedora / RHEL: `sudo dnf install python3-tkinter`
  - macOS (Homebrew): `brew install python-tk@3.11` (matching your Python version)
- **Poppler (optional, for GUI PDF page preview):**
  - Debian / Ubuntu: `sudo apt-get install poppler-utils`
  - macOS: `brew install poppler`
  - Windows: Download Poppler binaries and add its `bin/` directory to `PATH`.

### 4. Verify Installation

```bash
python -c "import PyPDF2, hachoir, rich, yaml; print('Core dependencies OK')"
tracelens --version
```

---

## Building Windows Executables & Installers Locally

Requires `pyinstaller` and (for `.exe` installers) [Inno Setup 6](https://jrsoftware.org/isinfo.php):

```powershell
# Build GUI bundle and installer
pyinstaller --noconfirm --clean --distpath dist/v2 --workpath build packaging/TraceLens.spec
& "C:\Program Files (x86)\Inno Setup 6\ISCC.exe" "installer\gui\TraceLens-GUI.iss"

# Build CLI bundle and installer
pyinstaller --noconfirm --clean --distpath dist/v2/cli --workpath build/cli packaging/TraceLens-cli.spec
& "C:\Program Files (x86)\Inno Setup 6\ISCC.exe" "installer\cli\TraceLens-CLI.iss"
```
