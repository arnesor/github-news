# GitHub New Releases Report 2026-12-06

**[psf/black 26.12.0](https://github.com/psf/black/releases/tag/26.12.0)**

### Summary
Black 26.12.0 delivers an extensive round of bug fixes to the stable style alongside an open call to test `--preview` features ahead of the 2027 style stabilization. This release also introduces a new standalone `blackd-format` client, optimizes Jupyter notebook processing, and drops runtime support for older Python environments.

### Highlights
- **Annual `--preview` Style Review**: Community feedback is requested on upcoming style changes—including compact nested bracket hugging (`hug_parens_with_braces_and_square_brackets`) and multi-line boolean expression splitting—before they are locked into stable for 2027.
- **New `blackd-format` CLI Client**: Added a lightweight, parallelized command-line client for `blackd` that formats multiple files using only the standard library.
- **Parser & Formatter Reliability**: Fixed dozens of edge-case crashes involving `# fmt: skip`, `# fmt: off`, multiline docstring doctests, and `--line-ranges`, while accelerating `--check` performance on formatted Jupyter notebooks by up to 3x.

### Breaking Changes
⚠️ **Dropped Python 3.10 Runtime Support**: Black now requires Python 3.11 or newer to execute (formatting code that targets Python 3.10 syntax is still supported). Additionally, Black now strictly validates configurations, rejecting non-positive `--line-length` values and the legacy `code` key in `pyproject.toml`.