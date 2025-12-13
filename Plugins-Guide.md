# 🔌 **DELTAHUB** Plugins Guide

Welcome to the comprehensive guide for **DELTAHUB Plugins System**! This document covers everything you need to know about plugins, whether you're a user who wants to install and manage plugins, or a developer who wants to create your own plugins.

---

## 📖 Table of Contents

### For Users

1. [What are Plugins?](#what-are-plugins)
2. [Installing Plugins](#installing-plugins)
3. [Managing Plugins](#managing-plugins)
4. [Plugin Status](#plugin-status)
5. [Troubleshooting](#troubleshooting)

### For Developers

1. [Creating a Plugin](#creating-a-plugin)
2. [Plugin Structure](#plugin-structure)
3. [Plugin Metadata](#plugin-metadata)
4. [Localization](#localization)
5. [UI Plugins](#ui-plugins)
6. [Background Plugins (Hooks)](#background-plugins-hooks)
7. [Plugin API](#plugin-api)
8. [Examples](#examples)
9. [Distribution](#distribution)

---

## 👥 For Users

### What are Plugins?

Plugins are extensions that add new functionality to DELTAHUB. They can:

- **Add new tabs** to the main interface
- **Execute background tasks** when specific events occur (e.g., game launch/exit)
- **Enhance existing features** or add completely new ones
- **Integrate with external services** or tools

Plugins are installed in the `plugins` folder and can be enabled, disabled, or removed at any time.

### Installing Plugins

There are three ways to install plugins in DELTAHUB:

#### Method 1: Search Plugins

1. Open DELTAHUB and navigate to the **Plugins** tab (after the Library tab)
2. Click the **"Search Plugins"** button at the top
3. This will open the plugins list page in your browser
4. Download a plugin archive (ZIP, 7Z, RAR, TAR.GZ, or LZMA)
5. Use **Method 2** or **Method 3** to install it

#### Method 2: Import from File

1. In the **Plugins** tab, click **"Import Plugins"**
2. Select **"Directly"** (import from file)
3. Choose the plugin archive file from your computer
4. The plugin will be automatically extracted and installed
5. The plugin list will update automatically

#### Method 3: Import from URL

1. In the **Plugins** tab, click **"Import Plugins"**
2. Select **"By URL"**
3. Enter a direct download link to the plugin archive
4. The plugin will be downloaded and installed automatically
5. The plugin list will update automatically

#### Method 4: One-Click Installation (deltahub://)

Some plugins support one-click installation via `deltahub://` URLs:

1. Click a `deltahub://{URL}` link (e.g., in a browser or document)
2. DELTAHUB will automatically download and install the plugin
3. The plugin will be validated (checked for `plugin_init.py`)
4. If valid, it will be installed; otherwise, installation will fail gracefully

**Example:** `deltahub://https://example.com/plugin.zip`

### Managing Plugins

#### Viewing Installed Plugins

- Open the **Plugins** tab to see all installed plugins
- Each plugin displays:
  - **Name** and **Version**
  - **Status indicator** (● green = enabled, ● orange = disabled, ● red = broken)
  - **Description** (if provided)
  - **Installation date**
  - **Icon** (if `_icon.png` or `icon.png` is present in the plugin folder)

#### Enabling/Disabling Plugins

1. Click on a plugin to select it
2. Click the **"Enable"** or **"Disable"** button
3. Changes take effect immediately:
   - UI tabs will appear/disappear
   - Background hooks will start/stop working
   - No application restart required

#### Deleting Plugins

1. Click on a plugin to select it
2. Click the **"Delete"** button
3. Confirm the deletion
4. The plugin folder will be removed from the `plugins` directory
5. The plugin list will update automatically

### Plugin Status

Plugins can have three statuses:

- **🟢 Enabled**: Plugin is active and working
- **🟠 Disabled**: Plugin is installed but not active (won't execute hooks or show tabs)
- **🔴 Broken**: Plugin has errors (e.g., missing `plugin_init.py`, syntax errors, import errors)

Broken plugins display an error message that can help you diagnose the issue.

### Troubleshooting

#### Plugin Not Showing Up

- Check if the plugin archive was extracted correctly
- Ensure `plugin_init.py` exists in the plugin folder
- Check the plugin status (may be broken)
- Try disabling and re-enabling the plugin

#### Plugin Not Working

- Check if the plugin is enabled
- Look for error messages in the plugin status
- Verify the plugin version is compatible with your DELTAHUB version
- Check the plugin's documentation for requirements

#### Plugin Causing Issues

- Disable the plugin to stop its functionality
- Delete the plugin if it's causing critical problems
- Report the issue to the plugin developer

---

## 👨‍💻 For Developers

### Creating a Plugin

To create a plugin for DELTAHUB, you need:

1. **Python 3.x** knowledge
2. **PyQt6** familiarity (for UI plugins)
3. A basic understanding of DELTAHUB's architecture

### Plugin Structure

A plugin is a folder containing at least one file: `plugin_init.py`. The folder structure should look like this:

```
your_plugin_name/
├── plugin_init.py   # Required: Main plugin file
├── _icon.png        # Optional: Plugin icon (80x80 recommended)
├── ui.py            # Optional: Additional UI code
└── other_files...   # Optional: Any other files your plugin needs
```

The plugin folder name becomes the plugin's internal identifier, so use a unique, descriptive name.

### Plugin Metadata

Every plugin must define the following metadata in `plugin_init.py`:

#### Required Fields

```python
PLUGIN_NAME = "your_plugin_name_key"  # You can use localization key for plugin name
VERSION = "1.0.0"                     # Plugin version (format: X.X.X)
DESCRIPTION = "Your plugin description" # Single-line description
```

#### Optional Fields

```python
PLUGIN_ID = "your_plugin_id"  # Unique plugin identifier (used for config prefixes). If not provided, plugin folder name is used
AUTHOR = "Author Name"        # Plugin author (optional, displayed in plugin plaque)
TAB_HIDE = False              # Set to True to hide the plugin tab (for background-only plugins)
```

**Example:**

```python
PLUGIN_ID = "my_plugin"       # Unique identifier for this plugin
PLUGIN_NAME = "my_plugin_name"  # Localization key for display name
VERSION = "1.0.0"
AUTHOR = "Your Name"          # Optional
DESCRIPTION = "A plugin that does something amazing"
TAB_HIDE = False  # Show tab in UI
```

**Note:** If `PLUGIN_ID` is not specified, the plugin folder name will be used as the identifier. `PLUGIN_ID` is used for configuration prefixes and should be unique across all plugins.

### Localization

Plugins support multiple languages through localization dictionaries. Define translations in `main.py`:

```python
LANG_EN = {
    "your_plugin_name_key": "Your Plugin Name",
    "your_message_key": "Your message in English"
}

LANG_RU = {
    "your_plugin_name_key": "Название вашего плагина",
    "your_message_key": "Ваше сообщение на русском"
}

# Add more languages as needed (LANG_DE, LANG_ZH_CN, etc.)
```

**Accessing translations in your plugin:**

Translations are automatically prefixed with your plugin ID. When accessing translations, you should use the prefixed key format:

```python
def on_tab_open(main_app_instance):
    tr = main_app_instance.lang_manager.get_text
    # Use prefixed key: plugin_id.key_name
    message = tr("your_plugin_id.your_message_key")
    # Or use the plugin-specific translation function
    plugin_tr = main_app_instance.lang_manager.get_plugin_tr("your_plugin_id")
    message = plugin_tr("your_message_key")  # Automatically prefixed
```

**Note:** DELTAHUB automatically loads your plugin's translations when the plugin is loaded. The translations are merged into the main translation system with your plugin ID as a prefix, ensuring no conflicts with other plugins or the main application.

### UI Plugins

UI plugins add new tabs to the DELTAHUB interface. There are two ways to create UI plugins:

#### Method 1: Simple UI (on_tab_open)

Use `on_tab_open` for simple UIs that don't need persistent state:

```python
def on_tab_open(main_app_instance):
    """
    Called when the plugin's tab is clicked.
    Returns None to return to the previous tab after execution.
    """
    from PyQt6.QtWidgets import QMessageBox
    tr = main_app_instance.lang_manager.get_text
    QMessageBox.information(main_app_instance, tr("title_key"), tr("message_key"))
    return None  # Return None to close the tab
```

#### Method 2: Full UI (page_init)

Use `page_init` for complex UIs that need to persist:

```python
def page_init(main_app_instance):
    """
    Called when the plugin's tab is first opened.
    Returns a QWidget instance to be displayed in the tab.
    """
    from PyQt6.QtWidgets import QWidget, QVBoxLayout, QLabel
    tr = main_app_instance.lang_manager.get_text
    
    # Create your UI widget
    widget = QWidget()
    layout = QVBoxLayout(widget)
    
    label = QLabel(tr("your_label_key"))
    layout.addWidget(label)
    
    # Add more widgets...
    
    return widget  # Return the widget to display in the tab
```

**Loading external UI files:**

```python
def page_init(main_app_instance):
    import importlib.util
    import os
    
    plugin_dir = os.path.dirname(__file__)
    ui_path = os.path.join(plugin_dir, "ui.py")
    
    spec = importlib.util.spec_from_file_location("plugin_ui", ui_path)
    ui_module = importlib.util.module_from_spec(spec)
    spec.loader.exec_module(ui_module)
    
    widget = ui_module.YourWidgetClass(main_app_instance)
    return widget
```

### Background Plugins (Hooks)

Background plugins execute code when specific events occur. They don't need a UI tab (set `TAB_HIDE = True`).

#### Available Hooks

DELTAHUB provides **4 hooks** that are called at different stages of the game launch/exit lifecycle. Each hook serves a different purpose:

##### on_before_game_launch

Called **before** the game process is started (after mods are prepared but before the executable is launched):

```python
def on_before_game_launch(main_app_instance):
    """
    Called before the game process is started.
    Use this for setup tasks that need to happen before launch.
    """
    tr = main_app_instance.lang_manager.get_text
    # Your code here
    print("About to launch game!")
```

**When it runs:** After mods are merged/prepared, but before the game executable is actually started.

##### on_after_game_launch

Called **after** the game process has been started (immediately after the executable is launched):

```python
def on_after_game_launch(main_app_instance):
    """
    Called after the game process has been started.
    Use this for tasks that should happen right after launch.
    """
    tr = main_app_instance.lang_manager.get_text
    # Your code here
    print("Game launched!")
```

**When it runs:** Immediately after the game executable process is started, but the game may still be loading.

##### on_before_game_exit

Called **before** the game process exits (when DELTAHUB detects the game is closing):

```python
def on_before_game_exit(main_app_instance):
    """
    Called before the game process exits.
    Use this for cleanup tasks that need to happen before the game closes.
    """
    tr = main_app_instance.lang_manager.get_text
    # Your code here
    print("Game is about to exit!")
```

**When it runs:** When DELTAHUB detects the game process is about to terminate, but before file restoration begins.

##### on_after_game_exit

Called **after** the game has fully exited and files have been restored:

```python
def on_after_game_exit(main_app_instance):
    """
    Called after the game has fully exited and files are restored.
    Use this for final cleanup or post-game tasks.
    """
    tr = main_app_instance.lang_manager.get_text
    # Your code here
    print("Game has exited and files restored!")
```

**When it runs:** After the game process has terminated and DELTAHUB has restored original game files.

#### Hook Execution Order

The hooks are executed in this order during a game session:

1. `on_before_game_launch` - Before game starts
2. `on_after_game_launch` - After game starts
3. `on_before_game_exit` - Before game exits
4. `on_after_game_exit` - After game exits and files restored

### Plugin API

Plugins can access DELTAHUB functionality through the `main_app_instance` parameter. For safer and more controlled access, plugins can also use the `PluginAPI` class, which is automatically created for each loaded plugin.

**Accessing PluginAPI:**

The `PluginAPI` instance is available through the plugin's API instance stored in the plugin manager. When a plugin's tab is open, you can access it via `main_app_instance.plugin_api` (if available), or you can access it through the plugin manager:

```python
def on_tab_open(main_app_instance):
    # Access PluginAPI through plugin manager
    plugin_manager = main_app_instance.plugin_manager
    plugin_api = plugin_manager.get_plugin_api("your_plugin_id")
    
    if plugin_api:
        # Use PluginAPI methods
        config_value = plugin_api.get_config("my_setting", "default")
        plugin_api.set_config("my_setting", "new_value")
```

**Note:** Currently, plugins primarily access functionality through `main_app_instance`, but `PluginAPI` provides additional helper methods for configuration management and safer access patterns.

**Available PluginAPI methods:**

- `get_config(key, default)` - Get a configuration value
- `set_config(key, value)` - Set a configuration value
- `get_mods()` - Get a list of all installed mods
- `get_mod_by_key(key)` - Get a specific mod by its key
- `get_app_state()` - Get the application state object
- `get_game_mode()` - Get the current game mode class name
- `is_game_running()` - Check if a game is currently running
- `show_message(message_type, title, message)` - Show a message to the user
- `log(level, message)` - Log a message (level: 'debug', 'info', 'warning', 'error')

#### Accessing Application State

```python
def on_tab_open(main_app_instance):
    # Access app state
    app_state = main_app_instance.app_state
    
    # Get current game mode
    game_mode = app_state.game_mode
    
    # Get installed mods
    mods = app_state.all_mods
    
    # Check if game is running
    is_running = app_state.game_is_running
```

#### Accessing Managers

```python
def on_tab_open(main_app_instance):
    # Feedback manager (show messages, update status)
    feedback_manager = main_app_instance.feedback_manager
    feedback_manager.update_status("Hello from plugin!", "#00FF00")
    
    # Mod manager
    mod_manager = main_app_instance.mod_manager
    
    # Settings manager
    settings_manager = main_app_instance.settings_manager
    
    # Localization manager
    lang_manager = main_app_instance.lang_manager
    tr = lang_manager.get_text
```

#### Showing Messages

```python
def on_tab_open(main_app_instance):
    from PyQt6.QtWidgets import QMessageBox
    
    # Information message
    QMessageBox.information(main_app_instance, "Title", "Message")
    
    # Warning message
    QMessageBox.warning(main_app_instance, "Title", "Message")
    
    # Error message
    QMessageBox.critical(main_app_instance, "Title", "Message")
    
    # Question dialog
    reply = QMessageBox.question(main_app_instance, "Title", "Question?",
                                  QMessageBox.StandardButton.Yes | QMessageBox.StandardButton.No)
    if reply == QMessageBox.StandardButton.Yes:
        # User clicked Yes
        pass
```

### Examples

#### Example 1: Simple Message Plugin

```python
from PyQt6.QtWidgets import QMessageBox

PLUGIN_NAME = "simple_message_plugin"
VERSION = "1.0.0"
DESCRIPTION = "Shows a message when the tab is opened"
TAB_HIDE = False

LANG_EN = {
    "simple_message_plugin": "Simple Message Plugin",
    "message_title": "Hello!",
    "message_text": "This is a simple plugin!"
}

LANG_RU = {
    "simple_message_plugin": "Простой плагин сообщений",
    "message_title": "Привет!",
    "message_text": "Это простой плагин!"
}

def on_tab_open(main_app_instance):
    tr = main_app_instance.lang_manager.get_text
    QMessageBox.information(main_app_instance, tr("message_title"), tr("message_text"))
    return None
```

#### Example 2: Background Event Logger

```python
import os
import logging

PLUGIN_NAME = "event_logger"
VERSION = "1.0.0"
DESCRIPTION = "Logs game launch and exit events"
TAB_HIDE = True  # Background plugin, no UI

LANG_EN = {
    "event_logger": "Event Logger",
    "log_game_launch": "Game launched",
    "log_game_exit": "Game exited"
}

LANG_RU = {
    "event_logger": "Логгер событий",
    "log_game_launch": "Игра запущена",
    "log_game_exit": "Игра закрыта"
}

# Setup logging
log_file_path = os.path.join(os.path.dirname(__file__), 'events.log')
logging.basicConfig(filename=log_file_path, level=logging.INFO,
                    format='%(asctime)s - %(message)s', datefmt='%Y-%m-%d %H:%M:%S')

def log_event(message):
    logging.info(message)
    print(f"[Event Logger]: {message}")

def on_after_game_launch(main_app_instance):
    tr = main_app_instance.lang_manager.get_text
    log_event(tr("log_game_launch"))

def on_before_game_exit(main_app_instance):
    tr = main_app_instance.lang_manager.get_text
    log_event(tr("log_game_exit"))
```

#### Example 3: System Monitor Tab

```python
import importlib.util
import os
from PyQt6.QtWidgets import QLabel
from PyQt6.QtCore import Qt

PLUGIN_NAME = "system_monitor"
VERSION = "1.0.0"
DESCRIPTION = "Displays system monitoring information"
TAB_HIDE = False

LANG_EN = {
    "system_monitor": "System Monitor",
    "system_monitor_error": "Failed to load System Monitor UI"
}

def page_init(main_app_instance):
    try:
        plugin_dir = os.path.dirname(__file__)
        ui_path = os.path.join(plugin_dir, "ui.py")
        
        spec = importlib.util.spec_from_file_location("plugin_ui", ui_path)
        ui_module = importlib.util.module_from_spec(spec)
        spec.loader.exec_module(ui_module)
        
        widget = ui_module.SystemMonitorWidget(main_app_instance)
        return widget
    except Exception as e:
        tr = main_app_instance.lang_manager.get_text
        error_label = QLabel(f"{tr('system_monitor_error')}\n\nError: {e}")
        error_label.setAlignment(Qt.AlignmentFlag.AlignCenter)
        return error_label
```

See the `plugins_example` folder in the DELTAHUB repository for more complete examples.

### Distribution

#### Creating a Plugin Archive

1. Create a folder with your plugin files
2. Ensure `plugin_init.py` is in the root of the folder
3. Compress the folder into a ZIP, 7Z, RAR, TAR.GZ, or LZMA archive
4. The archive should extract to a folder containing `plugin_init.py`

**Structure example:**

```
my_plugin.zip
└── my_plugin/
    ├── plugin_init.py
    ├── _icon.png
    └── other_files...
```

#### Publishing Your Plugin

##### For Public Distribution

To publish your plugin for all DELTAHUB users to discover:

1. **Upload your plugin archive** to a file hosting service (GitHub Releases, Dropbox, Google Drive, etc.)
2. **Get a direct download link** to the archive
3. **Create a Pull Request** to the [DELTAHUB Plugins List](https://github.com/y114git/ylauncherdata/blob/main/PLUGINS.md):
   - Fork the `ylauncherdata` repository
   - Edit `PLUGINS.md` and add your plugin information following the format specified in the file
   - Include: plugin name, description, version, author, download link, and other required information
   - Submit a Pull Request
   - Once approved, your plugin will appear in the official plugins list

**Note:** The `PLUGINS.md` file contains detailed instructions on the required format and information for plugin submissions.

##### For Private/Personal Distribution

1. **Upload your plugin archive** to a file hosting service
2. **Get a direct download link** to the archive
3. **Share the link** directly with users
4. **Optional:** Create a `deltahub://` link for one-click installation:

   ```
   deltahub://https://example.com/my_plugin.zip
   ```

#### Best Practices

- **Version your plugins** using semantic versioning (X.X.X)
- **Test your plugin** before publishing
- **Document your plugin** with a README or description
- **Handle errors gracefully** with try-except blocks
- **Use localization** for user-facing text
- **Keep plugins lightweight** and efficient
- **Respect user privacy** and don't collect unnecessary data

### Plugin Icons

Plugins can have custom icons displayed in the plugin list:

1. Place an icon file named `_icon.png`, `_icon.jpg`, `icon.png`, or `icon.jpg` in your plugin folder
2. Supported formats: PNG, JPG, JPEG, ICO, BMP, GIF, SVG
3. Recommended size: 80x80 pixels (will be automatically scaled and cropped to square)
4. The icon will be displayed in the plugin plaque in the Plugins tab

### Plugin Configuration

Plugins can store configuration in DELTAHUB's local config. There are two recommended approaches:

#### Method 1: Using PluginAPI (Recommended)

The `PluginAPI` class provides convenient methods for managing plugin configuration:

```python
def on_tab_open(main_app_instance):
    plugin_manager = main_app_instance.plugin_manager
    plugin_api = plugin_manager.get_plugin_api("your_plugin_id")
    
    if plugin_api:
        # Read config
        my_setting = plugin_api.get_config("my_setting", "default_value")
        
        # Write config
        plugin_api.set_config("my_setting", "new_value")
```

**Benefits:**

- Configuration is automatically prefixed with your plugin ID
- No need to manually save configuration
- Isolated from other plugins' configuration

#### Method 2: Direct Access to Settings Manager

For more advanced use cases, you can access the settings manager directly:

```python
def on_tab_open(main_app_instance):
    settings_manager = main_app_instance.settings_manager
    local_config = main_app_instance.app_state.local_config
    
    # Read config
    my_setting = local_config.get('my_plugin_setting', 'default_value')
    
    # Write config
    local_config['my_plugin_setting'] = 'new_value'
    settings_manager.write_local_config()
```

**Note:** For simple configuration, storing values directly in `main.py` as module-level variables is also acceptable, as requested by the DELTAHUB architecture.

---

## 🔧 Technical Details

### Plugin Loading Process

1. DELTAHUB scans the `plugins` directory
2. Archives (ZIP, 7Z, etc.) are automatically extracted to folders
3. Each folder is checked for `plugin_init.py`
4. `plugin_init.py` is loaded as a Python module
5. Metadata (PLUGIN_ID, PLUGIN_NAME, VERSION, DESCRIPTION, AUTHOR) is extracted
6. Plugin ID is determined: uses `PLUGIN_ID` if provided, otherwise uses folder name
7. Localization dictionaries (LANG_EN, LANG_RU, etc.) are registered with plugin ID prefix
8. PluginAPI instance is created for the plugin (if app_window is available)
9. Hooks (on_before_game_launch, on_after_game_launch, on_before_game_exit, on_after_game_exit) are registered
10. UI functions (on_tab_open, page_init) are registered
11. Plugin tab is added to the interface (if TAB_HIDE is False)
12. Plugin is marked as enabled/disabled based on user settings

### Plugin Isolation

- Plugins are loaded in the same Python process as DELTAHUB
- Plugins have access to DELTAHUB's modules and state
- Plugins should be careful not to modify core DELTAHUB functionality
- Errors in plugins are caught and displayed to users

### Error Handling

- Plugin errors are caught and stored in `_plugin_errors`
- Broken plugins are marked with a red status indicator
- Error messages are displayed in the plugin list
- Plugins can continue running even if one plugin has errors

---

## 📚 Additional Resources

- **Example Plugins:** Check the `plugins_example` folder in the DELTAHUB repository
- **Plugin List:** Visit the plugins list page (link in the Plugins tab)
- **Issues:** Report plugin-related issues on the DELTAHUB GitHub issues page
- **Community:** Join the DELTAHUB Discord or Telegram for plugin development discussions

---

## ❓ FAQ

### For Users

**Q: Can I install multiple plugins?**  
A: Yes! You can install as many plugins as you want.

**Q: Do plugins affect game performance?**  
A: Most plugins have minimal impact. Background plugins run only during specific events, and UI plugins only when their tab is open.

**Q: Can I disable a plugin without deleting it?**  
A: Yes! Use the Enable/Disable button in the Plugins tab.

**Q: How do I update a plugin?**  
A: Delete the old plugin and install the new version, or replace the plugin folder manually.

### For Developers

**Q: Can I use external Python packages?**  
A: Plugins run in DELTAHUB's Python environment, so you can use packages that DELTAHUB already includes (like PyQt6). For additional packages, you may need to bundle them with your plugin.

**Q: Can plugins modify game files?**  
A: Plugins have access to DELTAHUB's functionality, but should not directly modify game files. Use DELTAHUB's mod system for game file modifications.

**Q: How do I debug my plugin?**  
A: Use Python's `print()` or `logging` module. Check DELTAHUB's console output or log files for plugin messages.

**Q: Can plugins communicate with each other?**  
A: Not directly. Plugins are isolated and should work independently. If you need shared functionality, consider creating a shared library or using DELTAHUB's API.
