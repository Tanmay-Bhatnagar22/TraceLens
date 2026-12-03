# Threat Model

This documentation-level threat model is grounded in TraceLens v2.0.0's verified architecture. It distinguishes **confirmed implementation behaviors** from **hypothetical threats** that have not been tested via adversarial fuzzing or penetration testing.

---

## Scope & Assets

- **In Scope:** Local CLI (`tracelens`), Tkinter GUI (`src/main.py`), core parsers/editors/risk engine, SQLite persistence (`file_metadata.db`), report exports, and Windows installers.
- **Out of Scope:** Planned TraceAi v3.0 cloud/LLM integrations (not implemented in v2.0.0; covered below only as future design risks).
- **Primary Assets:**
  1. Original user/evidentiary files on disk.
  2. Sensitive extracted metadata (GPS coordinates, identities, device serials, UNC paths) in memory, `file_metadata.db`, and exported reports.
  3. Host system integrity and availability during untrusted file parsing.
  4. Application binaries and `rules.yaml` integrity.

---

## Entry Points & Threat Actors

- **Entry Points:** File/folder inputs (`extract`, `batch`, `analyze`, `edit`, `sanitize`, GUI file picker), `rules.yaml`, `--metadata-file` JSON, CLI flags, and `file_metadata.db`.
- **Threat Actors:**
  - *Malicious file sender:* Crafts malformed documents/images/archives to crash parsers or mislead analysis.
  - *Local unprivileged user / malware:* Reads unencrypted `file_metadata.db` or logs.
  - *Accidental operator:* Overwrites original evidence or distributes files assuming sanitization stripped all tags.
  - *Supply-chain / distribution attacker:* Compromises upstream PyPI dependencies or unsigned release binaries.

---

## STRIDE Threat Analysis

| Threat / Abuse Case | STRIDE | Status | Existing Mitigations | Residual Risk & Recommended Mitigations |
|---|---|---|---|---|
| **Malformed input files & parser exploitation** (`PyPDF2`, `Pillow`, `hachoir`, `mutagen`) | Tampering / DoS / EoP | Hypothetical (untested corpus) | Per-file `try/except` isolation in extractors and batch loops. | Upstream C/Python parser bugs or memory exhaustion on crafted files. *Recommendation:* Add file-size limits, timeouts, and process-level sandboxing for untrusted files. |
| **Resource exhaustion & archive/decompression bombs** (large images, nested ZIPs, huge PDFs) | Denial of Service | Hypothetical | Generic hashing reads in `64 KB` chunks (`extractor.py`); `zipfile`/`tarfile` enumerate members without extracting payloads. | `Pillow` decompression bombs or recursive directory walks on symlink loops. *Recommendation:* Configure `Image.MAX_IMAGE_PIXELS` explicitly and guard against symlink cycles. |
| **Path traversal & symlink following** | Tampering / Info Disclosure | Hypothetical | `require_file`/`require_directory` validate file vs. directory and readability. | Symlinks inside batch directories could resolve outside intended scope. *Recommendation:* Canonicalize paths and add an option to skip symlinks. |
| **Malicious `rules.yaml` or `--metadata-file`** | Tampering / DoS | Mitigated (YAML) / Hypothetical (ReDoS) | `yaml_parser.py` uses `yaml.safe_load` (no arbitrary Python object deserialization). | Complex user-supplied regexes in custom `rules.yaml` could cause ReDoS. *Recommendation:* Validate regex complexity or document trusted-config assumptions. |
| **CSV / Excel formula injection in exports** | Tampering | **Confirmed behavior** | Parameterized SQLite queries prevent SQL injection; JSON/XML use standard serializers. | Metadata values starting with `=`, `+`, `-`, `@` are written verbatim by `df.to_csv`/`df.to_excel`, which spreadsheet apps may execute. *Recommendation:* Prefix dangerous leading characters with `'` in CSV/Excel exports. |
| **Sensitive local DB & log exposure** | Info Disclosure | **Confirmed behavior** | Stored per-user under `%LOCALAPPDATA%\TraceLens\` or `~/.local/share/TraceLens/`; `--no-save` opt-out exists. | `file_metadata.db` and `tracelens.log` are unencrypted and readable by any process under the user account. *Recommendation:* Enforce strict file ACLs (`0600`) and consider optional encryption. |
| **Incomplete sanitization & accidental evidence modification** | Info Disclosure / Tampering | **Confirmed behavior** | `sanitize` defaults to `--backup` (`.bak`); `edit` supports `--no-write-file` and `--dry-run`. | JPEG/TIFF `sanitize` only overwrites `UserComment`, leaving GPS/camera IFDs intact; `--no-backup` permanently alters files. *Recommendation:* Implement full EXIF IFD stripping and a read-only forensic mode. |
| **Supply-chain & unsigned release tampering** | Tampering | **Confirmed gap** | `pyproject.toml` specifies minimum versions. | Unsigned Windows `.exe` installers (`codesign_identity=None`), no lockfile hashes, no published SHA-256 checksums. *Recommendation:* Add lockfiles/hash verification, CI dependency scanning, code signing, and release checksums. |
| **Future TraceAi (v3.0) API privacy & prompt injection** | Info Disclosure / Tampering | Future (not implemented) | `src/ai/` is a stub; v2.0.0 makes zero external calls. | Sending unredacted metadata to external LLMs risks PII leakage; crafted metadata values could trigger prompt injection. *Recommendation:* Require explicit opt-in, local PII redaction, and strict prompt/data separation. |
