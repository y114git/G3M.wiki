# 🔄 **DELTAHUB** - Deltamod Compatibility Guide

To streamline the modding experience for both users and creators, DELTAHUB now features built-in compatibility with the **Deltamod** format. This means you can install many existing Deltamod mods directly through the launcher, which will handle the conversion process automatically.

This guide explains how this compatibility works, what formats are supported, and what mod creators should know.

---

## 📖 Table of Contents

1. [How It Works: Automatic Conversion](#-how-it-works-automatic-conversion)
2. [Supported Installation Methods](#-supported-installation-methods)
3. [For Mod Creators: Ensuring Compatibility](#-for-mod-creators-ensuring-compatibility)

---

## 🔍 How It Works: Automatic Conversion

At its core, DELTAHUB works by converting Deltamod packages into its native format on the fly. When you add a Deltamod (either as an archive or a folder), the launcher:

1. **Reads Metadata:** It parses `_deltamodInfo.json` to get the mod's name, author, version, and other details.
2. **Analyzes Patches:** It reads `modding.xml` to understand which files belong to which chapter and how they should be applied (e.g., as an xdelta patch or a direct file replacement).
3. **Creates a DELTAHUB Package:** It reorganizes the files into the standard DELTAHUB mod structure (with separate folders for each chapter) and generates a `mod_config.json` file that the launcher can understand.
4. **Installs the Mod:** The newly converted mod appears in your library just like any other native DELTAHUB mod.

This entire process is automatic and requires no extra steps from the user.

---

## 📦 Supported Installation Methods

You can install Deltamod mods in several ways.

### Method 1: Manual Installation (Archives & Folders)

You can place Deltamod packages directly into the DELTAHUB mods folder:

- **Windows:** `%LOCALAPPDATA%\DELTAHUB\mods`
- **macOS:** `~/Library/Application Support/DELTAHUB/mods`
- **Linux:** `~/.local/share/DELTAHUB/mods`

The following formats are automatically detected and converted the next time you refresh or restart the launcher:

- **Archives:** `.zip`, `.7z`, `.rar`, `.tar.gz`, `.lzma`
- **Folders:** An unzipped folder containing the `_deltamodInfo.json` and `modding.xml` files.

The archive or folder must contain the Deltamod files at its root, like this:

```text
my-deltamod/
├── _deltamodInfo.json
├── modding.xml
├── _icon.png (optional)
└── (patch files like .xdelta or .win)
```

### Method 2: One-Click Install (`deltahub://`)

DELTAHUB supports `deltahub://` URLs for installing Deltamod mods, making it easy to integrate with sites like GameBanana.

#### Format: Direct Link to Archive

This is the simplest format. The URL points directly to a supported archive file.

```text
deltahub://https://example.com/path/to/deltamod.zip
```

When you click a link like this, DELTAHUB will:

1. Download `deltamod.zip`.
2. Extract it to a temporary location.
3. Verify it's a valid Deltamod by looking for `_deltamodInfo.json`.
4. Convert and install it.

**Note:** DELTAHUB will first attempt to install the archive as a plugin (if it contains `plugin_init.py`). If that fails, it will attempt to install it as a Deltamod or DELTAHUB mod.

### Method 3: Deltamod Redirect Archive

This format is designed for platforms that might serve a small "downloader" file first. The `deltahub://` link points to a small archive (e.g., a `.zip` file) that acts as a redirect.

```text
deltahub://https://example.com/path/to/deltamod-redirect.zip
```

This redirect archive must contain **only one file**: `mod_config.json`.

**Structure of `deltamod-redirect.zip`:**

```text
deltamod-redirect.zip/
└── mod_config.json
```

**Contents of `mod_config.json`:**

```json
{
  "dm_url": "https://actual-mod-download-link.com/the-real-deltamod.zip"
}
```

When you click a link like this, DELTAHUB will:

1. Download the initial `deltamod-redirect.zip`.
2. Unpack it and read the `mod_config.json`.
3. Find the `"dm_url"` and download the final mod archive (`the-real-mod.zip`) from that new URL.
4. Proceed to convert and install the final mod archive.

---

## 👨‍💻 For Mod Creators: Ensuring Compatibility

To ensure your Deltamod works perfectly with DELTAHUB, follow the official **Deltamod Standard**.

### Key Files

- **`_deltamodInfo.json`**: This is crucial. DELTAHUB uses this for the mod's name, author, description, etc.
  - The `packageID` is highly recommended. DELTAHUB will use it to create a unique folder for your mod, preventing conflicts with other mods that might have the same name. If it's missing or invalid (`und.und.und`), a unique ID will be generated.
  - DELTAHUB-specific fields like `url` (link to your mod page) and `tags` will enhance how your mod is displayed in the launcher.

- **`modding.xml`**: DELTAHUB correctly interprets the `to`, `patch`, and `type` attributes.
  - The `to` path is used to determine the correct chapter folder (e.g., a path containing `chapter3_windows` will place the file in the `chapter_3` folder).

- **Icon**: DELTAHUB supports multiple ways to specify your mod's icon:
  - **`mod_config.json` `icon` field**: You can specify an icon using the `icon` field in `mod_config.json`. This can be:
    - A direct URL (e.g., `"https://example.com/icon.png"`)
    - A relative path within the mod folder (e.g., `"icon.png"` or `"icons/icon.png"`)
    - **Absolute paths are not allowed** for security reasons
  - **`_icon.png`**: For backward compatibility, if the `icon` field is not specified or the specified icon cannot be loaded, DELTAHUB will look for `_icon.png` in the mod folder. It should be a 1:1 aspect ratio image.

By adhering to the standard, your mod will be seamlessly compatible with both Deltamod and DELTAHUB, reaching a wider audience without any extra work.

---

## 🔧 Technical Details

### Conversion Process

1. **Detection:** DELTAHUB scans the mods directory for archives or folders containing `_deltamodInfo.json`.
2. **Parsing:** The `_deltamodInfo.json` file is parsed to extract mod metadata (name, author, version, etc.).
3. **File Analysis:** The `modding.xml` file is read to determine which files belong to which chapters and how they should be applied.
4. **Reorganization:** Files are reorganized into DELTAHUB's standard structure (separate folders for each chapter).
5. **Config Generation:** A `mod_config.json` file is generated with all the necessary information for DELTAHUB to manage the mod.
6. **Cleanup:** Original Deltamod archives are removed after successful conversion.

### Supported Archive Formats

DELTAHUB supports the following archive formats for Deltamod installation:

- `.zip` - Standard ZIP archives
- `.7z` - 7-Zip archives
- `.rar` - RAR archives
- `.tar.gz` - TAR.GZ compressed archives
- `.lzma` - LZMA compressed archives

### Chapter Detection

DELTAHUB automatically detects which chapter a file belongs to by analyzing the `to` path in `modding.xml`:

- Paths containing `chapter1_`, `chapter2_`, etc. are mapped to the corresponding chapter folder.
- Paths containing `demo` are mapped to the demo chapter.
- Paths in the root game directory are mapped to the universal/menu slot.

### File Type Handling

DELTAHUB correctly handles different file types specified in `modding.xml`:

- **Patches (`.xdelta`, `.vcdiff`, `.csx`):** Applied as patches to the original game files.
- **Direct files (`.win`, `.ios`, etc.):** Copied directly to the target location.
- **Additional files:** Extracted from archives and placed in the appropriate chapter folders.

---

## ❓ FAQ

**Q: Will my Deltamod work exactly the same in DELTAHUB?**  
A: Yes! DELTAHUB converts Deltamod packages to its native format while preserving all functionality. The conversion is transparent to the end user.

**Q: Do I need to modify my Deltamod for DELTAHUB compatibility?**  
A: No. If your Deltamod follows the official Deltamod Standard, it should work automatically with DELTAHUB.

**Q: Can I distribute my mod as both a Deltamod and a DELTAHUB mod?**  
A: Yes! You can distribute your mod in either format, or both. DELTAHUB will handle the conversion automatically if users install the Deltamod version.

**Q: What happens if my Deltamod doesn't have a `packageID`?**  
A: DELTAHUB will generate a unique ID for your mod to prevent conflicts with other mods that might have the same name.

**Q: Can I use DELTAHUB-specific features in a Deltamod?**  
A: While DELTAHUB will convert your Deltamod to its native format, to use DELTAHUB-specific features (like tags, screenshots, etc.), you should create the mod directly in DELTAHUB or add these fields to your `_deltamodInfo.json` file.
