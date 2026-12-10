# GitHub New Releases Report 2026-12-10

**[numpy/numpy v2.5.5](https://github.com/numpy/numpy/releases/tag/v2.5.5)**

### Summary
NumPy 2.5.5 is an unusually large patch release delivering critical stability improvements across string handling, GIL management, and core array operations for Python 3.12–3.15. It incorporates 37 merged pull requests, addressing multiple segfaults, thread-safety issues, and memory leaks ahead of the upcoming 2.6.0 release.

### Highlights
- **Thread Safety & GIL Handling**: Corrected error-handling paths across `nditer`, ufuncs, sorting routines, and datetime parsing to ensure the GIL is properly acquired before raising errors or warnings.
- **StringDType & Search Fixes**: Resolved memory allocation checks, `loadtxt` crashes, and byte/codepoint confusion in string fastsearch methods (`startswith`, `endswith`).
- **Execution & Memory Leak Fixes**: Patched a segfault in `ufunc.at` for `nin=0`, eliminated reference leaks in multi-output ufuncs, and fixed a hang in `ndarray.take` on zero-sized axes.

### Breaking Changes
⚠️ **Type Casting Change**: Casting a structured void dtype or subarray dtype to `numpy.dtypes.StringDType` now raises a `TypeError` instead of interpreting raw memory bytes as UTF-8 ([#33298](https://github.com/numpy/numpy/pull/33298)).