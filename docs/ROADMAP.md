# Roadmap

This roadmap separates verified v2.0.0 capabilities from proposed future work. No release dates are committed.

---

## 1. Current Implemented Capabilities (v2.0.0)

- **Layered Service Architecture:** `ServiceContainer` orchestrating extraction, risk analysis, editing, history, reporting, and analytics services.
- **Deterministic Risk & Anomaly Engine:** YAML-configured rules (`rules.yaml`), `0–100` scoring, `LOW`/`MEDIUM`/`HIGH` thresholds, timeline extraction, and 3 anomaly detectors.
- **Dual Interfaces:** Tabbed Tkinter GUI (with `BatchProcessDialog` and Matplotlib `StatisticsDashboard`) and headless `argparse`/Rich CLI (13 commands + interactive shell).
- **Local Persistence & Reporting:** SQLite history storage (`file_metadata.db`) and exports to PDF (ReportLab), TXT, JSON, XML, CSV, and Excel.
- **Windows Distribution:** Standalone PyInstaller `onedir` executables and Inno Setup 6 GUI/CLI installers.

---

## 2. Proposed Maintenance & Security Hardening

- **Full EXIF IFD Sanitization:** Update JPEG/TIFF sanitization in `MetadataEditor` to strip GPS, device, and camera IFDs rather than only overwriting `ExifIFD.UserComment`.
- **GUI Database Backup Fix:** Point **Tools → Backup Database** in [src/gui/gui.py](../src/gui/gui.py) to `db_manager.db_path` instead of `"metadata.db"` in the current working directory.
- **Spreadsheet Formula Injection Neutralization:** Escape leading `=`, `+`, `-`, `@` characters in CSV/Excel exports.
- **Dependency & Library Modernization:** Migrate from deprecated `PyPDF2` to `pypdf`, add lockfile/hash pinning, and configure GitHub Actions CI (`pytest`, dependency auditing).
- **Release Integrity & Hardening:** Publish SHA-256 release checksums, evaluate code signing for Windows installers, and restrict OS file permissions (`0600`) on `file_metadata.db` and `tracelens.log`.

---

## 3. Proposed Forensic Reliability Enhancements

- **Universal Cryptographic Hashing:** Compute `SHA-256` (and optional `MD5`) across *all* extractors, not only `extract_generic_metadata`.
- **Read-Only Forensic Mode:** Add an explicit read-only flag/mode that blocks `edit`/`sanitize` operations during triage.
- **Parser Provenance & UTC Normalization:** Record parser library/version per extracted field and normalize filesystem/metadata timestamps to UTC.
- **Before/After Diffing & Chain-of-Custody Metadata:** Provide metadata diff views for edited/sanitized files and optional case/analyst attribution fields.

---

## 4. Future Integration: TraceAi (Planned v3.0 — Not Implemented)

> [!NOTE]
> `src/ai/__init__.py` is currently a placeholder stub. TraceLens v2.0.0 is 100% local and deterministic with no AI or external network dependencies.

TraceAi is planned as an **optional** AI-assisted triage and reporting companion (e.g., natural-language archive queries, anomaly explanations, and multimodal cross-checks).

### Architectural Separation & Safety Principles
- **Separation from Deterministic Scoring:** Deterministic YAML risk scoring (`RiskEngine`) must remain independent and authoritative; AI outputs are strictly advisory.
- **Explicit User Consent:** AI features must be opt-in and disabled by default, with clear indicators whenever data would leave the local host.
- **Data Minimization & Local PII Redaction:** Strip or tokenize sensitive identifiers (usernames, UNC paths, IPs, GPS coordinates, author names) locally before sending context to an external API.
- **External API Trust Boundaries:** Support user-supplied keys (BYOK) via OS-native encrypted keyrings rather than hardcoded credentials.
- **Prompt Injection & Hallucination Controls:** Treat extracted metadata values as untrusted data (strictly delimited from system instructions), require human verification of AI conclusions, and ground explanations in cited metadata fields.
- **Local Processing Alternatives:** Evaluate local/offline LLM runtimes (e.g., Ollama / local open-weights models) for air-gapped or sensitive forensic environments.
