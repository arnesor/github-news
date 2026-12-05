# GitHub New Releases Report 2026-12-05

**[astral-sh/uv 0.13.13](https://github.com/astral-sh/uv/releases/tag/0.13.13)**

### Summary
uv 0.13.13 introduces expanded proxy index capabilities and new WebAssembly target triples alongside important security and resolver fixes. This release focuses on safeguarding sensitive credentials in logs and smoothing package resolution with proxy configurations.

### Highlights
- **Credential Redaction & Auth Safeguards:** Automatically redacts CloudFront and Google Cloud Storage signing credentials in logs/errors, and prevents registries from requesting Sigstore signing tokens during trusted publishing.
- **Flexible Proxy Configurations (Preview):** Adds support for configuring proxy indexes via the `UV_PROXY_INDEX` environment variable, selecting upstreams via direct URLs in `proxy-for`, and retaining upstream URLs in `uv.lock`.
- **Wasm Target Expansion & Script Diagnostics:** Adds the `wasm32-pyemscripten_2026_0` target triple (with Pyodide 2025 aliasing) and delivers clearer inline-metadata hints for PEP 723 scripts referencing undeclared indexes.

### Breaking Changes
None. This is a backward-compatible patch release.