# Assets and Loaders

Managing external media (renders, textures, caches) is a core part of the Ramses-Fusion pipeline. The plugin provides tools to ensure that assets are imported correctly, named logically, and easy to update.

## Importing Assets

When you use the **Import Published** button:
1.  **Selective Import:** You can select one or more files from your project's publish directories.
2.  **Smart Placement:** The plugin identifies your currently selected tool in the Fusion Flow and places the new Loaders directly below it. If multiple files are imported, they are staggered horizontally for better organization.
3.  **Automatic Naming:** Loaders are automatically renamed using the pattern `[ItemName]_[StepName]`. 
    - *Example:* If you import a render from the `Animation` step for shot `SH010`, the node will be named `SH010_Animation`.
    - *Safety:* If a node with that name already exists, the plugin appends a numeric suffix (e.g., `SH010_Animation_1`).
4.  **Timeline Alignment:** The `Global In` time of the Loader is automatically set to your project's **Comp Start Frame** (defined in Plugin Settings).
5.  **Sequence Collapsing:** Selecting the frames of an image sequence creates **one** Loader (pointed at the first frame — Fusion loads the whole sequence from it), never one per frame. Pipeline sidecar files (`.ramses_complete`, `_ramses_data.json`) are skipped automatically.

> [!NOTE]
> **Tracking data (.comp files):** If you import a published `.comp` file (e.g. tracking data exported by Ramses-Syntheyes), the plugin **merges its nodes into your current composition** instead of creating a Loader — a Loader cannot load a `.comp` file.

## Outdated Loader Detection

The plugin continuously watches your Loaders for newer published versions:

- Every time the composition path changes (or the header is refreshed), each Loader pointing into a `_published` folder is compared against the **latest published version** of that asset.
- **Outdated Loaders turn orange** in the flow, and their node comment names the newer version (e.g. "New version available: 003_OK").
- The context header shows a count of outdated inputs so you notice without scanning the flow.
- Up-to-date Loaders get their default tile color back automatically.

## Replacing and Updating

The **Replace Loader** tool allows you to swap the content of an existing Loader while preserving its position and connections in the flow.

- **How to use:** Select a Loader node and click **Replace Loader**. Select the new file, and the node's `Clip` path will be updated.
- **Smart Update:** If the selected Loader is an outdated Ramses asset, the plugin offers the latest published version directly.
- **Naming Logic:** If the node still has a generic name (like `Loader1`), the plugin will automatically rename it to match the new asset's identity.

## Versioning and the "Retrieve" Tool

The **Version History / Restore** button is your time machine for the current composition.

![Version History](images/version_history_restore.png)

- It scans the working directory for all versions of your current file.
- It displays a list showing the filename and the **Artist Note** extracted from the file's metadata.
- Selecting a version will close your current composition and open the selected iteration.

## Best Practices
- **Stay Connected:** Always keep your Loaders organized. Use the **Replace** tool instead of deleting and re-importing to keep your flow tidy.
- **Check Metadata:** Use the "Add Note" feature when saving so that when you (or a lead) use the **Retrieve** tool later, the version history is easy to understand.
