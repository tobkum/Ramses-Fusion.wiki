# Technical Details

This page documents the internal mechanics of the Ramses-Fusion integration.

## Architecture

Ramses-Fusion is built on three layers:

1.  **Ramses API (`ramses` lib):** The core library communicating with the Ramses Daemon.
2.  **Fusion Host (`fusion_host.py`):** A specialized implementation of the `RamHost` class. It translates pipeline commands (Save, Open, Render) into Fusion-specific actions.
3.  **Application Controller (`Ramses-Fusion.py`):** Manages the UI state and orchestrates workflows between the user and the Host.

## Metadata Persistence

The plugin ensures that every composition "knows" where it belongs. It embeds Ramses UUIDs into the Fusion composition metadata using `comp.SetData()`:

- `Ramses.ItemUUID`: The unique ID of the Shot or Asset.
- `Ramses.ProjectUUID`: The unique ID of the Project.

This metadata is checked against the active Ramses Client project every time the UI refreshes. If the UUIDs don't match, the panel displays a **PROJECT MISMATCH** warning.

## Validation & Sequence Overrides

When performing a **Scene Setup** or **Publish Validation**, the plugin follows a specific hierarchy for technical settings:
1.  **Sequence Settings:** If the item is a Shot, the plugin first checks its parent Sequence for resolution, FPS, and Pixel Aspect Ratio overrides.
2.  **Project Settings:** If no sequence override exists, it falls back to the global Project settings.
3.  **Local Settings:** The plugin's own settings (e.g., "Comp Start Frame") are used to determine timeline offsets.

## UI Header Logic

The "Hero" header in the panel provides real-time status:
- **Priority:** Displays suffixes based on Ramses priority levels:
  - `!` (Yellow) for Priority 1.
  - `!!` (Orange) for Priority 2 (Urgent).
  - `!!!` (Red) for Priority 3+ (Critical).
- **Status Badges:** Shows the `shortName` of the current state (e.g., "WIP", "REV") using the exact color defined in the Ramses database.

## Role-Based Access Control

The **Step Configuration** (YAML settings) is protected to prevent accidental pipeline changes:
- It is **enabled** for users with the `LEAD` role or higher.
- It is **automatically enabled** for all users if the system detects it is a "Single User" environment (only one user exists in the Ramses database).
- It is **disabled** for standard artists in multi-user studio environments.
