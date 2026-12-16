# GitHub New Releases Report 2026-12-16

**[astral-sh/uv 0.13.16](https://github.com/astral-sh/uv/releases/tag/0.13.16)**

### Summary
uv `0.13.16` introduces resilient wheel installations without bundled `RECORD` files and adds support for the PEP 838 `python-version` field in `pyvenv.cfg`. The release also polishes diagnostic output formatting and addresses process termination edge cases across Unix and Windows.

### Highlights
* **Resilient Wheel Installation**: uv now automatically synthesizes a `RECORD` file from extracted files when installing malformed wheels missing one.
* **Process Interruption Stability**: Improved signal handling in `uv run` to cleanly manage child process exits during Ctrl-C on Unix and Ctrl+Break on Windows.
* **Refined Diagnostic Hints**: Streamlined terminal UX by nesting hints beneath warning chains, offering suggested `--from` flags in `uv tool run` warnings, and standardizing Python version pinning advice.

### Breaking Changes
None.