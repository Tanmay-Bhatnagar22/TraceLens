# Forensic Limitations

TraceLens is a **privacy inspection and forensic-support toolkit**, not a certified or validated digital forensics suite. Practitioners must understand its evidentiary boundaries before relying on outputs in investigative or legal contexts.

---

## Core Evidentiary Principles

1. **Metadata is not inherently trustworthy:** Embedded fields (EXIF, XMP, PDF `/Info`, Office core properties) can be altered, stripped, or fabricated using standard editors—including TraceLens itself.
2. **Timestamp anomalies require context:** A `Timestamp Inversion` warning does not prove tampering. Benign causes include file copying across filesystems, timezone/UTC offsets, DST transitions, or misconfigured device clocks.
3. **Heuristic scores are not forensic conclusions:** Risk scores (`0–100`) indicate potential privacy exposure based on `rules.yaml` keyword and regex matches—not malicious intent or authenticity.
4. **Multiple editors/containers are normal:** `Multiple Editing Chains` and `Stacked Metadata Blocks` frequently occur in routine publishing, scanning, or social-media re-encoding workflows.
5. **Sanitization alters evidence:** Running `edit` or `sanitize` modifies files on disk (even with `.bak` backups, filesystem `atime`/`mtime` on the target change).

> [!CAUTION]
> **Always preserve original evidence.** Acquire a forensic image or working copy (and verify cryptographic hashes externally) before running TraceLens against any evidentiary file.

---

## Forensic Capability Availability Matrix

| Capability | Status in v2.0.0 | Verified Implementation Details |
|---|---|---|
| **Evidence Hashing (SHA-256 / MD5)** | **Partial** | Computed only in `extract_generic_metadata` ([extractor.py](../src/core/extractor/extractor.py#L1216-L1233)) when files hit the generic fallback; format-specific extractors (PDF, Image, Audio, Office, etc.) do **not** compute file hashes. |
| **Read-Only Forensic Operation** | **Not implemented** | Opening files in `extract`/`analyze` does not modify file content, but there is no global read-only lock mode preventing accidental `edit`/`sanitize` calls, and reading a file can update OS access timestamps (`atime`). |
| **Chain-of-Custody Tracking** | **Not implemented** | No analyst identity, case ID, acquisition source, or immutable audit log is recorded. |
| **Timestamp Normalization** | **Partial** | `RiskEngine` parses several `datetime` string formats (`rules.yaml`), while filesystem timestamps (`stat.st_mtime`, `st_ctime`) use local time via `datetime.fromtimestamp()` without timezone normalization. |
| **Evidence Integrity Verification** | **Not implemented** | No pre/post-analysis hash verification or tamper-evident database sealing is implemented. |
| **Parser Provenance** | **Partial** | Extracted metadata dictionaries do not consistently record which parser library (`PyPDF2`, `Pillow`, `hachoir`, `mutagen`) or library version produced each field. |
| **Original vs. Modified Comparison** | **Not implemented** | No built-in binary or metadata diff view comparing original and modified/sanitized files. |
