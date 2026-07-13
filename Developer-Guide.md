# Developer Guide

This page is for TD (Technical Directors) or Developers looking to maintain or extend the Ramses-Fusion plugin.

## Project Structure

- `Ramses-Fusion.py`: The entry point. Contains the `RamsesFusionApp` class (UI and high-level logic).
- `lib/fusion_host.py`: The bridge. Implements the `FusionHost` class, which inherits from `ramses.RamHost`.
- `lib/fusion_config.py`: The Lua parser. Contains `FusionConfig` for parsing and applying Saver node settings.
- `lib/ramses/`: The core Ramses Python API. **Do not modify these files.**
- `tests/`: A comprehensive test suite using `unittest` and `unittest.mock`.

## Module Exports

Both main modules define `__all__` for clear public API boundaries:

```python
# fusion_host.py
__all__ = ["FusionHost"]

# fusion_config.py
__all__ = ["FusionConfig"]
```

### Render Format Constants

`fusion_host.py` exports constants for standardized render formats:

```python
FORMAT_QUICKTIME = "QuickTimeMovies"
CODEC_PRORES_422 = "Apple ProRes 422_apcn"      # Preview default
CODEC_PRORES_422_HQ = "Apple ProRes 422 HQ_apch"  # Final default
```

Use these constants instead of hardcoding strings when extending render functionality.

## Running Tests

The project uses a mock Fusion environment to run tests without needing Fusion open.

**Requirements:** Python 3.9+ (tested with 3.10, 3.11, 3.14)

To run the full suite:
1.  Open a terminal in the project root.
2.  Run the batch file: `run_tests.bat` (Windows)
3.  Or use Python directly: `python -m unittest discover tests -v`

All tests must pass (121 at the time of writing). If any fail, check for missing dependencies or Python version issues.

## Mocking the Fusion API

If you are writing new tests, refer to `tests/mocks.py`. It contains a `MockFusion` class that simulates:
- `UIManager` and `UIDispatcher`.
- Composition attributes and preferences.
- Tool (Node) creation and attribute management.

## UI Event Loop

The plugin uses Fusion's `bmd.UIDispatcher`. Note that `disp.RunLoop()` is blocking. 

### The `@requires_connection` Decorator
To ensure robustness, almost all UI event handlers are wrapped with the `@requires_connection` decorator.
- **Function:** It checks if the Ramses Daemon is online before executing the wrapped function.
- **Behavior:** If the connection is lost, it automatically attempts a silent reconnect. If that fails, it shows a "Connection Lost" error and prevents the action from proceeding.
- **Benefits:** This eliminated over 200 lines of repetitive check-and-return logic throughout `Ramses-Fusion.py`.

## Architectural Decisions

### Monkey-Patching Strategy
Located at the top of `lib/fusion_host.py`, the monkey-patching block is used to fix upstream bugs in the `ramses` library. This is preferred over shipping a modified version of the library as it makes updates easier to track. 
- **Targeted fixes:** Robust identity matching (Windows), metadata preservation, thread-safe socket communication, state propagation during publish, and "dry" path resolution (no auto-folder creation).
- **Implementation:** Replaces static methods and private class attributes using standard Python attribute assignment.

### Synchronous File Operations
While the Ramses API supports background threading for file copies, Ramses-Fusion **disables** this. In a high-stakes publish environment, it is critical that the plugin waits for the file to be fully written and verified before updating the database status. Synchronous operations prevent "Ghost Publishes" where the status changes but the file is still being moved.

## Threading and Latency
High-latency network calls (like fetching statuses for 100+ shots) are wrapped in `concurrent.futures.ThreadPoolExecutor`.
- The UI uses a "Header Refresh" logic that gates database queries based on the `currentFilePath`.

## Path Normalization

**CRITICAL:** Always use `self.ramses.host.normalizePath(path)` when dealing with file paths. This ensures all paths use forward slashes (`/`), which prevents character escaping issues in Fusion's Lua-based string handling.
