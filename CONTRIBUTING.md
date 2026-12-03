# Contributing to TraceLens

Contributions to TraceLens are welcome. Please review these guidelines before opening an issue or pull request.

---

## Before Starting

1. Check existing [GitHub Issues](https://github.com/Tanmay-Bhatnagar22/TraceLens/issues) and [Discussions](https://github.com/Tanmay-Bhatnagar22/TraceLens/discussions).
2. Open an issue to discuss major architectural or feature changes before implementing them.
3. For security vulnerabilities, follow [SECURITY.md](SECURITY.md) rather than opening a public issue.

---

## Development Workflow

1. Fork the repository and create a feature branch:
   ```bash
   git checkout -b feature/my-feature
   ```
2. Set up a virtual environment and install dependencies (see [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md)):
   ```bash
   pip install -e ".[dev,extras]"
   ```
3. Make focused, atomic commits using the project's conventional format:
   ```text
   <type>: <brief description>

   Longer explanation if needed. Fixes #issue_number
   ```
   Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`.
4. Add or update unit/integration tests for both success and failure cases.
5. Run the test suite:
   ```bash
   pytest -q
   ```
6. Update relevant documentation in `README.md` or `docs/` when behavior, CLI flags, or supported formats change.
7. Push to your fork and open a Pull Request.

---

## Code & Security Standards

- **Python:** Target Python 3.10+ (`from __future__ import annotations`, PEP 8).
- **Typing & Docs:** Add type hints (`dict[str, Any]`, `X | Y`) and docstrings for public classes and functions.
- **Layering:** Keep UI logic in `src/gui/` or `src/cli/`, orchestration in `src/core/services/`, and domain logic in `src/core/`.
- **Safety:**
  - Never commit credentials, API keys, local `.db` files, or sensitive personal test fixtures.
  - Use parameterized SQLite queries and `yaml.safe_load`.
  - Clearly document write-back or sanitization limitations in [docs/SUPPORTED_FORMATS.md](docs/SUPPORTED_FORMATS.md).

---

## Reporting Bugs

Include:
- OS, installation method (source vs. Windows installer), and Python version.
- Steps to reproduce, expected vs. actual behavior, and full error messages/stack traces.
- Screenshots if the issue affects the GUI.
