# 🌐 **DELTAHUB** Localization Guide

Welcome, translators! Thank you for your interest in helping to make DELTAHUB accessible to more users around the world. This guide will walk you through the process of adding a new language or customizing an existing one.

---

## 📖 Table of Contents

1. [How It Works: The Basics](#-how-it-works-the-basics)
2. [File Structure](#-file-structure)
3. [The Language File: `lang_xx.json`](#-the-language-file-lang_xxjson)
4. [Working with Fonts](#-working-with-fonts)
5. [Step-by-Step Guide](#-step-by-step-guide)
6. [Automatic Updates](#-automatic-updates)
7. [Contributing Translations](#-contributing-translations)

---

## 🔍 How It Works: The Basics

The localization system is built around simple JSON files. Each language has its own file (e.g., `lang_en.json` for English, `lang_ru.json` for Russian) that contains key-value pairs. The application looks up a key (like `ui.settings_title`) and displays the corresponding string value for the currently selected language.

If a key is not found in the current language, the system will automatically fall back to the English version from `lang_en.json`. This ensures that the application never shows empty text, even if a translation is incomplete.

---

## 📁 File Structure

Language files are located in a user-specific directory depending on your operating system:

- **Windows:** `%LOCALAPPDATA%\DELTAHUB\lang`
- **macOS:** `~/Library/Application Support/DELTAHUB/lang`
- **Linux:** `~/.local/share/DELTAHUB/lang`

DELTAHUB bundles default languages internally (English, Russian, Chinese Simplified, Chinese Traditional, Spanish). On first run, these are copied to your user directory. The application will automatically keep these files synchronized with updates while preserving your customizations (see "Protected Keys" below).

---

## 📝 The Language File: `lang_xx.json`

This is where all the magic happens. Let's break down its structure.

### Keys and Categories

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

### Placeholders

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

### Metadata

Each language file must contain a `metadata` object at the top level. This object tells the launcher important information about your language file.

```json
{
  "metadata": {
    "language_name": "English",
    "qt_translation": "qtbase_en",
    "font": "DeterminationSansWeb.ttf"
  },
  "ui": {
    "...": "..."
  }
}
```

- `language_name`: (Required) The name of the language as it will appear in the settings dropdown menu.
- `qt_translation`: (Required) The name of the Qt framework's own translation file. This translates standard dialog buttons like "OK", "Cancel", "Yes", etc. For most languages, this will be `qtbase_xx`, where `xx` is the two-letter language code (e.g., `qtbase_de` for German, `qtbase_fr` for French).
- `font`: (Optional) The filename of a custom font to be used with your language. If omitted, the launcher's default font will be used.

### Protected Keys (Customization)

You can now protect specific keys from being overwritten by updates using the underscore (`_`) prefix.

When DELTAHUB updates, it automatically synchronizes language files to add new keys and remove obsolete ones. However, if you want to customize a specific value and prevent it from being overwritten, simply add an underscore before the key name:

```json
{
  "metadata": {
    "language_name": "English",
    "_font": "MyCustomFont.ttf"
  }
}
```

In this example, the `_font` key is protected. Even if the bundled language file updates the `font` value, your `_font` will remain unchanged. The application will use `_font` as if it were `font`.

**How it works:**

- Protected keys (with `_` prefix) are never modified by updates
- The application checks for `_keyname` first, then falls back to `keyname`
- This works for **any key** in the language file, not just metadata
- Useful for customizing fonts, translations, or any other values you don't want to lose

**Example use cases:**

```json
{
  "metadata": {
    "_font": "MyPreferredFont.ttf",
    "_language_name": "English (My Custom Variant)"
  },
  "ui": {
    "_settings_title": "My Custom Settings Title"
  }
}
```

---

## 🔤 Working with Fonts

### Why Use a Custom Font?

Some languages have characters that are not supported by the default "Determination Sans" font. Providing a custom font ensures that all text is readable and stylistically appropriate.

### How to Add a Font

1. Choose a font file (formats like `.ttf` or `.otf` are best).
2. Place the font file **in the exact same `lang` directory** as your `lang_xx.json` file.
3. Update the `font` property in your `metadata` to be the **exact filename** of the font (e.g., `"font": "MyCustomFont.ttf"`).

The launcher will automatically load the specified font when your language is selected.

**Important:** Please ensure you have the legal right to distribute the font you choose. Open-source fonts with permissive licenses (like SIL OFL) are a great choice.

---

## 📋 Step-by-Step Guide

### How to Add a New Language

1. Navigate to the language directory on your system (see "File Structure" above).
2. Make a copy of `lang_en.json` (the English file is the most complete template).
3. Rename your new file to `lang_xx.json`, where `xx` is the standard two-letter ISO 639-1 code for your language (e.g., `es` for Spanish, `de` for German).
4. Open your new JSON file in a text editor.
5. **Edit the `metadata`:**
   - Change `language_name` to the native name of your language.
   - Update `qt_translation` to match your language code.
   - If you're using a custom font, add the `font` key and filename.
6. Translate all the string values in the file. Be careful not to change the keys or the placeholders (`{variable_name}`).
7. If using a custom font, place the font file in the `lang` directory.
8. Restart DELTAHUB. Your language should now appear in the Settings dropdown!

### How to Customize an Existing Language

1. Navigate to the language directory on your system (see "File Structure" above).
2. Open the `lang_xx.json` file for the language you want to customize.
3. To protect your changes from being overwritten by updates:
   - Add an underscore (`_`) before the key name you want to customize
   - Example: Change `"font": "default.ttf"` to `"_font": "MyFont.ttf"`
4. Make your changes and save the file.
5. Restart DELTAHUB to see your changes.

**Important:** Without the `_` prefix, your changes to official language files will be overwritten when DELTAHUB updates/refreshes. Use the underscore prefix for any customizations you want to keep!

---

## 🔄 Automatic Updates

DELTAHUB automatically keeps language files up-to-date:

- **New keys** are automatically added to your language files when DELTAHUB updates
- **Obsolete keys** are automatically removed
- **Protected keys** (with `_` prefix) are never touched
- **Category removal**: If an entire category is removed from the internal language file, all keys in that category (even protected ones with `_`) will be removed from your file

This means you don't need to manually update your language files when new versions of DELTAHUB are released. The synchronization happens automatically, and your customizations (protected with `_`) are preserved.

---

## 📤 Contributing Translations

The project is actively developed, and new text strings are added over time. The official language files are located in the project repository at `src/assets/lang/`.

**For translators:** Thanks to the automatic synchronization system, you don't need to manually track changes. When DELTAHUB updates, new keys will automatically be added to your language file (in English), and you can translate them at your convenience.

If you want to see what's new, you can monitor the commit history for changes to `src/assets/lang/lang_xx.json` in the repository.

---

## 📧 Submitting Your Translation

Once you are happy with your translation, I would love to include it in the official launcher! The best way to do this is to dm me in Discord or Telegram (@y_maintg), sending your `lang_xx.json` file (and any custom font if needed) to me.

Thank you for helping the DELTAHUB community!

---

## 🔧 Technical Details

### Language File Loading

- Language files are loaded from the user directory first, then fall back to bundled files if needed.
- The system automatically merges user customizations with bundled updates.
- Protected keys (with `_` prefix) take precedence over regular keys.

### Fallback System

- If a key is missing in the current language, the system falls back to English.
- If English is also missing the key, the key itself is displayed as a last resort.
- This ensures the application never shows empty or broken text.

### Qt Translation Files

DELTAHUB uses Qt's built-in translation system for standard UI elements (buttons, dialogs, etc.). The `qt_translation` field in metadata specifies which Qt translation file to use. These files are typically provided by Qt and don't need to be manually created.

### Plugin Localization

Plugins can also define their own localization dictionaries in their `main.py` file. These are automatically loaded and merged with DELTAHUB's main localization system, allowing plugins to be translated just like the main application.
