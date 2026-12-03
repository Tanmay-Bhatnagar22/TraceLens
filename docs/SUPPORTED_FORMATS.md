# Supported Formats Compatibility Matrix

This matrix reflects the verified implementation in [src/core/extractor/extractor.py](../src/core/extractor/extractor.py), [src/core/editor/editor.py](../src/core/editor/editor.py), and [src/core/services/editor_service.py](../src/core/services/editor_service.py).

> [!IMPORTANT]
> **Extraction support does not imply editing or full sanitization support.** Unsupported write-back formats fall back to creating a companion `<filename>.meta.json` sidecar file without modifying the original file.

---

## Compatibility Matrix

| File format | Extraction | Editing (Write-Back) | Sanitization (`sanitize`) | Known limitations |
|---|---|---|---|---|
| **PDF** (`.pdf`) | Yes (`PyPDF2`) | Yes (`PyPDF2` document info: Title, Author, Subject, Creator, Producer, Keywords) | Yes (writes empty metadata dict via `PyPDF2`) | Encrypted/password-protected PDFs fail without decryption; XMP streams outside `/Info` are not stripped by `PyPDF2` alone. |
| **JPEG / TIFF** (`.jpg`, `.jpeg`, `.tiff`, `.tif`) | Yes (`Pillow` + EXIF/GPS) | Partial (`piexif` writes JSON into `ExifIFD.UserComment` only) | **Partial / Limited** (writes `{}` into `UserComment`; does **not** strip existing `0th`, `Exif`, or `GPS` IFDs) | Individual EXIF tags (GPS, camera make/model, serials) are not removed by `sanitize` or rewritten individually by `edit`. |
| **PNG** (`.png`) | Yes (`Pillow` + `tEXt` chunks) | Yes (`Pillow` `PngInfo` `tEXt` chunks) | Yes (re-saves PNG with empty `PngInfo`) | Binary `iTXt`/`zTXt` or non-text chunks outside `PngInfo` may not be covered uniformly. |
| **GIF / BMP / WebP / ICO / SVG** | Yes (`Pillow`; XML attributes for `.svg`) | Sidecar only (`.meta.json`) | Sidecar only (writes empty `.meta.json`; original untouched) | No native in-place metadata write-back. |
| **Word** (`.docx`) | Yes (`python-docx`) | Yes (`python-docx` core properties: Title, Author, Subject, Keywords, Comments) | Yes (writes empty dict; leaves existing core properties unchanged unless overwritten) | Legacy `.doc` uses generic/Hachoir fallback; custom XML properties are not edited. |
| **Excel / PowerPoint / OpenDocument** (`.xlsx`, `.xlsm`, `.xltx`, `.xls`, `.pptx`, `.pptm`, `.ppt`, `.odt`, `.ods`, `.odp`) | Yes (`openpyxl` / XML / Hachoir fallback) | Not supported (returns error for Office extensions other than `.docx`) | Not supported for in-place stripping | Write-back for `.xlsx`/`.pptx` returns `requires additional libraries`. |
| **Audio** (`.mp3`, `.flac`, `.m4a`, `.ogg`) | Yes (`mutagen`) | Yes (`mutagen` tags / comments) | Partial (sets empty tag payload via `mutagen`) | `.wav`, `.aac`, `.opus`, `.wma`, `.aiff` use `mutagen`/Hachoir for extraction; `.wav` write-back falls back if unsupported. |
| **Video** (`.mp4`, `.mov`, `.m4v`, `.mkv`, `.avi`, `.wmv`, `.flv`, `.webm`, `.3gp`, `.mpg`, `.mpeg`) | Yes (`mutagen` for MP4/MOV/M4V; Hachoir fallback) | Sidecar only (`.meta.json`) | Sidecar only (original video untouched) | No in-place video container tag rewriting. |
| **Archives** (`.zip`, `.tar`, `.tgz`, `.tbz2`, `.txz`, `.tar.gz`, `.tar.bz2`, `.tar.xz`, `.gz`, `.bz2`, `.xz`, `.7z`) | Yes (`zipfile`, `tarfile`; Hachoir fallback for `.7z`/others) | Sidecar only (`.meta.json`) | Sidecar only (original archive untouched) | Member enumeration for ZIP/TAR; `.7z`/`.rar` use generic/Hachoir fallback. |
| **SQLite Databases** (`.db`, `.sqlite`, `.sqlite3`, `.db3`, `.s3db`, `.sl3`) | Yes (`sqlite3` schema, tables, views, page size) | Sidecar only (`.meta.json`) | Sidecar only (original DB untouched) | Inspects schema metadata only; does not dump table rows. |
| **Text & Structured Data** (`.txt`, `.json`, `.xml`, `.csv`, `.md`, `.log`, `.yaml`, `.yml`) | Yes (format-specific stats, frontmatter, keys) | Yes (header comments or `_metadata` key in JSON) | Modifies/injects empty metadata block or comment | `.ini`, `.cfg`, `.conf`, `.toml`, `.env`, `.sql`, `.html`, source code files fall back to `.meta.json` on write. |
| **Generic / Executables / Binaries** (`.exe`, `.dll`, `.elf`, `.iso`, etc.) | Yes (`extract_generic_metadata` + Hachoir fallback) | Sidecar only (`.meta.json`) | Sidecar only (original binary untouched) | `extract_generic_metadata` computes `SHA-256` and `MD5` checksums. |
