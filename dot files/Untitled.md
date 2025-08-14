# ️ **Alacritty Configuration & Keyboard Shortcuts – Ultimate Guide**

This document provides a complete overview of your Alacritty setup, including a detailed shortcut dashboard and the full configuration file structure.

---

## ️ **Alacritty Keyboard Shortcuts – Ultimate Dashboard**

> **ACTIVE** – Enabled and ready
> **DISABLED** – Present but commented out
> ⚪ **NOT CONFIGURED** – Not defined in config

---

### ️ System Controls

| Status | Shortcut | Description | Command |
| :----: | :------- | :---------- | :------ |
| **ACTIVE** | **Alt + Enter** | Toggle Fullscreen Mode | <pre><code>[[keyboard.bindings]]<br>key = "Enter"<br>mods = "Alt"<br>action = "ToggleFullscreen"</code></pre> |
| **ACTIVE** | **Ctrl + Shift + N** | Launch a new Alacritty instance | <pre><code>[[keyboard.bindings]]<br>key = "N"<br>mods = "Control\|Shift"<br>command = { program = "alacritty", args = ["--working-directory", "/home/user"] }</code></pre> |

---

### Font Size Adjustment

| Status | Shortcut | Description | Command |
| :----: | :------- | :---------- | :------ |
| **DISABLED** | **Ctrl + + (Plus)** | Increase Font Size | <pre><code># [[keyboard.bindings]]<br># key = "Plus"<br># mods = "Control"<br># action = "IncreaseFontSize"</code></pre> |
| **DISABLED** | **Ctrl + - (Minus)** | Decrease Font Size | <pre><code># [[keyboard.bindings]]<br># key = "Minus"<br># mods = "Control"<br># action = "DecreaseFontSize"</code></pre> |
| **DISABLED** | **Ctrl + 0 (Zero)** | Reset Font Size | <pre><code># [[keyboard.bindings]]<br># key = "Key0"<br># mods = "Control"<br># action = "ResetFontSize"</code></pre> |

---

### Clipboard Operations

| Status | Shortcut | Description | Command |
| :----: | :------- | :---------- | :------ |
| **DISABLED** | **Ctrl + Shift + C** | Copy selected text | <pre><code># [[keyboard.bindings]]<br># key = "C"<br># mods = "Control\|Shift"<br># action = "Copy"</code></pre> |
| **DISABLED** | **Ctrl + Shift + V** | Paste text from clipboard | <pre><code># [[keyboard.bindings]]<br># key = "V"<br># mods = "Control\|Shift"<br># action = "Paste"</code></pre> |

---

### Tmux Commands (Requires Tmux Prefix `Ctrl+Space`)

| Status | Shortcut | Description | Command |
| :----: | :------- | :---------- | :------ |
| **DISABLED** | **Ctrl + Alt + N** | ➕ Send "Ctrl+Space c" (Create new window) | <pre><code># [[keyboard.bindings]]<br># key = "N"<br># mods = "Control\|Alt"<br># chars = "\x00c"</code></pre> |
| **DISABLED** | **Ctrl + Alt + X** | ❌ Send "Ctrl+Space x" (Kill pane/window) | <pre><code># [[keyboard.bindings]]<br># key = "X"<br># mods = "Control\|Alt"<br># chars = "\x00x"</code></pre> |
| **DISABLED** | **Ctrl + Alt + V** | ↔️ Send 'Ctrl+Space "' (Split window vertically) | <pre><code># [[keyboard.bindings]]<br># key = "V"<br># mods = "Control\|Alt"<br># chars = '\x00"'</code></pre> |
| **DISABLED** | **Ctrl + Alt + H** | ↕️ Send "Ctrl+Space %" (Split window horizontally) | <pre><code># [[keyboard.bindings]]<br># key = "H"<br># mods = "Control\|Alt"<br># chars = "\x00%"</code></pre> |
| **DISABLED** | **Ctrl + Alt + O** | Send "Ctrl+Space o" (Select next pane) | <pre><code># [[keyboard.bindings]]<br># key = "O"<br># mods = "Control\|Alt"<br># chars = "\x00o"</code></pre> |
| **DISABLED** | **Ctrl + Alt + R** | Send "Ctrl+Space r" (Reload config) | <pre><code># [[keyboard.bindings]]<br># key = "R"<br># mods = "Control\|Alt"<br># chars = "\x00r"</code></pre> |
| **DISABLED** | **Ctrl + Alt + T** | Send "Ctrl+Space t" (Show clock / other cmd) | <pre><code># [[keyboard.bindings]]<br># key = "T"<br># mods = "Control\|Alt"<br># chars = "\x00t"</code></pre> |
| **DISABLED** | **Ctrl + Alt + L** | Send "Ctrl+Space ;" (Select last pane) | <pre><code># [[keyboard.bindings]]<br># key = "L"<br># mods = "Control\|Alt"<br># chars = "\x00;"</code></pre> |
| **DISABLED** | **Ctrl + Alt + W** | Send "Ctrl+Space &" (Kill window) | <pre><code># [[keyboard.bindings]]<br># key = "W"<br># mods = "Control\|Alt"<br># chars = "\x00&"</code></pre> |
| **DISABLED** | **Ctrl + Alt + S** | Send "Ctrl+Space s" (Choose session) | <pre><code># [[keyboard.bindings]]<br># key = "S"<br># mods = "Control\|Alt"<br># chars = "\x00s"</code></pre> |

---

### Search Operations

| Status | Shortcut | Description | Command |
| :----: | :------- | :---------- | :------ |
| **DISABLED** | **Ctrl + Shift + F** | Start searching forward in scrollback | <pre><code># [[keyboard.bindings]]<br># key = "F"<br># mods = "Control\|Shift"<br># action = "SearchForward"</code></pre> |
| **DISABLED** | **Ctrl + Shift + B** | Start searching backward in scrollback | <pre><code># [[keyboard.bindings]]<br># key = "B"<br># mods = "Control\|Shift"<br># action = "SearchBackward"</code></pre> |

---

### ⌨️ Vi Mode Toggle

| Status | Shortcut | Description | Command |
| :----: | :------- | :---------- | :------ |
| **DISABLED** | **Ctrl + V** | Toggle Vi mode for scrollback navigation | <pre><code># [[keyboard.bindings]]<br># key = "V"<br># mods = "Control"<br># action = "ToggleViMode"</code></pre> |

---

### URL/File Hints (Requires Hints Feature)

| Status | Shortcut | Description | Command |
| :----: | :------- | :---------- | :------ |
| **DISABLED** | **Ctrl + Shift + U** | Open URL/File hints | <pre><code># [hints]<br># ...<br># [[hints.enabled]]<br># ...<br># binding = { key = "U", mods = "Control\|Shift" }</code></pre> |

---

##  **Alacritty Configuration File Structure**

> **Note:** Alacritty uses the TOML format for its configuration file, typically located at `~/.config/alacritty/alacritty.toml`. Below is a representation of the structure and key options based on your provided file.

```toml
# ~/.config/alacritty/alacritty.toml
# ==============================================================================
#                            ALACRITTY CONFIGURATION FILE
# ==============================================================================
# Author: [Your Name]
# Date:   August 13, 2025
# Description: Configuration for Alacritty, a GPU-accelerated terminal emulator,
#              tailored for a Tmux and Neovim development workflow with a
#              Tokyo Night-inspired theme.

# === ENVIRONMENT ===
# Set environment variables for programs launched inside Alacritty.
[env]
# TERM is crucial for terminal capability detection by applications.
# 'alacritty' is the most accurate, but 'xterm-256color' ensures maximum compatibility.
# For Tmux/Neovim/Java tools, 'xterm-256color' is often a safe choice.
TERM = "xterm-256color"
# Example of setting another environment variable:
# WINIT_X11_SCALE_FACTOR = "1.0" # Force a specific DPI scale on X11

# === WINDOW ===
# Configure the Alacritty window's appearance and behavior.
[window]
# Pixel padding around the terminal grid within the window.
padding = { x = 6, y = 6 } # Adds a bit of space, similar to WezTerm config

# Decorations: Full, None, Transparent, Buttonless (macOS).
decorations = "Full"

# Startup mode: Windowed, Maximized, Fullscreen.
# startup_mode = "Windowed" # Default. Change to "Fullscreen" if desired.
# startup_mode = "Fullscreen" # Uncomment to start fullscreen

# === FONT ===
# Define the font used for terminal text.
[font]
# Font size in points.
size = 12.0 # Adjust to your preference

# Offset for extra space around characters.
# offset = { x = 0, y = 0 }

# Offset for positioning glyphs within their cells.
# glyph_offset = { x = 0, y = 0 }

# Use built-in font for box drawing characters (improves rendering).
# builtin_box_drawing = true # Usually good to keep enabled

# === FONT FACES ===
# Specify the font family and style for different text weights.
# Ensure the specified fonts are installed on your system.
# Using a Nerd Font like FiraCode Nerd Font provides icons/glyphs for tools like Neovim.
[font.normal]
family = "FiraCode Nerd Font" # Primary font
style = "Retina"              # Or "Regular", "Medium" depending on your preference

# [font.bold]
# family = "FiraCode Nerd Font"
# style = "Bold"

# [font.italic]
# family = "FiraCode Nerd Font"
# style = "Italic"

# [font.bold_italic]
# family = "FiraCode Nerd Font"
# style = "Bold Italic"

# === COLORS ===
# Define the color scheme. This example uses a variant of Tokyo Night.
# You can find many themes online and convert them to TOML format.
# This section defines the palette used for text and backgrounds.
[colors.primary]
background = "#1a1b26" # Tokyo Night background
foreground = "#c0caf5" # Tokyo Night foreground/text

# [colors.cursor] # Customize cursor color if desired
# text = "#1a1b26"   # Color of text under cursor
# cursor = "#c0caf5" # Color of the cursor itself

# Normal colors (ANSI 16 color palette)
[colors.normal]
black = "#15161e"
red = "#f7768e"
green = "#9ece6a"
yellow = "#e0af68"
blue = "#7aa2f7"
magenta = "#bb9af7"
cyan = "#7dcfff"
white = "#a9b1d6"

# Bright colors (ANSI 16 color palette)
[colors.bright]
black = "#414868"
red = "#f7768e"
green = "#9ece6a"
yellow = "#e0af68"
blue = "#7aa2f7"
magenta = "#bb9af7"
cyan = "#7dcfff"
white = "#c0caf5"

# === SHELL ===
# Specify the command to run as your shell.
# This is crucial for launching Tmux automatically.
# To make every Alacritty window/tab start Tmux:
[terminal.shell]
# Find the correct path using `which tmux`
program = "/usr/bin/tmux" # Adjust path if necessary (e.g., /bin/tmux)
# Arguments for the tmux command.
# `new-session -A` attaches to an existing session named 'default' or creates it.
args = ["new-session", "-A"]
# Example for a named session:
# args = ["new-session", "-A", "-s", "main"]

# === KEY BINDINGS ===
# Define custom keyboard shortcuts.
# Alacritty keybindings mainly send strings/keys or perform simple actions.
# Complex window/pane management is handled by Tmux.

# System Controls
[[keyboard.bindings]]
key = "Enter"
mods = "Alt"
action = "ToggleFullscreen"

[[keyboard.bindings]]
key = "N"
mods = "Control|Shift"
command = { program = "alacritty", args = ["--working-directory", "/home/user"] }

# Font Size Adjustment
# [[keyboard.bindings]]
# key = "Plus"
# mods = "Control"
# action = "IncreaseFontSize"

# [[keyboard.bindings]]
# key = "Minus"
# mods = "Control"
# action = "DecreaseFontSize"

# [[keyboard.bindings]]
# key = "Key0"
# mods = "Control"
# action = "ResetFontSize"

# Clipboard Operations
# [[keyboard.bindings]]
# key = "C"
# mods = "Control|Shift"
# action = "Copy"

# [[keyboard.bindings]]
# key = "V"
# mods = "Control|Shift"
# action = "Paste"

# Tmux Commands (Requires Tmux Prefix `Ctrl+Space`)
# [[keyboard.bindings]]
# key = "N"
# mods = "Control|Alt"
# chars = "\x00c"

# [[keyboard.bindings]]
# key = "X"
# mods = "Control|Alt"
# chars = "\x00x"

# [[keyboard.bindings]]
# key = "V"
# mods = "Control|Alt"
# chars = '\x00"'

# [[keyboard.bindings]]
# key = "H"
# mods = "Control|Alt"
# chars = "\x00%"

# [[keyboard.bindings]]
# key = "O"
# mods = "Control|Alt"
# chars = "\x00o"

# [[keyboard.bindings]]
# key = "R"
# mods = "Control|Alt"
# chars = "\x00r"

# [[keyboard.bindings]]
# key = "T"
# mods = "Control|Alt"
# chars = "\x00t"

# [[keyboard.bindings]]
# key = "L"
# mods = "Control|Alt"
# chars = "\x00;"

# [[keyboard.bindings]]
# key = "W"
# mods = "Control|Alt"
# chars = "\x00&"

# [[keyboard.bindings]]
# key = "S"
# mods = "Control|Alt"
# chars = "\x00s"

# Search Operations
# [[keyboard.bindings]]
# key = "F"
# mods = "Control|Shift"
# action = "SearchForward"

# [[keyboard.bindings]]
# key = "B"
# mods = "Control|Shift"
# action = "SearchBackward"

# Vi Mode Toggle
# [[keyboard.bindings]]
# key = "V"
# mods = "Control"
# action = "ToggleViMode"

# URL/File Hints (Requires Hints Feature)
# [hints]
# # ...
# # [[hints.enabled]]
# # ...
# # binding = { key = "U", mods = "Control|Shift" }

# === NOTES ===
# - Restart Alacritty or use `Ctrl+Shift+R` (if live_config_reload is true) to reload the config.
# - Ensure FiraCode Nerd Font is installed for proper icon/glyph rendering.
# - For Tmux key bindings, ensure Tmux prefix is Ctrl+Space and adjust chars accordingly.
# - Use `alacritty --print-events` for debugging key bindings or events.
# - Find additional themes at https://github.com/alacritty/alacritty-theme or create your own.
```