# Welcome to the Ramses-Fusion Wiki

**Ramses-Fusion** is an advanced, third-party pipeline integration between [Ramses](https://ramses.overmind-studios.de) and Blackmagic Fusion. It provides a specialized toolset to manage your compositions, assets, and renders directly within the Fusion interface.

<img src="images/main_panel_full.png" alt="Ramses-Fusion Main Panel" width="300">

## Quick Links

- [User Guide](User-Guide): Learn how to use the plugin for daily tasks.
- [Assets and Loaders](Assets-and-Loaders): Working with external media and versioning.
- [Step Configuration](Step-Configuration): Details on YAML-based automation and the Render Wizard.
- [Technical Details](Technical-Details): Architecture, metadata, and path resolution.
- [Developer Guide](Developer-Guide): Running tests and project structure.
- [Troubleshooting](Troubleshooting): Common issues and solutions.

## Installation

1.  Ensure you have the **Ramses Client** application installed and running.
2.  Locate the `Ramses-Fusion` folder inside this repository (the one containing `Ramses-Fusion.py`).
3.  Copy this folder to your Fusion Scripts directory:
    - **Windows:** `%AppData%\Blackmagic Design\Fusion\Scripts\Comp\Ramses-Fusion`
    - **macOS:** `~/Library/Application Support/Blackmagic Design/Fusion/Scripts/Comp/Ramses-Fusion`
    - **Linux:** `~/.local/share/BlackmagicDesign/Fusion/Scripts/Comp/Ramses-Fusion`
    - *Note: Ensure the path ends with `.../Scripts/Comp/Ramses-Fusion/Ramses-Fusion.py`.*
4.  Launch Fusion.
5.  Open the plugin from the menu: `Workspace -> Scripts -> Ramses-Fusion`.

## Main Features

- **Project Navigation:** Switch shots and tasks without leaving Fusion.
- **Scene Setup:** Automatic synchronization of resolution, framerate, and frame ranges.
- **Iteration:** Save versions, add notes, and restore previous iterations.
- **Technical Validation:** Automatic checks for resolution and range mismatches before publishing.
- **Integrated Rendering:** Automated Preview and Final renders with standardized codecs.
- **Client-Ready Deliverables:** Client naming from the ingested source media, and optional source-plate frame numbering for sequence deliveries.
- **Pipeline Automation:** Step-specific YAML configurations for render formats and paths.
