# Security Policy

## Supported Versions

| Version | Supported | Notes |
|---|---|---|
| `2.0.0` (`main`) | Active | Current release branch |
| `1.0.0` | End of life | Superseded by `2.0.0` |

---

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for unpatched security vulnerabilities.

Instead, report security issues privately through one of the following channels:
- **Email:** `tanmaybhatnagar760@gmail.com` (subject prefix: `[TraceLens Security]`)
- **GitHub:** Private Vulnerability Reporting on the [TraceLens Security tab](https://github.com/Tanmay-Bhatnagar22/TraceLens/security), if enabled on the repository.

### What to Include
- TraceLens version and installation method (source, Windows GUI/CLI installer, or portable `.exe`).
- Operating system and Python version (if running from source).
- Clear description of the issue, affected component or file format, and reproduction steps or a minimal proof-of-concept.
- Assessment of potential impact (e.g., parser crash, unintended file modification, local data exposure).

---

## Disclosure & Response Expectations

- TraceLens is an open-source project maintained on a best-effort basis; specific response or remediation SLAs are not guaranteed.
- Please allow reasonable time for investigation and remediation before any public disclosure.
- For known architectural limitations and non-goals (such as plaintext local SQLite storage, unsigned Windows installers, and JPEG/TIFF sanitization scope), see [docs/SECURITY_ARCHITECTURE.md](docs/SECURITY_ARCHITECTURE.md) and [docs/THREAT_MODEL.md](docs/THREAT_MODEL.md).
