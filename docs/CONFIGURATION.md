# Configuration

TraceLens uses environment variables, CLI flags, and a YAML ruleset for runtime configuration.

---

## Environment Variables

| Variable | Purpose | Default |
|---|---|---|
| `TRACELENS_DB_PATH` | Override the SQLite database file path | Windows: `%LOCALAPPDATA%\TraceLens\file_metadata.db`<br>Linux/macOS: `~/.local/share/TraceLens/file_metadata.db` |
| `TRACELENS_LOG_LEVEL` | Logging verbosity (`DEBUG`, `INFO`, `WARNING`, `ERROR`, `CRITICAL`) | `INFO` |
| `TRACELENS_LOG_DIR` | Directory where `tracelens.log` is written | Windows: `%LOCALAPPDATA%\TraceLens\logs`<br>Linux/macOS: `~/.local/share/TraceLens/logs` |
| `TRACELENS_LOG_FILE` | Explicit full path to the log file (overrides `TRACELENS_LOG_DIR`) | `<log_dir>/tracelens.log` |

> [!NOTE]
> If the default user data directory is not writable, TraceLens falls back to the system temporary directory (`tempfile.gettempdir()`).

### Example: Isolating a Session Database & Debug Logs

```powershell
# PowerShell
$env:TRACELENS_DB_PATH = "C:\cases\case_01\file_metadata.db"
$env:TRACELENS_LOG_LEVEL = "DEBUG"
tracelens config
```

```bash
# Linux / macOS
export TRACELENS_DB_PATH="/tmp/case_01/file_metadata.db"
export TRACELENS_LOG_LEVEL="DEBUG"
tracelens config
```

---

## Logging Configuration

Centralized logging is implemented in [src/config/logging_config.py](../src/config/logging_config.py):
- **Rotating File Handler:** `5 MB` max size per file (`max_bytes=5 * 1024 * 1024`), keeping `3` backup files (`backup_count=3`).
- **In-Memory Ring Buffer:** Retains the most recent `1000` formatted log entries for live inspection in the GUI (**Help → View Application Logs**) and CLI (`tracelens logs`).
- **Console Output:** Disabled by default in CLI startup (`setup_logging(log_to_console=False)`) to keep Rich terminal output clean; pass `-v` / `--verbose` to enable console diagnostics.

---

## Risk Ruleset (`rules.yaml`)

Risk scoring and anomaly detection rules are defined in [src/core/risk/rules.yaml](../src/core/risk/rules.yaml).
- Loaded at startup by `RiskEngine` using `yaml.safe_load` (via `PyYAML`) or a built-in pure-Python YAML fallback parser.
- Custom rulesets can be loaded programmatically via `RiskEngine(rules_path="path/to/custom_rules.yaml")`.
- See [RISK_SCORING.md](RISK_SCORING.md) for the full YAML schema and validation rules.
