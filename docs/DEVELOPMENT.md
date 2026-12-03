# Development Guide

This guide covers setting up a local development environment, project conventions, and packaging workflows.

---

## Environment Setup

```bash
git clone https://github.com/Tanmay-Bhatnagar22/TraceLens.git
cd TraceLens
python -m venv .venv
```

Activate `.venv` and install in editable mode with dev and optional format dependencies:

```bash
pip install -e ".[dev,extras]"
```

Verify CLI and tests:
```bash
tracelens --version
pytest -q
```

---

## Coding Conventions

As defined in [CONTRIBUTING.md](../CONTRIBUTING.md) and existing modules:
- **Python Version:** 3.10+ (`from __future__ import annotations`, `X | Y` union syntax).
- **Style:** PEP 8, type annotations on functions/methods, and docstrings on public classes and functions.
- **Architecture:** Keep presentation logic in `src/gui/` or `src/cli/`, orchestration in `src/core/services/`, and domain logic in `src/core/*`.
- **Logging:** Obtain module loggers via `from src.config.logging_config import get_logger`. Avoid `print()` inside `src/core/`.
- **Tests:** Add unit/integration tests in `tests/` for both success and error paths.

---

## Packaging & Release Builds (Windows)

TraceLens uses PyInstaller `onedir` specs in [packaging/](../packaging) and Inno Setup 6 scripts in [installer/](../installer):

1. **Build GUI executable:**
   ```powershell
   pyinstaller --noconfirm --clean --distpath dist/v2 --workpath build packaging/TraceLens.spec
   ```
2. **Build CLI executable:**
   ```powershell
   pyinstaller --noconfirm --clean --distpath dist/v2/cli --workpath build/cli packaging/TraceLens-cli.spec
   ```
3. **Build Inno Setup installers:**
   ```powershell
   & "C:\Program Files (x86)\Inno Setup 6\ISCC.exe" "installer\gui\TraceLens-GUI.iss"
   & "C:\Program Files (x86)\Inno Setup 6\ISCC.exe" "installer\cli\TraceLens-CLI.iss"
   ```

Artifacts are written to `dist/v2/installer/`.
