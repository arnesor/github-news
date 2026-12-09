# GitHub New Releases Report 2026-12-09

**[narwhals-dev/narwhals v2.31.0](https://github.com/narwhals-dev/narwhals/releases/tag/v2.31.0)**

### Summary
Narwhals v2.31.0 introduces official Pyodide/WebAssembly compatibility alongside substantial performance improvements for joins, aggregations, and initial package import times. This release also enhances window function stability in PyArrow while updating supported runtimes to span Python 3.11 through 3.15.

### Highlights
- **Pyodide & WASM Compatibility**: Resolved `repr` errors and post-exception crashes, enabling stable Narwhals execution in Pyodide and in-browser environments.
- **Engine & Import Performance**: Accelerated pandas-like joins and `group_by().agg()` operations by bypassing redundant key handling, alongside a faster `import narwhals` startup.
- **PyArrow Ordering & Ranking**: PyArrow `over(partition_by=...)` now strictly preserves row order (even across large tables and with `order_by`), plus added support for `rank(method='average')`.

### Breaking Changes
⚠️ **Python 3.10 Dropped**: Narwhals has dropped support for Python 3.10. Projects must be running Python 3.11 or higher before upgrading to v2.31.0.
---
**[numpy/numpy v2.6.0rc1](https://github.com/numpy/numpy/releases/tag/v2.6.0rc1)**

### Summary
NumPy 2.6.0 is a substantial release introducing comprehensive shape-typing across core namespaces, pre-built wheels for mobile and web platforms (iOS, Android, Pyodide), and new operations like `np.top_k` and fused `np.minmax`. It also brings notable performance gains for reductions and ufunc dispatch alongside strict type promotion and deprecation cleanups.

### Highlights
- **Comprehensive Shape-Typing & Precise Type Annotations**: Brings shape inference across the main namespace, `linalg`, `random`, and `strings`, concrete scalar types for `isinstance` checks, and promotion-aware typing across all core ufuncs backed by over 1,900 hand-written overloads.
- **New Array Operations & Performance Boosts**: Adds `np.top_k` and single-pass `np.minmax`, while delivering 30–50% faster reductions on small arrays, C-level method dispatch for common operations (`take`, `argsort`, `reshape`), and AVX2 SIMD acceleration for descending sorts.
- **Expanded Platform Footprint**: Adds official wheel builds for Emscripten/Pyodide, Android, and iOS, with RISC-V officially promoted to Tier 3 support.

### ⚠️ Breaking Changes
- **API Removals**: Removed the `numpy.typing.mypy_plugin` and the legacy `'full'`/`'economic'` modes in `numpy.linalg.qr` (use `'reduced'` or `'raw'`).
- **Signature & Behavior Changes**: Removed the undocumented `dtype` argument from `ndarray.any()` and `ndarray.all()` (now raises `TypeError`). Multi-output `ufunc.reduce`, `accumulate`, and `reduceat` calls without reduction loops now raise `TypeError` instead of `ValueError`.
- **Stricter Conversions**: `np.concatenate(..., axis=None)` and `np.choose` now raise `OverflowError` on out-of-range integer inputs instead of wrapping.
- **Deprecations**: `numpy.isfortran` is deprecated in favor of `flags.f_contiguous`/`flags.fnc`. Calling `np.dot` with `a.ndim >= 2` and `b.ndim > 2` is deprecated in favor of `tensordot` or `@`.
---
**[python-poetry/poetry 2.5.3](https://github.com/python-poetry/poetry/releases/tag/2.5.3)**

### Summary
Poetry 2.5.3 is a targeted patch release addressing two critical dependency resolution issues within the `poetry lock` command. It resolves bugs that caused conflicting package versions to install simultaneously and fixes resolution failures involving dependency extras.

### Highlights
- **Environment Marker Resolution**: Fixed a bug where `poetry lock` generated overlapping markers for different versions of the same package, preventing duplicate installations into a single environment ([#11301](https://github.com/python-poetry/poetry/pull/11301)).
- **Extras Solver Performance**: Resolved an issue causing `poetry lock` to hang or crash when an extra required a stricter version of a dependency than standard requirements ([#11301](https://github.com/python-poetry/poetry/pull/11301)).

### Breaking Changes
- None. This is a backwards-compatible patch release.