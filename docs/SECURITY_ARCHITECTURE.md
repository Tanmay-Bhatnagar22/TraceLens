# Security Architecture

This document evaluates the application-level security controls and trust boundaries observed in TraceLens v2.0.0.

> [!NOTE]
> Classification reflects code inspection and existing unit tests—not an independent third-party security audit or penetration test.

---

## Trust Boundaries

1. **Untrusted Input Files → Parsers:** User-supplied files (PDF, images, audio, Office docs, archives, binaries) cross into third-party parsers (`PyPDF2`, `Pillow`, `hachoir`, `mutagen`, `python-docx`, `openpyxl`, `piexif`).
2. **Configuration / Rules (`rules.yaml`) → Risk Engine:** YAML rulesets and custom `--metadata-file` JSON inputs are parsed locally.
3. **Extracted Metadata → SQLite / Reports / Exports:** Untrusted metadata strings flow into SQLite (`file_metadata.db`), ReportLab PDFs, XML, CSV, and Excel exports.
4. **Application → Disk Write-Back:** `edit` and `sanitize` write modified bytes or `.meta.json` sidecars back to the local filesystem.

---

## Security Control Assessment

| Control Area | Status | Observed Implementation & Notes |
|---|---|---|
| **File Input Validation** | **Implemented and verified** | CLI ([validation.py](../src/cli/validation.py)) and `MetadataExtractor._validate_file_path` verify existence, regular-file type, and read permissions before parsing. |
| **Path Handling** | **Partially implemented** | CLI `normalize_path` strips quotes and expands `~`, and checks file vs. directory. No sandbox/chroot or symlink-traversal restriction is enforced on user-supplied paths. |
| **Parser Safety** | **Implemented but not independently validated** | Parsers wrap third-party libraries in `try/except` blocks to isolate per-file crashes, but rely on upstream library safety against malformed binaries, zip bombs, or decompression bombs (`Pillow`, `PyPDF2`, `zipfile`, `tarfile`, `hachoir`). |
| **YAML Parsing** | **Implemented and verified** | [yaml_parser.py](../src/core/risk/yaml_parser.py) uses `yaml.safe_load` when `PyYAML` is installed, avoiding arbitrary Python object deserialization, with a pure-Python fallback parser. |
| **Database Query Safety** | **Implemented and verified** | [db.py](../src/core/database/db.py) uses parameterized SQLite queries (`?` placeholders) for inserts, lookups, `LIKE` searches, and deletes. |
| **Metadata Write-Back & Sanitization** | **Partially implemented** | Creates `.backup` / `.bak` copies before modifying files. However, JPEG/TIFF sanitization only overwrites `ExifIFD.UserComment` (leaving GPS/camera IFDs intact), and unsupported formats create `.meta.json` sidecars without altering the original file. |
| **Report Generation & Exports** | **Partially implemented** | Uses `xml.etree.ElementTree`, `json.dumps`, `pandas`, and `ReportLab`. CSV/Excel exports (`df.to_csv`, `df.to_excel`) do **not** neutralize spreadsheet formula prefixes (`=`, `+`, `-`, `@`). |
| **Sensitive Logging** | **Partially implemented** | Logs operational events and file paths (`logging_config.py`); raw metadata payloads are not dumped by default, though verbose/debug logs and error traces can include file paths. |
| **Local Persistence** | **Partially implemented** | Stored in user-writable local directories (`%LOCALAPPDATA%\TraceLens\` or `~/.local/share/TraceLens/`). SQLite database and logs are **unencrypted** and rely on OS user-directory permissions. |
| **Dependency Security** | **Not implemented** | `pyproject.toml` and `requirements.txt` use lower-bound version pins (`>=`) without hash pinning or automated dependency vulnerability scanning (e.g., Dependabot/pip-audit in CI). |
| **Release Distribution Security** | **Not implemented** | Windows Inno Setup installers and PyInstaller executables are unsigned (`codesign_identity=None` in `.spec` files) and no SHA-256 release checksums are published in the repository. |
| **External API Integration** | **Not applicable** | TraceLens v2.0.0 is 100% local and makes no external network or AI API calls. (`src/ai/` is an unimplemented stub.) |
