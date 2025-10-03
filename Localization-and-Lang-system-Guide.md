# DELTAHUB Localization Guide

Welcome, translators (or just fun seekers)! Thank you for your interest in helping to make DELTAHUB accessible to more users around the world. This guide will walk you through the process of adding a new language or updating an existing one.

## How It Works: The Basics

The localization system is built around simple JSON files. Each language has its own file (e.g., `lang_en.json` for English, `lang_ru.json` for Russian) that contains key-value pairs. The application looks up a key (like `ui.settings_title`) and displays the corresponding string value for the currently selected language.

If a key is not found in the current language, the system will automatically fall back to the English version from `lang_en.json`. This ensures that the application never shows empty text, even if a translation is incomplete.

## File Structure

Language files are located in a specific directory depending on your operating system. The launcher first looks in a user-specific folder, which is the correct place to add your own translations.

- **Windows:** `%LOCALAPPDATA%\\DELTAHUB\\lang`
- **macOS:** `~/Library/Application Support/DELTAHUB/lang`
- **Linux:** `~/.local/share/DELTAHUB/lang`

The launcher also bundles default languages internally, which are copied to this user directory on first run to serve as templates.

## The Language File: `lang_xx.json`

This is where all the magic happens. Let's break down its structure.

### 1. Keys and Categories

To keep translations organized, keys are nested in a hierarchical structure using JSON objects. In the code, these are accessed with a dot (`.`).

For example, the key `dialogs.error` corresponds to this JSON structure:

```json
{
  "dialogs": {
    "error": "Error",
    "success": "Success",
    "cannot_create_shortcut_title": "Cannot Create Shortcut"
  }
}
```

This makes it easy to find related strings and understand their context.

### 2. Placeholders

Some strings need to include dynamic data, like a username or a number. These are handled with placeholders using curly braces `{}`.

**JSON file (`lang_en.json`):**
```json
{
  "errors": {
    "mod_not_found": "Mod '{mod_key}' not found",
    "update_check_network_error": "Update check failed: {error}"
  }
}
```

In the code, a value is provided for the placeholder when the text is requested. Translators should **keep the placeholder names (`{mod_key}`, `{error}`) exactly as they are** in their translated strings.

### 3. Metadata

Each language file must contain a `metadata` object at the top level. This object tells the launcher important information about your language file.

```json
{
  "metadata": {
    "language_name": "English",
    "qt_translation": "qtbase_en",
    "font": "DeterminationSansWeb.ttf",
    "version": "1.0.0"
  },
  "ui": {
    "...": "..."
  }
}
```

- `language_name`: (Required) The name of the language as it will appear in the settings dropdown menu.
- `qt_translation`: (Required) The name of the Qt framework's own translation file. This translates standard dialog buttons like "OK", "Cancel", "Yes", etc. For most languages, this will be `qtbase_xx`, where `xx` is the two-letter language code (e.g., `qtbase_de` for German, `qtbase_fr` for French).
- `font`: (Optional) The filename of a custom font to be used with your language. If omitted, the launcher's default font will be used.
- `version`: (For default languages) A version string (e.g., `"1.0.0"`). This is used by the launcher to manage updates to the default language files. See the "Versioning" section below for crucial details.

## Working with Fonts

### Why Use a Custom Font?
Some languages have characters that are not supported by the default "Determination Sans" font. Providing a custom font ensures that all text is readable and stylistically appropriate.

### How to Add a Font
1.  Choose a font file (formats like `.ttf` or `.otf` are best).
2.  Place the font file **in the exact same `lang` directory** as your `lang_xx.json` file.
3.  Update the `font` property in your `metadata` to be the **exact filename** of the font (e.g., `"font": "MyCustomFont.ttf"`).

The launcher will automatically load the specified font when your language is selected.

**Important:** Please ensure you have the legal right to distribute the font you choose. Open-source fonts with permissive licenses (like SIL OFL) are a great choice.

## Step-by-Step Guide

### How to Add a New Language
1.  Navigate to the language directory on your system (see "File Structure" above).
2.  Make a copy of `lang_en.json` (the English file is the most complete template).
3.  Rename your new file to `lang_xx.json`, where `xx` is the standard two-letter ISO 639-1 code for your language (e.g., `es` for Spanish, `de` for German).
4.  Open your new JSON file in a text editor.
5.  **Edit the `metadata`:**
    -   Change `language_name` to the native name of your language.
    -   Update `qt_translation` to match your language code.
    -   If you're using a custom font, add the `font` key and filename.
6.  Translate all the string values in the file. Be careful not to change the keys or the placeholders (`{variable_name}`).
7.  If using a custom font, place the font file in the `lang` directory.
8.  Restart DELTAHUB. Your language should now appear in the Settings dropdown!

### How to Modify an Existing Language
1.  Navigate to the language directory.
2.  Open the `lang_xx.json` file for the language you want to edit.
3.  Make your changes and save the file.
4.  Refresh/Restart the launcher to see your changes. **See the important note on versioning below!**

## Versioning and Editing Official Files

Default language files that come bundled with DELTAHUB (like English, Russian, etc.) now include a `version` key in their metadata.

This system is crucial for ensuring that when DELTAHUB updates, it can provide all users with the latest official translations and prevent issues caused by outdated or modified files.

**Here's what you need to know:**
- **If you manually edit an official language file, you MUST also increase its version number** (e.g., from `"1.0.0"` to `"1.0.1"`).
- If you don't, the launcher will see that the version of your edited file is older than or the same as its internal copy and **will automatically restore the original file**, overwriting your changes.
- This versioning system **does not apply** to new, custom language files you create yourself (e.g., a new `lang_es.json`). You do not need to add a `version` key to them _(But you can)_.

## Keeping Translations Up-to-Date

The project is actively developed, and new text strings may be added over time. The `lang_xx.json` files in the project's repository is the source of truth.

To see what's new, you can monitor the commit history for changes to `src/localization/lang/lang_xx.json`. When new keys are added, you can copy them into your language file and provide the translation.

## Submitting Your Translation

Once you are happy with your translation, I would love to include it in the official launcher! The best way to do this is to dm me in Discord or Telegram (@y_maintg), sending your `lang_xx.json` file (and any custom font if need) to me.

Thank you for helping the DELTAHUB community!