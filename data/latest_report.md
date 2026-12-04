# GitHub New Releases Report 2026-12-04

**[marimo-team/marimo 0.26.1](https://github.com/marimo-team/marimo/releases/tag/0.26.1)**

### Summary
Marimo 0.26.1 delivers a massive performance overhaul across the kernel, editor, and server, allowing 500-cell notebooks to open up to 5x faster. This update also introduces agent pairing support for Antigravity alongside important security, execution, and state stability fixes.

### Highlights
* **Dramatic Performance Boost**: Features over 40 optimizations—including lazy editor mounting, deferred imports, and optimized graph traversal—cutting notebook load times in half and drastically speeding up cell execution, saving, and scrolling.
* **Antigravity Agent Pairing**: Integrates Antigravity into `marimo pair connect`, allowing notebook messages to be sent directly to Antigravity sessions in the `agy` CLI, desktop app, and IDE.
* **Security & Execution Fixes**: Blocks unauthorized host WebSocket requests to prevent source code leaks in run-mounted apps, resolves autosave overwrites during external file edits (`--watch`), and ensures `@mo.cache` retains cached values across cell reruns.

### Breaking Changes
None. This is a backward-compatible release.