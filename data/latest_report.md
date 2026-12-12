# GitHub New Releases Report 2026-12-12

**[astral-sh/uv 0.13.15](https://github.com/astral-sh/uv/releases/tag/0.13.15)**

### Summary
uv 0.13.15 delivers improved network caching resilience alongside expanded support and build optimizations for managed Python runtimes. This release also resolves a security scoping issue with trusted publishing and attestation signing in `uv publish`.

### Highlights
- **Smarter Caching & Resilient Downloads**: Added support for weak ETags to revalidate cached responses without re-downloading data, and improved handling to safely restart interrupted wheel downloads if ETags mismatch or are missing.
- **Python Runtime Updates**: Added CPython 3.14.11 and 3.15.3, updated PyPy 3.12.15, and refreshed managed CPython 3.11–3.16 builds with pip 26.3.1 and consolidated OpenSSL libraries.
- **Publishing Security Fix**: Restricted `--allow-insecure-host` so it strictly applies to matching hosts during trusted publishing and attestation signing workflows.

### Breaking Changes
None.