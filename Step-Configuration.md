# Step Configuration

Ramses-Fusion allows for deep automation through YAML-based configurations stored at the **Pipeline Step** level.

## The Config Wizard

Instead of writing YAML by hand, you can use the **Fusion Render Wizard**:
1. Open **Step Configuration** from the main panel.
2. Click **Fusion Render Wizard...**.
3. In Fusion, configure a **Saver** node exactly how you want it (Format, Compression, etc.).
4. Select the Saver node and press **Ctrl+C**.
5. Paste the text into the wizard. The parser specifically looks for the `Inputs = { ... }` block in the clipboard data.
6. Click **Generate Config**.

<img src="images/render_wizard_pasted.png" alt="Fusion Render Wizard" width="800">

### Internal Parser Logic
The wizard uses a specialized, stack-based Lua parser designed specifically for Fusion's data structures:
- **Unwrapping:** It automatically unwraps `FuID { ... }` and `Number { Value = ... }` structures into native YAML values.
- **Flattening:** It strips nested table structures to create clean key-value pairs that the plugin can directly apply back to Fusion nodes.
- **Comment Stripping:** It ignores Lua comments (`--`) within the pasted data.

## Supported Formats
The plugin includes a built-in `EXTENSION_MAP` that handles the most common VFX formats, automatically determining if they should be treated as **Image Sequences** or **Movie Files**:

| Format ID | Extension | Type |
| :--- | :--- | :--- |
| `OpenEXRFormat` | `.exr` | Sequence |
| `QuickTimeMovies` | `.mov` | Movie |
| `DPXFormat` | `.dpx` | Sequence |
| `TiffFormat` | `.tif` | Sequence |
| `PngFormat` | `.png` | Sequence |
| `JpegFormat` | `.jpg` | Sequence |
| `MXFFormat` | `.mxf` | Movie |
| `TargaFormat` | `.tga` | Sequence |
| `CineonFormat` | `.cin` | Sequence |
| `SGIFormat` | `.sgi` | Sequence |
| `AVIFormat` | `.avi` | Movie |
| `BMPFormat` | `.bmp` | Sequence |
| `PhotoshopFormat` | `.psd` | Sequence |
| `SoftimageFormat` | `.pic` | Sequence |
| `MayaFormat` | `.iff` | Sequence |
| `Jpeg2000Format` | `.jp2` | Sequence |

## YAML Key Features

### Image Sequences vs. Movies
If `image_sequence` is set to `true`:
- The plugin automatically creates a subfolder named after the file (e.g., `Shot_v001/`).
- The render is saved inside this folder to keep the root directory clean.
- **Frame Padding:** Filenames are automatically padded with zeroes (e.g., `Shot_v001.0001.exr`). The padding length is calculated based on the total frame range (minimum 4 digits).
- This is automatically suggested by the Wizard for formats like **EXR**, **DPX**, or **PNG**.

### Automated Property Flattening
The wizard flattens complex Fusion input IDs into simple keys. For example, if you paste a QuickTime saver, it extracts:
`QuickTimeMovies.Compression: Apple ProRes 422_apcn`
instead of requiring the user to know the internal attribute string.
