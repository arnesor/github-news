# GitHub New Releases Report 2026-12-25

**[wntrblm/nox 2026.12.24](https://github.com/wntrblm/nox/releases/tag/2026.12.24)**

### Summary
Nox 2026.12.24 is a substantial bugfix release addressing edge cases across parallel execution, Python version resolution, and session dependency matching. It also raises the baseline dependency requirements to `packaging>=26.1` and `python-discovery>=1.1`.

### Highlights
* **Parallel Runner Improvements:** Respects CPU affinity when using `--parallel auto` on Python 3.13+, closes a child process shutdown race condition, and ensures parallel child processes only run scheduled sessions.
* **Modern Python & Free-Threading Support:** Added support for free-threaded Python version ranges (e.g., `>=3.13t`), corrected prefix matching (preventing `tests-3.1` from erroneously matching `tests-3.10`), and ensured version-range sessions use isolated virtualenvs.
* **Unified Session & Dependency Matching:** Aligned selection behavior across `session.notify`, `requires=`, and `--sessions` CLI flags, ensuring parameterized sessions are accurately targeted and executed.

### Breaking Changes
No breaking functional API changes. However, environments with strictly pinned transitive dependencies should note that Nox now requires `packaging>=26.1` and `python-discovery>=1.1`.