# GitHub New Releases Report 2026-12-11

**[astral-sh/ruff 0.17.7](https://github.com/astral-sh/ruff/releases/tag/0.17.7)**

### Summary
Ruff 0.17.7 introduces preview support for PEP 723 inline script metadata and brings a massive naming overhaul to 196 lint rules for better clarity and consistency. The release also includes diagnostic rendering performance boosts, CLI output enhancements, and fixes for Python 3.15 preview syntax.

### Highlights
- **PEP 723 Inline Script Configuration (Preview)**: Ruff can now parse and respect inline configuration in standalone Python scripts.
- **Massive Rule Renaming (196 Rules)**: Standardized rule naming across multiple plugins (e.g., distinguishing "parameter" vs. "argument" and clarifying docstring rules). CLI warnings and errors now also display rule names directly.
- **Performance & Parser Improvements**: Optimized diagnostic rendering, eliminated quadratic overhead in GitLab report fingerprints, and resolved unpacking syntax edge cases for upcoming Python 3.15 features.

### Breaking Changes
⚠️ **Potential configuration friction:** While rule codes remain unchanged, 196 rules have been renamed (e.g., `builtin-argument-shadowing` $\to$ `builtin-parameter-shadowing`, `missing-type-function-argument` $\to$ `unannotated-parameter`). If your configuration, inline comments (`# noqa`), or scripts rely on rule names rather than codes, review the updated naming list to avoid configuration warnings (`RUF102`).
---
**[astral-sh/uv 0.13.14](https://github.com/astral-sh/uv/releases/tag/0.13.14)**

### Summary
uv 0.13.14 introduces preview support for PyPI publish attestations alongside improved CLI error recovery suggestions for common workflows. This release also standardizes CLI exit codes across various failure modes and brings several resolver and lockfile bug fixes.

### Highlights
- **PyPI Publish Attestations (Preview)**: Added preview support via `pypi-attestations` to generate and upload attestations to PyPI during trusted publishing workflows.
- **Graceful Configuration Parsing**: uv now warns about and skips unknown configuration keys rather than failing, simplifying cross-environment config management.
- **CLI Exit Code Standardizations**: Fixed and unified exit codes across download drops, wheel format errors, and build/publish failures to ensure predictable CI/CD failure reporting.

### Breaking Changes
None. However, exit codes for several error states (such as mid-stream download drops, missing script lockfiles, and invalid publish metadata) were standardized, which may affect scripts that rely on specific non-zero exit codes.