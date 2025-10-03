  # 📚 **DELTAHUB** Modder's Guide

  Welcome to the guide for creating, editing, and distributing mods through the **DELTAHUB** (DH)! This document will help you understand:

  * How the system works

  * Which files and links you will need

  * How to properly manage projects

  * **Exactly how the DH replaces game files**

  ---

  ## 1. ⚙️ Basics: Local vs. Public Mods

  ### **Local Mods**

  * All mod files (**icon**, `data.win`, archives) are located on your computer.

  * Ideal for **personal use, testing, and development**.

  * **Do not require an internet connection** to create and edit.

  * **Are not displayed** in the general mod search within the DH.

  ### **Public Mods**

  * All files are uploaded to a hosting service and are available via **direct links**.

  * Appear in the general mod search and are accessible to all users.

  * Require an **internet connection** to create and update.

  * When created, a **Secret Key** is generated — this is mandatory for future editing.

  ---

  ## 2. 🛠️ Creating and Editing a Mod

  **Steps:**

  1. In the DH: `Manage Mods → Create Mod` or `Edit Mod`.

  2. You will be taken to the **Mod Editor**.

  ### Main Fields

  | Field | Description | 
  | ----- | ----- | 
  | **Mod Name** | Unique project name. | 
  | **Author** | Your name/nickname *(required for public mods)*. | 
  | **Short Description** | Up to 200 characters, an engaging text. | 
  | **External URL** | A link to your mod's main page (e.g., on GameBanana, itch.io, ModDB). *Must be a webpage, not a download.* | 
  | **Icon** | Local path or direct link. | 
  | **Tags** *(public)* | Mod categories. | 
  | **Overall Mod Version** | For example: `1.0.0`, `1.1.0`. | 
  | **Full Description Link** *(public)* | Direct link to an `.md` or `.txt` file. | 
  | **Game Version** *(public)* | For which version of Deltarune. | 
  | **Screenshots** | Up to 10 direct links. | 

  ---

  ## 3. 🧩 Managing Mod Files

  ### File Types:

  * **DATA/PATCH** (`data.win` or `.xdelta`) - the main game data file.

  * **Additional Archives** (`.zip`, `.rar`, `.7zip`) - any other files (sprites, music, scripts) that will be unpacked into the game folder.

  💡 Give each group of additional files a unique key (e.g., `music`, `sprites`, `scripts`). This is necessary for proper file version management during updates.

  ---

  ## 4. 🔄 Patching System (XDELTA)

  **Why?** To avoid distributing full game files, which would violate copyrights. An `.xdelta` file contains only the *difference* between the original and your modified file.

  **How to create:**

  1. In the DH: go to the `Patching (XDELTA)` tab.

  2. Navigate to `Create Patch`.

  3. Specify:

    * **Original File** - a clean, untouched `data.win` from the required game version.

    * **Modified File** - your modified `data.win`.

    * Save Path - where to save the finished `.xdelta` file.

  4. Click **Create Patch**.

  ---

  ## 5. 🔗 Link Requirements (Public Mods)

  ⚠️ **Very important!** All links must be **direct**, meaning clicking the link should immediately start the file download, without opening a preview page (like on Google Drive or Dropbox).

  ✅ **Good example:**

  ```
  [https://github.com/user/repo/releases/download/v1.0/mymod.zip](https://github.com/user/repo/releases/download/v1.0/mymod.zip)

  ```

  ❌ **Bad example:**

  ```
  [https://drive.google.com/file/d/xxxxx/view?usp=sharing](https://drive.google.com/file/d/xxxxx/view?usp=sharing)

  ```

  **Requirements:**

  * Only **direct download links**.

  * The hosting service must be **stable and always available**.

  * **Size limitations:**

    * Icon - up to **2 MB**.

    * DATA file/patch - up to **200 MB**.

  ---

  ## 6. 🔄 Mod Updates

  The DeltaHub DH has a smart update system that saves users' traffic and time.

  ### **How to make the DH update a file?**

  It's simple: **change the component's version**.

  When you edit your mod, each file (`DATA/PATCH` or additional archive) has its own version field. The DH compares this version with the one the user already has installed.

  * **To release an update for a file, simply increase its version number** (e.g., from `1.0.0` to `1.0.1`).

  * Also, remember to update the **link** to the new file if you've re-uploaded it. If the link is permanent, you might not need to change it, but this is a rare case.

  ### **What exactly gets updated?**

  The DH **does not download the entire mod again**. It only updates the components whose versions have changed.

  * **Example:** You updated the music in your mod. You re-upload the `music.zip` archive, and in the mod editor, you change the version for this archive from `1.0.0` to `1.1.0`. You do not touch the `data.win` or other archives.

  * **Result:** For a user who has installed your mod, the DH will see that the `music.zip` version has changed and will download **only that archive**. The other mod files will remain untouched.

  This system allows you to release small patches and fixes without forcing users to download hundreds of megabytes each time.

  ---

  ## 7. 🔑 Editing and Support

  * When creating a public mod, a **Secret Key** in the format `RUNE-XXXXXXXXXXXXXX` is generated.

  * **Save this key in a secure place!** Without it, you will not be able to edit or delete your mod.

  * Local mods can be edited without a key.

 ---
 
 ## 8. 🔗 One-Click Install (`deltahub://`)
 
 To allow users to install your mod with a single click from a website (like GameBanana or GitHub), you can use a special `deltahub://` link, also known as a "magnet link." DELTAHUB supports three ways to create such a link, each suited for different scenarios.
 
 ### Preparing the Mod Archive
 
 Regardless of the link variant, the foundation is a correctly structured archive (`.zip`, `.rar`, or `.7z`).
 
 #### **The Easiest Method (Recommended)**
 1.  Use the DELTAHUB Mod Editor to create your mod as a **Local Mod**. Fill in all the details and add all the necessary files from your computer.
 2.  Save the mod.
 3.  Find the mod's folder inside your DELTAHUB user data directory (`.../DELTAHUB/mods/<mod_name>`).
 4.  Create an archive of this **entire folder**. The `config.json` file will be at the root of the archive, which is correct.
 5.  Upload this archive to a file hosting service that provides **direct download links**.
 
 #### **Manual Archive Structure (Please NO)**
 If you create the archive manually, it **must** contain a `config.json` file in its root. All other mod files should be placed in subdirectories corresponding to the chapters they modify:
 
 ```
 - my_mod_archive.zip
   |- config.json
   |- icon.png (optional)
   |- demo/
   |  |- data.win
   |- chapter_0/
   |  |- sprites.zip
   |- chapter_1/
   |  |- data.win
   |  |- music.zip
   ...
 ```
 
 #### **`config.json` Essentials for External Download**
 This file tells DELTAHUB everything about your mod. The Mod Editor generates it for you, but if you create it manually, pay attention to these fields:
 * `"is_local_mod": true` — **Crucial** for mods distributed this way. It tells DELTAHUB to trust the file paths inside the archive and not try to find the mod on the central server.
 * `"mod_key"`: Can be left empty or have a unique local identifier.
 * `"icon_url"`: The relative path to the icon inside the archive (e.g., `"icon.png"`).
 * `"files"`: An object detailing files for each chapter. Paths inside are relative to their chapter folder (e.g., `data.win`, not `chapter_1/data.win`).
 
 ### The Three Link Variants
 
 1.  **Full Archive Link (Most Common):** The link points directly to your complete mod archive. This is the standard method for mods not hosted on DELTAHUB.

     ```
     deltahub://[https://github.com/user/repo/releases/download/v1.0/mymod.zip](https://github.com/user/repo/releases/download/v1.0/mymod.zip)
     ```
 
 2.  **Metadata-Only Link (Smart Install):** For **public mods already in DELTAHUB**. You create an archive containing *only* the `config.json` file of your public mod that must contain ONLY mod_key:

     ```
     deltahub://https://.../mymod_metadata.zip
     ```

     When clicked, DH reads the `"mod_key"` and downloads the latest files directly from its own servers. This is perfect for "Install" buttons on external sites, as the link is tiny and always points to the latest version.

Example for config.json in this situation:

```
{
  "mod_key": "4a1a21e2cb9a4beb701df1b47eef1a2a4159dff17ce0d51ec01bd4fd0118d71b"
}
```
 
 3.  **Direct Hash Link (Smart Install):** The most compact variant for public mods. The link contains only the mod's 64-character hash.

     ```
     deltahub://<64-character-mod-hash>
     ```
     This works identically to the metadata-only method but is shorter and doesn't require hosting any file.

  ---

  ## 9. 🛡️ General File Handling Principle

  The DH operates on a safe principle: it never **irreversibly changes your original game files**.

  1. **Creates a backup:** Before launching, the DH finds all original files that will be affected by the mod and moves them to a temporary backup folder.

  2. **Applies the mod:** It copies the mod files or applies the patch to the game folder.

  3. **Launches the game:** It starts the now-modified version.

  4. **Restores originals:** Immediately after the game closes, the DH **deletes all mod files** and **returns the original files** from the backup to their places.

  🔒 This ensures that the game folder **always returns to its original, clean state**, and mods do not conflict with each other.

  ---

  ## 10. ✅ Verification

  Verification status allows you to update your mod instantly, without needing a review from moderation. It also provides a visually appealing tag on your mod's page, which instills more trust from users.

  For a mod to be verified, it must have a good content history. That is, if you created the mod directly in DELTAHUB or on other platforms, a sufficient amount of time should have passed since its creation (at least 2 weeks), and the number of downloads should be more than 1000.

  If these conditions are met, to verify your mod, you need to personally contact the head administrator and answer their questions. Be prepared to provide proof that the mod truly belongs to you, that it does not contain viruses, and so on.

  **The contact information for the head administrator can be found on the main page of this repository (Or in the channels listed there).**

  ---

  ## 11. 🎯 Detailed File Replacement Process

  Here's how the DH determines **where** and **how** to place your files.

  ### **Where are files uploaded?**

  This depends on which chapter the mod is intended for:

  * **For the "Menu" (or universal slot):**
    Mod files are placed directly in the **game's root data folder**. This is the same folder where `DELTARUNE.exe` and the main `data.win` are located.

    * *Example for Windows:* `C:\Program Files (x86)\Steam\steamapps\common\DELTARUNE\`

    * *Example for macOS:* `~/Library/Application Support/Steam/steamapps/common/DELTARUNE/DELTARUNE.app/Contents/Resources/`

  * **For "Chapter 1", "Chapter 2", etc.:**
    The DH looks for a special **subfolder for that chapter** inside the root folder (e.g., `chapter2_...`) and places the mod files exactly there.

  ### **How does the replacement happen?**

  The process differs for different file types.

  #### **Regular files (including `data.win`):**

  1. The DH determines the target path for the file from your mod.

  2. **Backup:** If a file with the same name already exists in the target path (e.g., the original `data.win`), it is moved to a temporary backup folder.

  3. **Copying:** The file from your mod is copied to its place.

  #### **Patches (`.xdelta`):**

  1. The DH finds the **original, clean `data.win`** in the game folder.

  2. **Backup:** This original file is moved to the backup folder.

  3. **Patching:** The DH uses your `.xdelta` file to "patch" the original `data.win` from the backup. The result (the now-modified `data.win`) is saved in the game folder.

  > ⚠️ Your `.xdelta` file is **not copied** into the game; it only serves as an instruction for changing the original file.

  #### **Additional files (Archives `.zip`/`.rar`):**

  1. The archive is unpacked into a temporary directory.

  2. The DH sequentially processes **each file from your archive**, preserving its folder structure.

  3. For each file, the same **backup and copying** process is applied as for regular files.

  **In simpler terms**, if you uploaded an archive with extra files for Chapter 3, ALL the contents of that archive will be safely copied into the Chapter 3 folder, just as if you had opened the archive, selected all files, and dragged them with the mouse into the `chapter3_` folder.

  **An important note:** The DH **does not overwrite entire folders**. It operates at the file level. If the game has a `sprites` folder and your mod has an archive with a `sprites` folder, their contents will be **merged**. Files with the same names will be replaced by the files from the mod, and unique files (from both the game and the mod) will remain in their places. **Nothing is deleted**, only replaced or added.
