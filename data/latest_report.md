# GitHub New Releases Report 2026-12-29

**[numpy/numpy v2.6.0](https://github.com/numpy/numpy/releases/tag/v2.6.0)**

### Summary
NumPy 2.6.0 is a substantial release introducing extensive shape-typing support across the API alongside new operations like `numpy.minmax` and `numpy.top_k`. It also expands platform availability with official wheels for Emscripten, Android, and iOS, while delivering up to 30–50% speedups on small-array reductions.

### Highlights
- **Comprehensive Shape-Typing**: Implements shape inference across the core namespace, `linalg`, `random`, and `ndarray` operations, accompanied by over 1,900 promotion-aware ufunc typing overloads.
- **New Operations & Acceleration**: Adds fused single-pass `np.minmax`, `np.top_k`, SIMD-accelerated descending partition/sorts, and ufunc inner-loop caching for faster small-array operations.
- **Expanded Platform Support**: Adds official pre-built wheels for Emscripten/Pyodide, Android, and iOS, with RISC-V elevated to Tier 3 platform support.

### Breaking Changes
⚠️ **Breaking Changes & Removals Present:**
- **Removed Features**: `numpy.typing.mypy_plugin` is removed in favor of standard static typing. The deprecated `'full'` and `'economic'` modes of `numpy.linalg.qr` have been removed (use `'reduced'` or `'raw'`).
- **Signature Fixes**: The undocumented `dtype` positional argument has been removed from `ndarray.any` and `ndarray.all`; code passing it will now raise `TypeError`.
- **Stricter Validation**: `numpy.insert` now strictly raises `IndexError` on out-of-bounds indices. Reductions on multi-output ufuncs without loops (like `divmod`) now raise `TypeError` instead of `ValueError`.
- **Key Deprecations**: `np.dot` with `a.ndim >= 2` and `b.ndim > 2` is deprecated (migrate to `np.matmul` / `@` or `np.tensordot`), and `np.isfortran` is deprecated in favor of `a.flags.fnc` or `a.flags.f_contiguous`.
---
**[python-poetry/poetry 2.5.4](https://github.com/python-poetry/poetry/releases/tag/2.5.4)**

### Summary
Poetry 2.5.4 delivers critical security hardening and bug fixes focused entirely on git dependency handling and repository cloning. This update prevents dangerous edge cases, such as accidental virtual environment deletion and submodule directory traversal, while tightening commit hash resolution.

### Highlights
- **Critical Security & Path Fixes:** Resolved an issue where a dependency URL ending with `/..` could delete the local virtual environment ([#11434](https://github.com/python-poetry/poetry/pull/11434)) and fixed a symlink submodule flaw that could alter unrelated repositories ([#11435](https://github.com/python-poetry/poetry/pull/11435)).
- **Robust Commit Hash Resolution:** Prevented short commit hashes from inadvertently resolving to pull request commits or colliding with branch and tag names matching the locked commit hash ([#11437](https://github.com/python-poetry/poetry/pull/11437), [#11438](https://github.com/python-poetry/poetry/pull/11438)).
- **Submodule Checkout Corrections:** Fixed issues where `system-git-client` checked out submodules from the default branch instead of the pinned revision, and ensured outdated or missing submodules are properly updated ([#11436](https://github.com/python-poetry/poetry/pull/11436)).

### Breaking Changes
⚠️ **Strict Git Hash Validation:** Installations will now fail if an abbreviated commit hash is ambiguous or if the commit does not belong to a reachable branch or tag ([#11437](https://github.com/python-poetry/poetry/pull/11437)). It is strongly recommended to use full 40-character commit hashes for git dependencies.