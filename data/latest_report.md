# GitHub New Releases Report 2026-12-02

**[astral-sh/uv 0.13.12](https://github.com/astral-sh/uv/releases/tag/0.13.12)**

### Summary
uv 0.13.12 delivers updated OpenSSL dependencies across managed CPython installations alongside stricter handling for dynamic local package overrides. It also addresses documentation formatting to prevent shell redirection pitfalls when using version specifiers.

### Highlights
- **OpenSSL Security Bump**: Updated the latest managed CPython 3.11 through 3.16 builds to include OpenSSL 3.5.10.
- **Dynamic Package Override Handling (Preview)**: Adds warnings when version-scoped overrides or exclusions target dynamic local packages, with support for rejecting them via `reject-dynamic-version-exact`.
- **Docs Shell Syntax Fix**: Quoted version specifiers across documentation shell commands to prevent shells from misinterpreting `>` as stream redirection.

### Breaking Changes
None.