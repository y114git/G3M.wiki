# 📚 **DELTAHUB** Modder's Guide

Welcome to the comprehensive guide for creating, editing, and distributing mods through **DELTAHUB**! This document will help you understand how the modding system works, which files and links you need, and how to properly manage your modding projects.

---

## 📖 Table of Contents

- [📚 **DELTAHUB** Modder's Guide](#-deltahub-modders-guide)
  - [📖 Table of Contents](#-table-of-contents)
  - [⚙️ Basics: Local vs. Public Mods](#️-basics-local-vs-public-mods)
    - [Local Mods](#local-mods)
    - [Public Mods](#public-mods)
  - [🛠️ Creating and Editing a Mod](#️-creating-and-editing-a-mod)
    - [Main Fields](#main-fields)
  - [🧩 Managing Mod Files](#-managing-mod-files)
    - [File Types](#file-types)
  - [🔄 Patching System (XDELTA)](#-patching-system-xdelta)
  - [🔗 Link Requirements (Public Mods)](#-link-requirements-public-mods)
  - [🔄 Mod Updates](#-mod-updates)
    - [How to Make DELTAHUB Update a File?](#how-to-make-deltahub-update-a-file)
    - [What Exactly Gets Updated?](#what-exactly-gets-updated)
  - [🔑 Editing and Support](#-editing-and-support)
  - [🔗 One-Click Install (`deltahub://`)](#-one-click-install-deltahub)
    - [Preparing the Mod Archive](#preparing-the-mod-archive)
      - [The Easiest Method (Recommended)](#the-easiest-method-recommended)
      - [Manual Archive Structure](#manual-archive-structure)
      - [`mod_config.json` Essentials for External Download](#mod_configjson-essentials-for-external-download)
    - [Link Variants](#link-variants)
  - [🛡️ General File Handling Principle](#️-general-file-handling-principle)
  - [✅ Verification](#-verification)
  - [🎯 Detailed File Replacement Process](#-detailed-file-replacement-process)
    - [Where Are Files Uploaded?](#where-are-files-uploaded)
    - [How Does the Replacement Happen?](#how-does-the-replacement-happen)
      - [Data Files](#data-files)
      - [Additional Files (Archives)](#additional-files-archives)
      - [XDELTA Patching for Extra Files](#xdelta-patching-for-extra-files)
  - [🔧 Technical Details](#-technical-details)
    - [Multi-Mod Merging](#multi-mod-merging)
    - [Backup and Restore System](#backup-and-restore-system)
    - [Supported Games](#supported-games)
    - [Format Compatibility](#format-compatibility)

---

## ⚙️ Basics: Local vs. Public Mods

### Local Mods

- All mod files (icon, `data.win`, archives) are located on your computer.
- Ideal for **personal use, testing, and development**.
- **Do not require an internet connection** to create and edit.
- **Are not displayed** in the general mod search within DELTAHUB.

### Public Mods

- All files are uploaded to a hosting service and are available via **direct links**.
- Appear in the general mod search and are accessible to all users.
- Require an **internet connection** to create and update.
- When created, a **Secret Key** is generated — this is mandatory for future editing.

### mod_config.json Structure

All DELTAHUB mods use a `mod_config.json` file that contains mod metadata and file information. Key fields include:

- **`key`**: Unique identifier for the mod (previously `mod_key`, which is still supported for backward compatibility but automatically migrated)
- **`game`**: The target game (`deltarune`, `undertale`, `undertaleyellow`, `pizzatower`, or `pizzaoven`). Previously `modgame`, which is still supported but automatically migrated
- **`name`**: Mod name
- **`version`**: Mod version
- **`author`**: Mod author
- **`files`**: Object containing chapter/file data (previously `chapters`, which is still supported but automatically migrated)

**Important:** DELTAHUB automatically migrates old field names (`mod_key` → `key`, `modgame` → `game`, `chapters` → `files`) when loading mods. However, when creating new mods, always use the new field names: `key` and `game`.

---

## 🛠️ Creating and Editing a Mod

**Steps:**

1. In DELTAHUB: `Manage Mods → Create Mod` or `Edit Mod`.
2. You will be taken to the **Mod Editor**.

### Main Fields

| Field | Description |
| ----- | ----- |
| **Mod Name** | Unique project name. |
| **Author** | Your name/nickname *(required for public mods)*. |
| **Short Description** | Up to 200 characters, an engaging text. |
| **External URL** | A link to your mod's main page (e.g., on GameBanana, itch.io, ModDB). *Must be a webpage, not a download.* |
| **Icon** | Direct link (URL) or relative path within mod folder (e.g., `icon.png` or `icons/icon.png`). Absolute paths are not allowed for security reasons. The icon can be specified in `mod_config.json` using the `icon` field. If not specified or if the specified icon cannot be loaded, the program will fall back to looking for `_icon.png` in the mod folder. |
| **Tags** *(public)* | Mod categories. |
| **Overall Mod Version** | For example: `1.0.0`, `1.1.0`. |
| **Full Description Link** *(public)* | Direct link to an `.md` or `.txt` file. |
| **Game Version** *(public)* | For which version of Deltarune. |
| **Screenshots** | Up to 10 direct links. |

---

## 🧩 Managing Mod Files

### File Types

- **DATA file** - The main game data file. Can be `data.win`, `.xdelta`, `.vcdiff`, `.csx`, or other formats. DELTAHUB automatically detects the file type and applies it appropriately (patching for `.xdelta`/`.vcdiff`/`.csx`, direct replacement for others). For Pizza Tower, the main data file is `data.win`.

- **Additional Archives** - Any other files (sprites, music, scripts) that will be unpacked into the game folder. Supported archive formats: `.zip`, `.rar`, `.7z`, `.tar.gz`, `.lzma`.

💡 Give each group of additional files a unique key (e.g., `music`, `sprites`, `scripts`). This is necessary for proper file version management during updates.

---

## 🔄 Patching System (XDELTA)

**Why?** To avoid distributing full game files, which would violate copyrights. An `.xdelta` file contains only the *difference* between the original and your modified file.

**How to create:**

1. In DELTAHUB: go to the `Patching (XDELTA)` tab.
2. Navigate to `Create Patch`.
3. Specify:
   - **Original File** - A clean, untouched `data.win` from the required game version.
   - **Modified File** - Your modified `data.win`.
   - **Save Path** - Where to save the finished `.xdelta` file.
4. Click **Create Patch**.

**Note:** You can also use full `data.win` files directly. DELTAHUB will automatically handle them correctly without requiring manual mode selection.

---

## 🔗 Link Requirements (Public Mods)

⚠️ **Very important!** All links must be **direct**, meaning clicking the link should immediately start the file download, without opening a preview page (like on Google Drive or Dropbox).

✅ **Good example:**

```text
https://github.com/user/repo/releases/download/v1.0/mymod.zip
```

❌ **Bad example:**

```text
https://drive.google.com/file/d/xxxxx/view?usp=sharing
```

**Requirements:**

- Only **direct download links**.
- The hosting service must be **stable and always available**.
- **Size limitations:**
  - Icon - up to **2 MB**.
  - DATA file/patch - up to **200 MB**.

---

## 🔄 Mod Updates

DELTAHUB has a smart update system that saves users' traffic and time.

### How to Make DELTAHUB Update a File?

It's simple: **change the component's version**.

When you edit your mod, each file (`DATA/PATCH` or additional archive) has its own version field. DELTAHUB compares this version with the one the user already has installed.

- **To release an update for a file, simply increase its version number** (e.g., from `1.0.0` to `1.0.1`).
- Also, remember to update the **link** to the new file if you've re-uploaded it. If the link is permanent, you might not need to change it, but this is a rare case.

### What Exactly Gets Updated?

DELTAHUB **does not download the entire mod again**. It only updates the components whose versions have changed.

- **Example:** You updated the music in your mod. You re-upload the `music.zip` archive, and in the mod editor, you change the version for this archive from `1.0.0` to `1.1.0`. You do not touch the `data.win` or other archives.
- **Result:** For a user who has installed your mod, DELTAHUB will see that the `music.zip` version has changed and will download **only that archive**. The other mod files will remain untouched.

This system allows you to release small patches and fixes without forcing users to download hundreds of megabytes each time.

---

## 🔑 Editing and Support

- When creating a public mod, a **Secret Key** in the format `RUNE-XXXXXXXXXXXXXX` is generated.
- **Save this key in a secure place!** Without it, you will not be able to edit or delete your mod.
- Local mods can be edited without a key.

---

## 🔗 One-Click Install (`deltahub://`)

To allow users to install your mod with a single click from a website (like GameBanana or GitHub), you can use a special `deltahub://` link, also known as a "magnet link." DELTAHUB supports multiple ways to create such a link, each suited for different scenarios.

### Preparing the Mod Archive

Regardless of the link variant, the foundation is a correctly structured archive (`.zip`, `.rar`, `.7z`, `.tar.gz`, or `.lzma`).

#### The Easiest Method (Recommended)

1. Use the DELTAHUB Mod Editor to create your mod as a **Local Mod**. Fill in all the details and add all the necessary files from your computer.
2. Save the mod.
3. Find the mod's folder inside your DELTAHUB user data directory (`.../DELTAHUB/mods/<mod_name>`).
4. Create an archive of this **entire folder**. The `mod_config.json` file will be at the root of the archive, which is correct.
5. Upload this archive to a file hosting service that provides **direct download links**.

#### Manual Archive Structure

If you create the archive manually, it **must** contain a `mod_config.json` file in its root. All other mod files should be placed in subdirectories corresponding to the chapters they modify:

```text
my_mod_archive.zip
├── mod_config.json
├── icon.png (optional - can also be specified in mod_config.json as "icon": "icon.png")
├── demo/
│   └── data.win
├── chapter_0/
│   └── sprites.zip
└── chapter_1/
    ├── data.win
    └── music.zip
```

#### `mod_config.json` Essentials for External Download

This file tells DELTAHUB everything about your mod. The Mod Editor generates it for you, but if you create it manually, pay attention to these fields:

- `"is_local_mod": true` — **Crucial** for mods distributed this way. It tells DELTAHUB to trust the file paths inside the archive and not try to find the mod on the central server.
- `"key"`: Can be left empty or have a unique local identifier. **Note:** The old field name `mod_key` is still supported for backward compatibility but will be automatically migrated to `key`. New mods should use `key`.
- `"icon"`: The icon for the mod. Can be:
  - A direct URL (e.g., `"https://example.com/icon.png"`)
  - A relative path within the mod folder (e.g., `"icon.png"` or `"icons/icon.png"`)
  - **Absolute paths are not allowed** for security reasons
  - If not specified or if the specified icon cannot be loaded, DELTAHUB will look for `_icon.png` in the mod folder (backward compatibility).
- `"files"`: An object detailing files for each chapter. Paths inside are relative to their chapter folder (e.g., `data.win`, not `chapter_1/data.win`).

### Link Variants

1. **Full Archive Link (Most Common):** The link points directly to your complete mod archive. This is the standard method for mods not hosted on DELTAHUB.

   ```text
   deltahub://https://github.com/user/repo/releases/download/v1.0/mymod.zip
   ```

2. **Metadata-Only Link (Smart Install):** For **public mods already in DELTAHUB**. You create an archive containing *only* the `mod_config.json` file of your public mod that must contain ONLY `key`:

   ```text
   deltahub://https://.../mymod_metadata.zip
   ```

   When clicked, DELTAHUB reads the `"key"` field and downloads the latest files directly from its own servers. This is perfect for "Install" buttons on external sites, as the link is tiny and always points to the latest version.

   Example for `mod_config.json` in this situation:

   ```json
   {
     "key": "4a1a21e2cb9a4beb701df1b47eef1a2a4159dff17ce0d51ec01bd4fd0118d71b"
   }
   ```
   
   **Note:** The old field name `mod_key` is still supported for backward compatibility but will be automatically migrated to `key`. New mods should use `key`.

3. **Direct Hash Link (Smart Install):** The most compact variant for public mods. The link contains only the mod's 64-character hash.

   ```text
   deltahub://<64-character-mod-hash>
   ```

   This works identically to the metadata-only method but is shorter and doesn't require hosting any file.

**Note:** DELTAHUB also supports plugin installation via `deltahub://` URLs. If the archive contains a `plugin_init.py` file, it will be installed as a plugin instead of a mod.

---

## 🛡️ General File Handling Principle

DELTAHUB operates on a safe principle: it never **irreversibly changes your original game files**.

1. **Creates a backup:** Before launching, DELTAHUB finds all original files that will be affected by the mod and backs them up to a temporary backup folder.

2. **Applies the mod:** It copies the mod files or applies the patch to the game folder.

3. **Launches the game:** It starts the now-modified version.

4. **Restores originals:** Immediately after the game closes, DELTAHUB **deletes all mod files** and **returns the original files** from the backup to their places.

🔒 This ensures that the game folder **always returns to its original, clean state**, and mods do not conflict with each other.

---

## ✅ Verification

Verification status allows you to update your mod instantly, without needing a review from moderation. It also provides a visually appealing tag on your mod's page, which instills more trust from users.

For a mod to be verified, it must have a good content history. That is, if you created the mod directly in DELTAHUB or on other platforms, a sufficient amount of time should have passed since its creation (at least 2 weeks), and the number of downloads should be more than 1000.

If these conditions are met, to verify your mod, you need to personally contact the head administrator and answer their questions. Be prepared to provide proof that the mod truly belongs to you, that it does not contain viruses, and so on.

**The contact information for the head administrator can be found on the main page of this repository (or in the channels listed there).**

---

## 🎯 Detailed File Replacement Process

Here's how DELTAHUB determines **where** and **how** to place your files.

### Where Are Files Uploaded?

This depends on which chapter the mod is intended for:

- **For the "Menu" (or universal slot):**
  - Mod files are placed directly in the **game's root data folder**. This is the same folder where `DELTARUNE.exe` and the main `data.win` are located.
  - *Example for Windows:* `C:\Program Files (x86)\Steam\steamapps\common\DELTARUNE\`
  - *Example for macOS:* `~/Library/Application Support/Steam/steamapps/common/DELTARUNE/DELTARUNE.app/Contents/Resources/`

- **For "Chapter 1", "Chapter 2", etc.:**
  - DELTAHUB looks for a special **subfolder for that chapter** inside the root folder (e.g., `chapter2_...`) and places the mod files exactly there.

### How Does the Replacement Happen?

The process differs for different file types.

#### Data Files

DELTAHUB automatically detects the file type by extension:

- **For `.xdelta`, `.vcdiff`, `.csx` files (patches):**
  1. DELTAHUB finds the **original, clean `data.win`** in the game folder.
  2. **Backup:** This original file is backed up to the backup folder.
  3. **Patching:** DELTAHUB uses your patch file to "patch" the original `data.win` from the backup. The result (the now-modified `data.win`) is saved in the game folder.
  4. ⚠️ Your patch file is **not copied** into the game; it only serves as an instruction for changing the original file.

- **For `data.win`, `game.ios`, and other files (direct replacement):**
  1. DELTAHUB determines the target path for the file from your mod.
  2. **Backup:** If a file with the same name already exists in the target path (e.g., the original `data.win`), it is backed up to a temporary backup folder.
  3. **Copying:** The file from your mod is copied to its place.

#### Additional Files (Archives)

Supported archive formats: `.zip`, `.rar`, `.7z`, `.tar.gz`, `.lzma`.

1. The archive is unpacked into a temporary directory.
2. DELTAHUB sequentially processes **each file from your archive**, preserving its folder structure.
3. For each file, the same **backup and copying** process is applied as for regular files.

**In simpler terms**, if you uploaded an archive with extra files for Chapter 3, ALL the contents of that archive will be safely copied into the Chapter 3 folder, just as if you had opened the archive, selected all files, and dragged them with the mouse into the `chapter3_` folder.

**An important note:** DELTAHUB **does not overwrite entire folders**. It operates at the file level. If the game has a `sprites` folder and your mod has an archive with a `sprites` folder, their contents will be **merged**. Files with the same names will be replaced by the files from the mod, and unique files (from both the game and the mod) will remain in their places. **Nothing is deleted**, only replaced or added.

#### XDELTA Patching for Extra Files

DELTAHUB supports applying XDELTA patches to individual files within your Extra archives. This is useful when you need to modify a specific game file (like a sprite or audio file) without distributing the full copyrighted file.

**How it works:**

If your Extra archive contains a file named `filename.extension.xdelta`, DELTAHUB will automatically:
1. Find the original `filename.extension` in the game folder
2. Apply the `.xdelta` patch to create the modified version
3. Use the patched file instead of the original

**Example:**

```text
my_extra_files.zip
├── lang/
│   └── lang_en.json           # Direct replacement
├── sprites/
│   └── spr_player.png.xdelta  # Patch for spr_player.png
└── audio/
    └── mus_battle.ogg.xdelta  # Patch for mus_battle.ogg
```

In this example:
- `lang_en.json` will be copied directly (normal behavior)
- `spr_player.png.xdelta` will patch the original `spr_player.png` in the game
- `mus_battle.ogg.xdelta` will patch the original `mus_battle.ogg` in the game

---

## 🔧 Technical Details

### Multi-Mod Merging

DELTAHUB supports merging multiple mods for the same chapter. When multiple mods are selected, DELTAHUB uses [UndertaleModTool](https://github.com/krzys-h/UndertaleModTool) (UTMT) to intelligently merge them.

**Supported Assets for Merging:**

| Asset Type | Support Level |
|------------|---------------|
| Code/GML | ✅ Full (replacement, new scripts) |
| Sprites | ✅ Full (100% fidelity, all properties) |
| Sounds | ✅ Full (audio data + metadata) |
| Fonts | ✅ Full (including GMS2.3+ properties) |
| Rooms | ✅ Full (layers, objects, views) |
| GameObjects | ✅ Full (events, physics) |
| Shaders | ✅ Full (GLSL, HLSL) |
| Tilesets | ✅ Full |
| Paths | ✅ Full |
| Timelines | ✅ Full |
| Extensions | ✅ Full |
| Audio Groups | ✅ Full |

> 📖 For detailed information about supported properties, see the **[Asset Merge Support](https://github.com/y114git/DELTAHUB/wiki/Asset-Merge-Support)** page.

**Import Order:**

Assets are imported in a specific order to ensure proper reference resolution:
1. Graphics (Sprites, Backgrounds)
2. Shaders
3. Fonts
4. Sounds
5. Audio Groups
6. Paths
7. Rooms
8. Game Objects
9. Timelines
10. Extensions
11. Tilesets
12. **GML Code (last)**

> ⚠️ **Important:** GML code is always imported last so that all resource references are already registered when the code compiler runs.

**Priority System:**

When multiple mods modify the same asset, the higher priority mod's version is used. You can adjust mod priority in DELTAHUB before launching.

### Backup and Restore System

- All original game files are backed up before mod application.
- Backups are stored in a temporary directory that is cleaned up after the game exits.
- If DELTAHUB is closed unexpectedly, it will attempt to restore backups on the next launch.
- The backup system ensures that your game files are always safe and can be restored to their original state.

### Supported Games

DELTAHUB supports modding for multiple games:

- **DELTARUNE** (full version)
- **DELTARUNE DEMO**
- **UNDERTALE**
- **UNDERTALE Yellow**
- **Pizza Tower**

Each game has its own mod structure and file paths, which DELTAHUB handles automatically.

### Format Compatibility

DELTAHUB supports automatic conversion from other mod formats:

- **Deltamod format:** DELTAHUB can automatically convert Deltamod packages for DELTARUNE and UNDERTALE games. See the [Deltamod Compatibility Guide](https://github.com/y114git/DELTAHUB/wiki/Deltamod-Compatibility) for details.
- **PizzaOven format:** DELTAHUB can automatically convert PizzaOven mods for Pizza Tower. PizzaOven mods are converted to a special `pizzaoven` format that preserves the original mod structure. See the [PizzaOven Compatibility Guide](https://github.com/y114git/DELTAHUB/wiki/PizzaOven-Compatibility) for details about how the pizzaoven format works and differs from standard DELTAHUB mods.
