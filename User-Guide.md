# User Guide

This guide covers the daily workflows for artists using the Ramses-Fusion plugin.

## The Main Panel

The plugin interface is divided into five logical sections:

### 1. Project & Scene
- **Browse Shots / Tasks:** The "Switch Shot" wizard. Use this to find your assigned tasks. If a composition doesn't exist yet, it will offer to create one from a template or as a new empty file.
- **Sync Project Settings:** Applies the project's resolution, FPS, and frame range to your current comp. It also adds the `_PREVIEW` and `_FINAL` Saver nodes if they are missing.
- **Open Ramses Client:** Launches the external Ramses application for full production management.

### 2. Assets & Tools
- **Import Published:** Bring in assets or renders from other pipeline steps.
- **Replace Loader:** Swap the source of a selected Loader node with a different version or a new asset.
- **Save as Template:** Saves your current composition into the Step's template folder, making it available for others starting new shots in the same step.

### 3. Saving & Iteration
- **Save:** Overwrites your current version.
- **Incremental Save:** Saves a new version (e.g., `v001` -> `v002`).
- **Add Note:** Attach a descriptive comment to your current version in the Ramses database.
- **Version History / Restore:** Browse previous versions and roll back if needed.

### 4. Review & Publish
- **Create Preview:** Generates a movie file (usually ProRes 422) for supervisor review. The format can be customized via Step Configuration.
- **Update / Publish:** The final step. This increments your version, renders the final master output, and saves a backup of your `.comp` file to the publish directory.

### 5. Settings & Info
- **Step Configuration:** (Leads/Admins only) Configure YAML rules for rendering.
- **Plugin Settings:** Set paths for the Ramses executable and default start frames.

---

## Standard Workflow

### Starting a New Shot
1. Open the **Switch Shot** wizard.
2. Select your Project, Step, and Shot.
   - **Performance:** The wizard is optimized to load hundreds of shots nearly instantly.
   - **Smart Filtering:** By default, the list skips shots that are "Not Started" or "On Standby" in the database to keep your view clean.
3. If the shot is empty, select a template or "Empty Composition".
4. Click **OK**. The file will be created and saved automatically in the correct pipeline path, and its status will be auto-updated to **WIP**.

### Working and Iterating
- Use **Incremental Save** frequently.
- Before rendering, use **Sync Project Settings** to ensure your resolution and frame range match the database.
- If you need to communicate progress, use **Add Note**.

### Submitting for Review
1. Ensure your flow is connected to the `_PREVIEW` Saver node.
2. Click **Create Preview**.
3. Once the render is finished, you can use **Update / Publish** to change the status to "Review".

### Finalizing (Publishing)
1. Ensure your final output is connected to the `_FINAL` Saver node.
2. Click **Update / Publish**.
3. Select "Publish Final" and set the state to "Done" or "Approved".
4. The plugin will render the final master and backup your composition.
