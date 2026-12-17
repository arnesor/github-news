# GitHub New Releases Report 2026-12-17

**[astral-sh/uv 0.13.17](https://github.com/astral-sh/uv/releases/tag/0.13.17)**

### Summary
uv 0.13.17 focuses on developer experience polish, graduating PEP 832 `.venv` redirect support out of preview and adding a suite of contextual CLI diagnostics. It also introduces flexible TLS CA root selection and resolves critical edge cases around cache mutation and script execution.

### Highlights
- **PEP 832 Environment Redirects by Default:** `uv venv` and project commands now support PEP 832 `.venv` redirect files natively without requiring the preview flag.
- **Configurable TLS CA Stores:** A new `--tls-ca-store` option allows developers to select bundled TLS roots, system TLS roots, or both—greatly simplifying setups behind corporate proxies or custom CAs.
- **Intelligent CLI Hints & Cache Integrity:** Added rich, actionable CLI hints for missing `PATH` entries, mismatched active environments, and broken tool installs, alongside fixes preventing tool and wheel installs from mutating cache files via links.

### Breaking Changes
None. This is a backward-compatible release.
---
**[unionai-oss/pandera v0.37.0](https://github.com/unionai-oss/pandera/releases/tag/v0.37.0)**

### Summary
Pandera v0.37.0 introduces pluggable realistic data synthesis powered by Faker, extending native mock data generation across Polars, Ibis, DataFusion, and PySpark. It also expands Polars support with the derived-columns decisions API and resolves key validation discrepancies in pandas.

### Highlights
* **Pluggable Realistic Data Synthesis:** Generate contextual mock data that conforms to schema checks using the new Faker backend (`synthesis_backend="faker"`) and semantic annotations (e.g., `pa.Field(semantic="email")`).
* **Cross-Engine Synthesis Support:** `strategy()` and `example()` are now natively supported on Polars, Ibis, DataFusion, and PySpark, returning the appropriate engine-native dataframe type.
* **Polars Derived Columns & Decisions API:** Polars now supports `ParsedColumn` and `ParsedField`, enabling schema-level column transformations and decision workflows.

### Breaking Changes
⚠️ **Behavioral Changes (May break existing validation):**
* **Strict Pandas Boolean Coercion:** `Column(bool, coerce=True)` now rejects string inputs (e.g., `"False"`, `"0"`, `"no"`) instead of coercing any non-empty string to `True`.
* **Nullable Dtype Check Failures:** For pandas nullable dtypes (`Int64`, `Float64`, `string`, `boolean`), checks configured with `ignore_na=False` now correctly report `NA` values as validation failures instead of passing them.