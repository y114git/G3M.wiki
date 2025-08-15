  # 📚 **DeltaHub** Modder's Guide _([Нужна RU версия?](https://github.com/y114git/DELTAHUB/wiki/Modder's-Guide-(RU)))_

  Welcome to the guide for creating, editing, and distributing mods through the **DeltaHub** launcher! This document will help you understand:

  * How the system works

  * Which files and links you will need

  * How to properly manage projects

  * **Exactly how the launcher replaces game files**

  ---

  ## 1. ⚙️ Basics: Local vs. Public Mods

  ### **Local Mods**

  * All mod files (**icon**, `data.win`, archives) are located on your computer.

  * Ideal for **personal use, testing, and development**.

  * **Do not require an internet connection** to create and edit.

  * **Are not displayed** in the general mod search within the launcher.

  ### **Public Mods**

  * All files are uploaded to a hosting service and are available via **direct links**.

  * Appear in the general mod search and are accessible to all users.

  * Require an **internet connection** to create and update.

  * When created, a **Secret Key** is generated — this is mandatory for future editing.

  ---

  ## 2. 🛠️ Creating and Editing a Mod

  **Steps:**

  1. In the launcher: `Manage Mods → Create Mod` or `Edit Mod`.

  2. You will be taken to the **Mod Editor**.

  ### Main Fields

  | Field | Description | 
  | ----- | ----- | 
  | **Mod Name** | Unique project name. | 
  | **Author** | Your name/nickname *(required for public mods)*. | 
  | **Short Description** | Up to 200 characters, an engaging text. | 
  | **Overall Mod Version** | For example: `1.0.0`, `1.1.0`. | 
  | **Icon** | Local path or direct link. | 
  | **Tags** *(public)* | Mod categories. | 
  | **Game Version** *(public)* | For which version of Deltarune. | 
  | **Full Description Link** *(public)* | Direct link to an `.md` or `.txt` file. | 
  | **Screenshots** | Up to 10 direct links. | 

  ---

  ## 3. 🧩 Managing Mod Files

  ### File Types:

  * **DATA/PATCH** (`data.win` or `.xdelta`) - the main game data file.

  * **Additional Archives** (`.zip`, `.rar`) - any other files (sprites, music, scripts) that will be unpacked into the game folder.

  💡 Give each group of additional files a unique key (e.g., `music`, `sprites`, `scripts`). This is necessary for proper file version management during updates.

  ---

  ## 4. 🔄 Patching System (XDELTA)

  **Why?** To avoid distributing full game files, which would violate copyrights. An `.xdelta` file contains only the *difference* between the original and your modified file.

  **How to create:**

  1. In the launcher: go to the `Patching (XDELTA)` tab.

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

  The DeltaHub launcher has a smart update system that saves users' traffic and time.

  ### **How to make the launcher update a file?**

  It's simple: **change the component's version**.

  When you edit your mod, each file (`DATA/PATCH` or additional archive) has its own version field. The launcher compares this version with the one the user already has installed.

  * **To release an update for a file, simply increase its version number** (e.g., from `1.0.0` to `1.0.1`).

  * Also, remember to update the **link** to the new file if you've re-uploaded it. If the link is permanent, you might not need to change it, but this is a rare case.

  ### **What exactly gets updated?**

  The launcher **does not download the entire mod again**. It only updates the components whose versions have changed.

  * **Example:** You updated the music in your mod. You re-upload the `music.zip` archive, and in the mod editor, you change the version for this archive from `1.0.0` to `1.1.0`. You do not touch the `data.win` or other archives.

  * **Result:** For a user who has installed your mod, the launcher will see that the `music.zip` version has changed and will download **only that archive**. The other mod files will remain untouched.

  This system allows you to release small patches and fixes without forcing users to download hundreds of megabytes each time.

  ---

  ## 7. 🔑 Editing and Support

  * When creating a public mod, a **Secret Key** in the format `RUNE-XXXXXXXXXXXXXX` is generated.

  * **Save this key in a secure place!** Without it, you will not be able to edit or delete your mod.

  * Local mods can be edited without a key.

  ---

  ## 8. 🛡️ General File Handling Principle

  The launcher operates on a safe principle: it never **irreversibly changes your original game files**.

  1. **Creates a backup:** Before launching, the launcher finds all original files that will be affected by the mod and moves them to a temporary backup folder.

  2. **Applies the mod:** It copies the mod files or applies the patch to the game folder.

  3. **Launches the game:** It starts the now-modified version.

  4. **Restores originals:** Immediately after the game closes, the launcher **deletes all mod files** and **returns the original files** from the backup to their places.

  🔒 This ensures that the game folder **always returns to its original, clean state**, and mods do not conflict with each other.

  ---

  ## 9. ✅ Verification

  Verification status allows you to update your mod instantly, without needing a review from moderation. It also provides a visually appealing tag on your mod's page, which instills more trust from users.

  For a mod to be verified, it must have a good content history. That is, if you created the mod directly in DELTAHUB or on other platforms, a sufficient amount of time should have passed since its creation (at least 2 weeks), and the number of downloads should be more than 1000.

  If these conditions are met, to verify your mod, you need to personally contact the head administrator and answer their questions. Be prepared to provide proof that the mod truly belongs to you, that it does not contain viruses, and so on.

  **The contact information for the head administrator can be found on the main page of this repository (Or in the channels listed there).**

  ---

  ## 10. 🎯 Detailed File Replacement Process

  Here's how the launcher determines **where** and **how** to place your files.

  ### **Where are files uploaded?**

  This depends on which chapter the mod is intended for:

  * **For the "Menu" (or universal slot):**
    Mod files are placed directly in the **game's root data folder**. This is the same folder where `DELTARUNE.exe` and the main `data.win` are located.

    * *Example for Windows:* `C:\Program Files (x86)\Steam\steamapps\common\DELTARUNE\`

    * *Example for macOS:* `~/Library/Application Support/Steam/steamapps/common/DELTARUNE/DELTARUNE.app/Contents/Resources/`

  * **For "Chapter 1", "Chapter 2", etc.:**
    The launcher looks for a special **subfolder for that chapter** inside the root folder (e.g., `chapter2_...`) and places the mod files exactly there.

  ### **How does the replacement happen?**

  The process differs for different file types.

  #### **Regular files (including `data.win`):**

  1. The launcher determines the target path for the file from your mod.

  2. **Backup:** If a file with the same name already exists in the target path (e.g., the original `data.win`), it is moved to a temporary backup folder.

  3. **Copying:** The file from your mod is copied to its place.

  #### **Patches (`.xdelta`):**

  1. The launcher finds the **original, clean `data.win`** in the game folder.

  2. **Backup:** This original file is moved to the backup folder.

  3. **Patching:** The launcher uses your `.xdelta` file to "patch" the original `data.win` from the backup. The result (the now-modified `data.win`) is saved in the game folder.

  > ⚠️ Your `.xdelta` file is **not copied** into the game; it only serves as an instruction for changing the original file.

  #### **Additional files (Archives `.zip`/`.rar`):**

  1. The archive is unpacked into a temporary directory.

  2. The launcher sequentially processes **each file from your archive**, preserving its folder structure.

  3. For each file, the same **backup and copying** process is applied as for regular files.

  **In simpler terms**, if you uploaded an archive with extra files for Chapter 3, ALL the contents of that archive will be safely copied into the Chapter 3 folder, just as if you had opened the archive, selected all files, and dragged them with the mouse into the `chapter3_` folder.

  **An important note:** The launcher **does not overwrite entire folders**. It operates at the file level. If the game has a `sprites` folder and your mod has an archive with a `sprites` folder, their contents will be **merged**. Files with the same names will be replaced by the files from the mod, and unique files (from both the game and the mod) will remain in their places. **Nothing is deleted**, only replaced or added.
