# GitHub New Releases Report 2026-12-18

**[astral-sh/ruff 0.17.8](https://github.com/astral-sh/ruff/releases/tag/0.17.8)**

### Summary
Ruff 0.17.8 introduces a major reorganization of 224 linting rules in preview, including the complete removal of the `security` category and adjustments to rules enabled by default. This release also brings noticeable performance optimizations to comment placement and token sharing alongside key parser and rule bug fixes.

### Highlights
- **Rule Categorization Overhaul (Preview):** Reclassified 224 rules across categories like `pedantic`, `suspicious`, `restriction`, and `formatting`, while removing the standalone `security` category. Twenty-four rules are now enabled by default in preview (e.g., `RUF021`, `PTH201`, and various `S`-series checks), while eight were disabled.
- **Comment Placement & Parser Performance:** Eliminated quadratic comment placement overhead by sharing parser tokens, avoided rescanning comprehension filters, and allowed compiler inlining for `walk_expr` visitors.
- **Type-Checking & Parser Enhancements:** Added support for recognizing `elif TYPE_CHECKING` blocks, resolved stale lexer errors during line re-lexing, and fixed false positives for `TypeVar` definitions using unpacked keywords (`UP040`, `UP046`, `UP047`).

### Breaking Changes
⚠️ **Preview Mode Impact:** For teams running Ruff with `--preview` enabled, the `security` rule category has been removed and 24 rules are now turned on by default. Configurations explicitly selecting the `security` category or expecting previous preview defaults will require updates to prevent unexpected lint failures.
---
**[astral-sh/uv 0.14.0](https://github.com/astral-sh/uv/releases/tag/0.14.0)**

### Summary
uv 0.14.0 stabilizes content-addressed caching by default, dramatically reducing disk usage across projects and index sources. It also switches macOS and Windows to system certificate stores by default and introduces stricter validation rules to improve security and reproducibility.

### Highlights
- **Content-Addressed Cache**: Wheels are now deduplicated by content, and identical files are shared via hardlinks where supported, cutting disk usage without needing a cache reset.
- **Native OS Certificates on macOS & Windows**: uv now uses system CA stores instead of bundled Mozilla certificates by default, improving corporate proxy compatibility and honoring immediate OS-level certificate revocations.
- **Enforced Index Download Limits**: Wheel and source distribution downloads now enforce advertised sizes as strict upper bounds to prevent stalled downloads and resource exhaustion.

### Breaking Changes
⚠️ **Multiple breaking changes are included in this release:**
- **Strict Wheel Structure**: Wheels with duplicate output paths or case-insensitive path collisions are now rejected (bypass temporarily with `UV_INSECURE_NO_ZIP_VALIDATION=1`).
- **System TLS by Default (macOS/Win)**: Network calls may fail if system stores lack root certificates; restore previous behavior using `--tls-ca-store bundled`.
- **Package Index Size Enforcement**: Downloads failing size caps will error unless configured with `ignore-file-sizes = true`.
- **`uv pip` Build Policies**: Commands now respect `UV_NO_BUILD` and `UV_NO_BINARY` variables.
- **Lockfile Downgrade Protection**: uv will refuse to downgrade `uv.lock` format revisions unless `--refresh` is passed.
- **Removed Deprecations**: Removed global `--isolated`, `--native-tls`, `uv init --virtual`, and the legacy tar backend.
---
**[unionai-oss/pandera v0.37.1](https://github.com/unionai-oss/pandera/releases/tag/v0.37.1)**

### Summary
Pandera v0.37.1 introduces pluggable, realistic data synthesis powered by Faker alongside new semantic string dtypes across pandas, polars, ibis, datafusion, and pyspark. This release also extends derived-column features to Polars, overhauls the documentation with interactive Pyodide examples, and bundles over 25 stability and schema-inference fixes.

### Highlights
* **Realistic Data Synthesis**: Generate realistic mock datasets using pluggable synthesis backends like Faker (`pip install 'pandera[strategy-faker]'`) paired with new semantic string dtypes (e.g., `pa.Email`, `pa.Name`, `pa.Country`) that satisfy standard column checks.
* **Polars Parity for Derived Columns**: Added Polars support for `ParsedColumn`, `ParsedField`, and the `pandera.decisions` API, matching capabilities previously introduced for pandas.
* **Revamped Interactive Documentation**: Migrated the docs site to Material for MkDocs, with many code examples now runnable directly in the browser via Pyodide.

### Breaking Changes
* **None relative to v0.36.0.** 
* *Note for yanked v0.37.0 users:* If you tested the yanked release, the `semantic=` argument on `Column`, `Field`, and `Index` was removed in favor of semantic string dtypes (e.g., `Series[pa.Name]`), `coerce_semantic` was replaced by `semantic_from_dtype`, and `SemanticType` enums `PHONE` and `POSTAL_CODE` were renamed to `PHONE_NUMBER` and `ZIP_CODE`.