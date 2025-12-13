# 🍕 **DELTAHUB** - PizzaOven Compatibility Guide

DELTAHUB supports automatic conversion of **PizzaOven** mods for Pizza Tower. PizzaOven is a modding tool specifically designed for Pizza Tower, and DELTAHUB can automatically convert PizzaOven mods to its native format. Unlike Deltamod compatibility, which converts external mods to DELTAHUB's standard structure, PizzaOven mods are converted to a special `pizzaoven` format that preserves the original PizzaOven mod structure.

This guide explains how PizzaOven compatibility works, how the `pizzaoven` format differs from standard DELTAHUB mods, and what mod creators should know.

---

## 📖 Table of Contents

1. [How PizzaOven Conversion Works](#-how-pizzaoven-conversion-works)
2. [The PizzaOven Format in DELTAHUB](#-the-pizzaoven-format-in-deltahub)
3. [Supported Installation Methods](#-supported-installation-methods)
4. [Differences from Standard DELTAHUB Mods](#-differences-from-standard-deltahub-mods)
5. [Technical Details](#-technical-details)

---

## 🔍 How PizzaOven Conversion Works

When you import a PizzaOven mod (as an archive or folder), DELTAHUB:

1. **Detects the format:** DELTAHUB scans the archive or folder for PizzaOven structure. It looks for:
   - A `pizzaoven` folder containing mod files
   - Pizza Tower game files (`data.win`, `PizzaTower.exe`, `game.ios`, `.xdelta`, `.bank`, `.dll`, `.mp4`) in the root or subdirectories
   - A `pizzaoven.zip` or similar archive file
2. **Normalizes structure:** The mod structure is normalized to ensure all mod files are in a `pizzaoven` folder.
3. **Creates mod config:** A `mod_config.json` file is generated with `game: 'pizzaoven'` and mod metadata.
4. **Installs the mod:** The converted mod appears in your library with the `pizzaoven` format, ready to use with Pizza Tower.

**Important:** Unlike Deltamod conversion, PizzaOven mods are not converted to DELTAHUB's standard structure. Instead, they maintain their original structure in a `pizzaoven` folder, and DELTAHUB uses a special application mechanism for these mods.

---

## 📦 The PizzaOven Format in DELTAHUB

To support PizzaOven mods, DELTAHUB uses a special internal format called `pizzaoven`. This format was specifically created to preserve PizzaOven mod functionality while integrating with DELTAHUB's mod management system.

### Format Structure

When a PizzaOven mod is converted to DELTAHUB format, it has this structure:

```text
mod_folder/
├── mod_config.json
├── _icon.png (optional)
└── pizzaoven/
    ├── data.win (optional)
    ├── *.xdelta (optional)
    ├── *.bank (optional)
    ├── *.dll (optional)
    ├── *.mp4 (optional)
    └── (other Pizza Tower mod files)
```

### Key Characteristics

- **`game: 'pizzaoven'` in `mod_config.json`:** This marks the mod as a PizzaOven format mod.
- **Files in `pizzaoven/` folder:** All mod files are stored in a dedicated `pizzaoven` subfolder, preserving the original PizzaOven mod structure.
- **Empty `files` object:** Unlike standard DELTAHUB mods, PizzaOven format mods typically have an empty `files` object in `mod_config.json`. The mod's files are applied directly from the `pizzaoven` folder.
- **Direct application:** PizzaOven mods are applied using a special mechanism (`_apply_pizzaoven_mod`) that differs from the standard multi-mod merging process used for DELTARUNE/UNDERTALE mods.

### Example `mod_config.json`

```json
{
  "is_local_mod": true,
  "key": "unique-mod-key",
  "created_date": "01.01.24 12:00",
  "is_available_on_server": false,
  "name": "My PizzaOven Mod",
  "version": "1.0.0",
  "author": "Mod Author",
  "game": "pizzaoven",
  "files": {},
  "tags": []
}
```

---

## 📥 Supported Installation Methods

PizzaOven mods can be installed using several methods:

### Method 1: Manual Installation (Archives & Folders)

Place PizzaOven archives or folders in the DELTAHUB mods directory:

- **Windows:** `%LOCALAPPDATA%\DELTAHUB\mods`
- **macOS:** `~/Library/Application Support/DELTAHUB/mods`
- **Linux:** `~/.local/share/DELTAHUB/mods`

DELTAHUB will automatically detect and convert them on the next refresh or restart.

### Method 2: Import from File

1. Use the **"Import Mods"** feature in DELTAHUB
2. Select **"Directly"** (import from file)
3. Choose a PizzaOven archive (`.zip`, `.7z`, `.rar`, `.tar.gz`, `.lzma`)
4. DELTAHUB will automatically detect the PizzaOven format and convert it

### Method 3: Import from URL

1. Use the **"Import Mods"** feature
2. Select **"By URL"**
3. Enter a direct download link to a PizzaOven archive
4. DELTAHUB will download and convert it automatically

### Method 4: GameBanana Integration

Install PizzaOven mods directly from GameBanana if they are marked with the PizzaOven tool ID. DELTAHUB will automatically detect and convert them during installation.

### Method 5: One-Click Install (`deltahub://`)

PizzaOven mods support one-click installation via `deltahub://` URLs:

```text
deltahub://https://example.com/path/to/pizzaoven-mod.zip
```

---

## 🔄 Differences from Standard DELTAHUB Mods

The `pizzaoven` format differs significantly from standard DELTAHUB mods:

| Feature | Standard DELTAHUB Mods | PizzaOven Format Mods |
|---------|----------------------|---------------------|
| **Structure** | Chapter-based folders (`chapter_0/`, `chapter_1/`, etc.) | Single `pizzaoven/` folder |
| **Game field** | `deltarune`, `undertale`, `undertaleyellow`, `pizzatower` | `pizzaoven` |
| **File organization** | Files organized by chapter | All files in `pizzaoven/` folder |
| **Application method** | Standard multi-mod merging | Special `_apply_pizzaoven_mod` mechanism |
| **Files in config** | `files` object contains chapter data | `files` object is typically empty |
| **Mod compatibility** | Can be merged with other mods using priority | Applied directly to `data.win` before other mods |

### Why a Separate Format?

PizzaOven uses a different modding approach than DELTARUNE/UNDERTALE mods. Pizza Tower mods often modify files directly and don't follow a chapter-based structure. The `pizzaoven` format was created to:

1. **Preserve compatibility:** Maintain compatibility with existing PizzaOven mods
2. **Preserve structure:** Keep the original PizzaOven mod file organization
3. **Enable special handling:** Allow DELTAHUB to apply PizzaOven mods using the appropriate mechanism for Pizza Tower

---

## 🔧 Technical Details

### Detection Process

DELTAHUB detects PizzaOven mods by:

1. Checking for a `pizzaoven` folder in the archive or directory
2. Looking for a `pizzaoven.zip` or similar archive file
3. Scanning for Pizza Tower game files (`.win`, `.xdelta`, `.bank`, `.dll`, `.mp4`, etc.) in the root or subdirectories

### Normalization Process

When a PizzaOven mod is detected, DELTAHUB normalizes its structure:

1. If mod files are in the root directory, they are moved into a `pizzaoven` folder
2. If a `pizzaoven.zip` archive is found, it is extracted to a `pizzaoven` folder
3. The normalized structure is then copied to the DELTAHUB mods directory

### Application Mechanism

When applying PizzaOven mods during game launch:

1. **Special handling:** PizzaOven mods are identified and processed separately from standard mods
2. **Direct application:** Files from the `pizzaoven/` folder are applied directly to the game's `data.win` file
3. **File overwriting:** `.xdelta` patches, direct file replacements, and other Pizza Tower-specific files are handled by the special `_apply_pizzaoven_mod` function
4. **Integration:** After PizzaOven mods are applied, the modified `data.win` can be used by subsequent standard mod merging processes if needed

### Supported File Types

DELTAHUB supports the following Pizza Tower file types in PizzaOven mods:

- **`.xdelta`** - XDelta patch files
- **`.win`** - GameMaker data files
- **`.bank`** - Audio bank files
- **`.dll`** - Dynamic library files
- **`.mp4`** - Video files
- **Other Pizza Tower assets** - Any files used by Pizza Tower mods

---

## 👨‍💻 For Mod Creators

### Creating PizzaOven Mods Compatible with DELTAHUB

To ensure your PizzaOven mod works with DELTAHUB:

1. **Standard PizzaOven structure:** Use the standard PizzaOven mod structure (files in a `pizzaoven` folder or archive)
2. **Clear organization:** Keep all mod files organized in the `pizzaoven` folder
3. **Valid files:** Ensure your mod files are valid Pizza Tower game files or patches

### Converting Existing PizzaOven Mods

If you have an existing PizzaOven mod:

1. **Archive structure:** Your mod should have a `pizzaoven` folder or `pizzaoven.zip` archive
2. **Install via DELTAHUB:** Simply import it through DELTAHUB - the conversion is automatic
3. **Manual conversion:** If needed, you can manually create a DELTAHUB `pizzaoven` format mod by:
   - Creating a folder in the DELTAHUB mods directory
   - Placing a `mod_config.json` with `"game": "pizzaoven"`
   - Creating a `pizzaoven/` subfolder with your mod files

---

## ❓ FAQ

**Q: Does DELTAHUB support PizzaOven mods?**  
A: Yes! DELTAHUB automatically detects and converts PizzaOven mods for Pizza Tower. You can install PizzaOven mods using the same methods as other mod formats.

**Q: How is PizzaOven format different from standard DELTAHUB mods?**  
A: PizzaOven format mods use a `pizzaoven` folder structure and are applied using a special mechanism. They are marked with `game: 'pizzaoven'` in the mod config and don't use chapter-based file organization.

**Q: Can I create PizzaOven format mods directly in DELTAHUB?**  
A: While DELTAHUB can convert PizzaOven mods automatically, you can also manually create `pizzaoven` format mods by setting `game: 'pizzaoven'` and organizing files in a `pizzaoven/` folder.

**Q: Do PizzaOven mods work with the standard mod merging system?**  
A: PizzaOven mods use a special application mechanism that differs from standard multi-mod merging. They are applied directly to `data.win` before the standard merging process.

**Q: Can I convert a PizzaOven mod to standard DELTAHUB format?**  
A: PizzaOven mods are designed to work with the `pizzaoven` format. Converting them to standard format would require reorganizing files into a chapter-based structure, which may not be appropriate for Pizza Tower mods.

**Q: Are PizzaOven mods compatible with DELTARUNE/UNDERTALE mods?**  
A: No. PizzaOven mods are specifically for Pizza Tower, while DELTARUNE/UNDERTALE mods use different formats. However, you can have both types of mods installed in DELTAHUB for their respective games.

