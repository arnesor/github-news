# GitHub New Releases Report 2026-12-01

**[narwhals-dev/narwhals v2.30.0](https://github.com/narwhals-dev/narwhals/releases/tag/v2.30.0)**

### Summary
Narwhals v2.30.0 introduces *pizzlies*, a lightweight pure-Python dataframe backend, alongside improved thread safety for DuckDB and `narwhals.sql`. This release also delivers faster import times, new interval binning functionality, and numerous cross-backend parity bug fixes.

### Highlights
- **Introduction of Pizzlies**: A new pure-Python eager dataframe library built on dicts of lists that adheres to the Narwhals API, featuring lazy frame projection pushdown and a pure-Python Parquet reader.
- **DuckDB Thread Safety**: Improved thread safety for DuckDB and `narwhals.sql`, backed by a dedicated free-threading test suite.
- **Import Performance & API Additions**: Faster `import narwhals` execution time, new `{Expr,Series}.bin_intervals` support, and plugin-customizable native object representations.

### Breaking Changes
None.
---
**[pandas-dev/pandas v3.1.2](https://github.com/pandas-dev/pandas/releases/tag/v3.1.2)**

### Summary
pandas 3.1.2 is a targeted patch release focused on stability improvements across the 3.1.x release series. It provides essential regression and bug fixes, and upgrading is recommended for all teams currently running pandas 3.1.x.

### Highlights
* **Regression Fixes:** Resolves regressions introduced in earlier 3.1.x iterations to restore expected behavior.
* **Bug Fixes:** Delivers targeted bug fixes improving general reliability across core operations.
* **Drop-in Compatibility:** Fully backward-compatible patch designed for smooth, risk-free upgrades via PyPI and conda-forge.

### Breaking Changes
None. As a patch release, this version contains no breaking changes.