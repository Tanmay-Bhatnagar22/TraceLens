# Data Storage & Privacy

TraceLens persists extraction history in a local SQLite database managed by [src/core/database/db.py](../src/core/database/db.py).

---

## Database Location & Lifecycle

- **Default Windows Path:** `%LOCALAPPDATA%\TraceLens\file_metadata.db`
- **Default Linux / macOS Path:** `~/.local/share/TraceLens/file_metadata.db`
- **Fallback Path:** `<system_temp>/TraceLens-file_metadata.db` if the user data directory cannot be created.
- **Overrides:** `--db-path PATH` (CLI global flag) or `TRACELENS_DB_PATH` environment variable.
- **Opt-Out:** Pass `--no-save` to `extract`, `batch`, or `analyze` (or `--no-save-db` to `edit`) to skip database persistence.

`MetadataDatabase` is initialized on import (`db_manager = MetadataDatabase()`) and creates the `metadata` table if it does not exist.

---

## Stored Schema (`metadata`)

```sql
CREATE TABLE IF NOT EXISTS metadata (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    file_path TEXT NOT NULL,
    file_name TEXT NOT NULL,
    file_size_formatted TEXT,
    file_type TEXT,
    extracted_at TEXT NOT NULL,
    modified_on TEXT,
    full_metadata TEXT NOT NULL
);
```

- **Stored Values:** Full local filesystem paths (`file_path`), filenames, formatted sizes, extension types, extraction/modification timestamps, and the complete JSON-serialized metadata dictionary (`full_metadata`).
- **Dynamic Risk Scoring:** Numeric risk scores are **not** stored in SQLite; they are recomputed dynamically from `full_metadata` when viewing analytics or reports.

---

## Retention, Cleanup & Maintenance

- **Retention:** Records persist indefinitely until deleted by the user. Uninstalling the Windows GUI or CLI installers preserves `%LOCALAPPDATA%\TraceLens\` by design.
- **Delete Single Record:** `tracelens history delete <id> --yes` (or via the GUI History Tab).
- **Clear All History:** `tracelens history clear --yes` (or **Tools → Clear History** in the GUI).
- **Compact / Optimize:** `tracelens config optimize` executes SQLite maintenance (`VACUUM` / `PRAGMA optimize`).

---

## Privacy & Access Limitations

- **Unencrypted Storage:** `file_metadata.db` is a standard plaintext SQLite file. Any extracted PII (GPS coordinates, author names, internal UNC paths, usernames in `file_path`) remains readable on disk to any process running under the user account.
- **No Built-in Encryption or Access Control:** TraceLens does not encrypt the database (e.g., via SQLCipher) or restrict file permissions beyond OS defaults.
- **Log Retention:** Application logs in `tracelens.log` (up to `5 MB` × 3 rotated backups) may record file paths being processed. Use `tracelens logs --clear` to clear logs.

### Recommended Future Improvements
- Optional ephemeral/in-memory-only mode (`--no-save` as a global toggle).
- Restricted OS file permissions (`0600` / user-only ACLs) on `file_metadata.db` and `tracelens.log`.
- Optional database encryption or automated retention/expiry policies.
