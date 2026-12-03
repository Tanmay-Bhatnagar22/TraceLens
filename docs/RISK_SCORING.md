# Risk Scoring & Anomaly Detection

TraceLens uses a deterministic, YAML-driven risk assessment engine ([src/core/risk/risk_engine.py](../src/core/risk/risk_engine.py)) configured by [src/core/risk/rules.yaml](../src/core/risk/rules.yaml).

> [!IMPORTANT]
> Heuristic risk scores measure **potential privacy exposure**, not definitive forensic proof. Triggered rules, timestamp discrepancies, editing chains, or stacked metadata containers do **not** automatically indicate malicious tampering and always require contextual investigation.

---

## Rule Configuration & Schema

`rules.yaml` defines four top-level sections, validated into dataclasses by [rule_models.py](../src/core/risk/rule_models.py) and loaded via [yaml_parser.py](../src/core/risk/yaml_parser.py) (`yaml.safe_load` with a pure-Python fallback):

- **`thresholds`:** Maps numeric scores to risk tiers:
  - `LOW`: `0–29`
  - `MEDIUM`: `30–64`
  - `HIGH`: `65–100`
- **`scoring`:**
  - `max_score`: `100` (cap on total score)
  - `anomaly_penalty`: `20` (default flat penalty when anomalies are detected)
- **`timeline`:**
  - `candidate_keys`: Substrings matched against metadata keys to extract timestamps (`capture`, `created`, `creation`, `modified`, `edit`, `timestamp`, `date`, `time`, `last saved`).
  - `datetime_formats`: Accepted date/time string formats (`%Y-%m-%d %H:%M:%S`, `%Y-%m-%d %H:%M`, `%d-%m-%Y %H:%M:%S`, `%d-%m-%Y %H:%M`, `%Y-%m-%d`, `%d-%m-%Y`).
- **`anomalies` & `rules`:** Lists of anomaly detectors and weighted privacy rules.

---

## Default Rule Categories & Weights

| Rule ID | Category | Weight | Severity | Triggered By (Keys / Patterns) |
|---|---|---|---|---|
| `gps_coordinates` | `geolocation` | 30 | `HIGH` | Keys containing `gps`, `latitude`, `longitude`, `lat`, `lon`, `location`, `altitude`; or coordinate regex |
| `author_identity` | `identity` | 18 | `MEDIUM` | Keys containing `author`, `creator`, `owner`, `user`, `last modified by`, `artist`, `by-line` |
| `device_information` | `hardware` | 18 | `MEDIUM` | Keys containing `device`, `camera`, `model`, `serial`, `imei`, `make`, `lens` |
| `editing_traces` | `software` | 15 | `MEDIUM` | Keys containing `software`, `application`, `producer`, `editor`, `history`, `tool`, `source` |
| `hidden_blocks` | `forensic` | 20 | `MEDIUM` | Keys containing `xmp`, `iptc`, `exif`, `makernote`, `thumbnail`, `private tag`, `icc profile` |
| `network_traces` | `privacy` | 15 | `MEDIUM` | Values matching `http(s)://` or `\\UNC\path`, or keys containing `uri`, `url`, `server`, `host`, `domain`, `ip address` |
| `cryptographic_signatures` | `security` | 10 | `LOW` | Keys containing `signature`, `certificate`, `cert`, `signer`, `fingerprint` |

---

## Anomaly Heuristics

1. **Timestamp Inversion (`timestamp_inversion`):** Flags when a modification/save timestamp chronologically precedes a creation/capture timestamp. *(Benign causes include file copying, timezone mismatches, or camera clock drift.)*
2. **Multiple Editing Chains (`multiple_editing_chains`):** Flags when `software`, `application`, `producer`, or `editor` keys reference `>= 2` distinct tools. *(Common in normal multi-stage publishing workflows.)*
3. **Stacked Metadata Blocks (`stacked_metadata_blocks`):** Flags when `>= 3` metadata container keywords (`xmp`, `iptc`, `exif`, `makernote`, `thumbnail`, `history`) appear in extracted keys. *(Routine for modern cameras and design suites.)*

---

## Scoring & Evaluation Behavior

- Each enabled rule matches using `any` / `all` condition blocks (`key_contains`, `value_regex`).
- Matched rule weights are summed, plus an anomaly penalty if anomalies are triggered, and capped at `max_score` (`100`).
- Each triggered rule attaches a human-readable `reason` and `remediation` suggestion.

### Customizing Rules

You can edit [src/core/risk/rules.yaml](../src/core/risk/rules.yaml) or load a custom YAML file programmatically:

```python
from src.core.risk.risk_engine import RiskEngine

engine = RiskEngine(rules_path="custom_rules.yaml")
result = engine.analyze_file(metadata={"Author": "Analyst", "GPS": "12.34, 56.78"})
```

---

## False Positives, False Negatives & Limitations

- **False Positives:** Substring matching (e.g., `user`, `source`, `history`, `cert`) can match benign technical fields in source code, JSON, or configuration files.
- **False Negatives:** Metadata stored in non-standard keys, binary blobs not decoded by extractors, or embedded XMP/text outside parsed fields will not trigger rules.
- **No Content Inspection:** Rules evaluate extracted metadata dictionaries only, not raw document body text or image pixels.
