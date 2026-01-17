# Developer Guide

This page is for TD (Technical Directors) or Developers looking to maintain or extend the Ramses-Fusion plugin.

## Project Structure

- `Ramses-Fusion.py`: The entry point. Contains the `RamsesFusionApp` class (UI and high-level logic).
- `lib/fusion_host.py`: The bridge. Implements the `FusionHost` class, which inherits from `ramses.RamHost`.
- `lib/fusion_config.py`: The Lua parser. Contains `FusionConfig` for parsing and applying Saver node settings.
- `lib/ramses/`: The core Ramses Python API.
- `tests/`: A comprehensive test suite using `unittest` and `unittest.mock`.

## Running Tests

The project uses a mock Fusion environment to run tests without needing Fusion open.
To run the full suite:
1.  Open a terminal in the project root.
2.  Run the batch file: `run_tests.bat`
3.  Or use Python directly: `python -m unittest discover tests`

## Mocking the Fusion API

If you are writing new tests, refer to `tests/mocks.py`. It contains a `MockFusion` class that simulates:
- `UIManager` and `UIDispatcher`.
- Composition attributes and preferences.
- Tool (Node) creation and attribute management.

## UI Event Loop

The plugin uses Fusion's `bmd.UIDispatcher`. Note that `disp.RunLoop()` is blocking. To prevent Fusion from hanging if the daemon is slow:
- High-latency network calls (like fetching statuses for 100+ shots) are wrapped in `concurrent.futures.ThreadPoolExecutor`.
- The UI uses a "Header Refresh" logic that gates database queries based on the `currentFilePath`.

## Path Normalization

**CRITICAL:** Always use `self.ramses.host.normalizePath(path)` when dealing with file paths. This ensures all paths use forward slashes (`/`), which prevents character escaping issues in Fusion's Lua-based string handling.
