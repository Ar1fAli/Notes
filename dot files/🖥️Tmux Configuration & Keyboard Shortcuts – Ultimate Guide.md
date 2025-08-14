Okay, here is a single, comprehensive Markdown file that merges the advanced Tmux configuration details, the GUI-style shortcut dashboard, and the complete configuration file content.

---

# 🖥️ **Tmux Configuration & Keyboard Shortcuts – Ultimate Guide**

This document provides a complete overview of your advanced Tmux setup, including a detailed shortcut dashboard and the full configuration file.

---

## 🎛️ **Tmux Keyboard Shortcuts – Ultimate Dashboard**

> 🟢 **ACTIVE** – Enabled and ready  
> 🔴 **DISABLED** – Present but commented out  
> ⚪ **NOT CONFIGURED** – Not defined in config  
> 📦 **PLUGIN** – Requires specific plugin  
> 🖱️ **MOUSE** – Mouse-driven action  
> ⌨️ **VI MODE** – Vi-style keybinding in Copy/Command mode  

---

### 🎛️ Configuration & Session Management

| Status | Context | Shortcut | Description | Command |
| :----: | :------ | :------- | :---------- | :------ |
| 🟢 **ACTIVE** | `Prefix` | **r** | 🔄 Reload Tmux config file | <pre><code>bind r source-file ~/.config/tmux/tmux.conf \; display-message "Tmux config reloaded!"</code></pre> |
| 🔴 **DISABLED** | `Prefix` | **Shift+C** | ➕ Create a new named session | <pre><code># bind C command-prompt -p "New session name:" "new-session -s '%%'"</code></pre> |
| 🔴 **DISABLED** | `Prefix` | **S** | 📜 Choose session from list | <pre><code># bind S choose-session</code></pre> |

---

### 🪟 Window Management

| Status | Context | Shortcut | Description | Command |
| :----: | :------ | :------- | :---------- | :------ |
| 🟢 **ACTIVE** | `Prefix` | **c** | 🆕 Create new window (same dir) | <pre><code>bind c new-window -c "#{pane_current_path}"</code></pre> |
| 🔴 **DISABLED** | `Prefix` | **,** | ✏️ Rename current window | <pre><code># bind , command-prompt -p "Rename window:" "rename-window '%%'"</code></pre> |
| 🔴 **DISABLED** | `Prefix` | **R** | 🔢 *Example:* Select pane by index | <pre><code># bind R command-prompt -I "#{pane_index}" "select-pane -t :.%%"</code></pre> |

---

### 🧱 Pane Management

#### 🪓 Splitting & Zooming

| Status | Context | Shortcut | Description | Command |
| :----: | :------ | :------- | :---------- | :------ |
| 🟢 **ACTIVE** | `Prefix` | **\\** | ↔️ Split window horizontally | <pre><code>bind \\ split-window -h -c "#{pane_current_path}"</code></pre> |
| 🟢 **ACTIVE** | `Prefix` | **-** | ↕️ Split window vertically | <pre><code>bind - split-window -v -c "#{pane_current_path}"</code></pre> |
| 🟢 **ACTIVE** | `Prefix` | **m** | 🔍 Maximize/Zoom current pane | <pre><code>bind -r m resize-pane -Z</code></pre> |

#### ↔️ Resizing (Repeatable with `-r`)

| Status | Context | Shortcut | Description | Command |
| :----: | :------ | :------- | :---------- | :------ |
| 🟢 **ACTIVE** | `Prefix` | **h** | ⬅️ Resize pane left | <pre><code>bind -r h resize-pane -L 5</code></pre> |
| 🟢 **ACTIVE** | `Prefix` | **j** | ⬇️ Resize pane down | <pre><code>bind -r j resize-pane -D 5</code></pre> |
| 🟢 **ACTIVE** | `Prefix` | **k** | ⬆️ Resize pane up | <pre><code>bind -r k resize-pane -U 5</code></pre> |
| 🟢 **ACTIVE** | `Prefix` | **l** | ➡️ Resize pane right | <pre><code>bind -r l resize-pane -R 5</code></pre> |

#### 🧭 Navigation (Vi-Style, No Prefix)

| Status | Context | Shortcut | Description | Command |
| :----: | :------ | :------- | :---------- | :------ |
| 🟢 **ACTIVE** | *None* | **Alt+h** | ⬅️ Switch to left pane | <pre><code>bind -n M-h select-pane -L</code></pre> |
| 🟢 **ACTIVE** | *None* | **Alt+j** | ⬇️ Switch to pane below | <pre><code>bind -n M-j select-pane -D</code></pre> |
| 🟢 **ACTIVE** | *None* | **Alt+k** | ⬆️ Switch to pane above | <pre><code>bind -n M-k select-pane -U</code></pre> |
| 🟢 **ACTIVE** | *None* | **Alt+l** | ➡️ Switch to right pane | <pre><code>bind -n M-l select-pane -R</code></pre> |

#### 🔗 Synchronization (Commented)

| Status | Context | Shortcut | Description | Command |
| :----: | :------ | :------- | :---------- | :------ |
| 🔴 **DISABLED** | `Prefix` | **y** | 🔄 Enable synchronize-panes | <pre><code># bind y setw synchronize-panes on \; display-message 'Sync panes ON'</code></pre> |
| 🔴 **DISABLED** | `Prefix` | **u** | ✂️ Disable synchronize-panes | <pre><code># bind u setw synchronize-panes off \; display-message 'Sync panes OFF'</code></pre> |

---

### 📋 Copy Mode & Clipboard

#### 🖱️ Mouse Actions

| Status | Context | Shortcut | Description | Command |
| :----: | :------ | :------- | :---------- | :------ |
| 🟢 **ACTIVE** | Copy Mode | **MouseDrag** | 🖱️ Select text (drag) | <pre><code># Default Tmux behavior</code></pre> |
| 🟢 **ACTIVE** | Copy Mode | **MouseDragEnd** | 🚫 *(Disabled)* Exit copy mode after drag | <pre><code>unbind -T copy-mode-vi MouseDragEnd1Pane</code></pre> |

#### ⌨️ Vi-Style Keys (In Copy Mode)

| Status | Context | Shortcut | Description | Command |
| :----: | :------ | :------- | :---------- | :------ |
| 🟢 **ACTIVE** | Copy Mode | **v** | 📍 Begin selection | <pre><code>bind-key -T copy-mode-vi 'v' send -X begin-selection</code></pre> |
| 🟢 **ACTIVE** | Copy Mode | **y** | 📋 Copy selection to system clipboard (`xclip`) | <pre><code>bind -T copy-mode-vi 'y' send-keys -X copy-pipe-and-cancel "xclip -selection clipboard"</code></pre> |
| 🟢 **ACTIVE** | Copy Mode | **Y** | 📏 Copy from cursor to end of line | <pre><code>bind-key -T copy-mode-vi 'Y' send-keys -X copy-end-of-line</code></pre> |
| 🟢 **ACTIVE** | Copy Mode | **Ctrl+v** | 🧊 Toggle rectangle (block) selection | <pre><code>bind-key -T copy-mode-vi 'C-v' send-keys -X rectangle-toggle</code></pre> |

#### 📌 Buffer Operations

| Status | Context | Shortcut | Description | Command |
| :----: | :------ | :------- | :---------- | :------ |
| 🟢 **ACTIVE** | `Prefix` | **P** | 📥 Paste from the Tmux buffer | <pre><code>bind P paste-buffer</code></pre> |
| 🔴 **DISABLED** | `Prefix` | **b** | 📑 Choose buffer to paste | <pre><code># bind b choose-buffer \; display-message "Choose buffer to paste"</code></pre> |

---

### 🧩 Custom Commands & Plugins

| Status | Context | Shortcut | Description | Command |
| :----: | :------ | :------- | :---------- | :------ |
| 🟢 **ACTIVE** | `Prefix` | **E** | 🔄 Reload config files (`/etc/`, `~/`) | <pre><code>bind-key E run-shell "tmux source-file /etc/tmux.conf; tmux source-file ~/.tmux.conf"</code></pre> |
| 📦🟢 **PLUGIN** | `Prefix` | **T** | 🧙 Run `tmux-session-wizard` | <pre><code>bind T run-shell 'tmux-session-wizard'</code></pre> |
| 📦🟢 **PLUGIN** | `Prefix` | **B** | 📂 Run `tmux-sidebar` | <pre><code>bind-key B run-shell 'tmux-sidebar'</code></pre> |
| 📦🟢 **PLUGIN** | `Prefix` | **u** | 🌐 Run `tmux-urlview` | <pre><code>bind-key u run-shell 'tmux-urlview'</code></pre> |
| 📦🟢 **PLUGIN** | `Prefix` | **M** | 🗂️ Run `tmux-menus` | <pre><code>bind-key M run-shell 'tmux-menus'</code></pre> |

---

### 📜 Logging (Commented)

| Status | Context | Shortcut | Description | Command |
| :----: | :------ | :------- | :---------- | :------ |
| 🔴 **DISABLED** | `Prefix` | **H** | 📝 Start/Stop pane logging to file | <pre><code># Requires tmux-logging plugin or custom command</code></pre> |
| 🔴 **DISABLED** | `Prefix` | **h** | ⛔ Stop pane logging | <pre><code># Requires tmux-logging plugin or custom command</code></pre> |
| 🔴 **DISABLED** | `Prefix` | **H** | 💾 Save entire pane history | <pre><code># bind-key H command-prompt -p "Save history to:" "capture-pane -S -; save-buffer %1"</code></pre> |

---

### ⌨️ Custom Key Tables (Commented Examples)

| Status | Context | Shortcut | Description | Command |
| :----: | :------ | :------- | :---------- | :------ |
| 🔴 **DISABLED** | *Root* | **Ctrl+t** | 🔄 Switch to a custom key table | <pre><code># bind-key -T root C-t switch-client -T custom</code></pre> |
| 🔴 **DISABLED** | *Custom* | **t** | ↩️ Switch back to default key table | <pre><code># bind-key -T custom t switch-client -T root</code></pre> |
| 🔴 **DISABLED** | *Custom* | **c** | 🆕 Create a new window | <pre><code># bind-key -T custom c new-window -c "#{pane_current_path}"</code></pre> |

---

## 📜 **Complete Tmux Configuration File**

> **Copy and paste the following content into your `~/.config/tmux/tmux.conf` file.**

```tmux
# ~/.config/tmux/tmux.conf
# ==============================================================================
#                            TMUX CONFIGURATION FILE
# ==============================================================================
# Author: [Your Name]
# Date:   August 13, 2025
# Description: Configuration for Tmux, a terminal multiplexer, tailored for
#              a Zsh-based development environment with Nord theme, efficient
#              Neovim integration, system monitoring, and session persistence.
# ==============================================================================

# === SHELL ===
# ------------------------------------------------------------------------------
set -g default-shell /bin/zsh

# === TERMINAL COMPATIBILITY ===
# ------------------------------------------------------------------------------
set -g default-terminal "screen-256color"
set -ga terminal-overrides ",*256col*:Tc"

# === GENERAL BEHAVIOR ===
# ------------------------------------------------------------------------------
set -g set-clipboard on
set -g detach-on-destroy off
set -g escape-time 0
set -g history-limit 1000000
set -g mouse on
set -g status-interval 3
set -g allow-passthrough on

# === KEY BINDINGS (PREFIX & CUSTOMIZATION) ===
# ------------------------------------------------------------------------------
unbind C-b
set -g prefix C-Space
unbind r
bind r source-file ~/.config/tmux/tmux.conf \; display-message "Tmux config reloaded!"

# === WINDOW & PANE CREATION ===
# ------------------------------------------------------------------------------
unbind %
bind \\ split-window -h -c "#{pane_current_path}"
unbind '"'
bind - split-window -v -c "#{pane_current_path}"
bind c new-window -c "#{pane_current_path}"

# === PANE RESIZING ===
# ------------------------------------------------------------------------------
bind -r j resize-pane -D 5
bind -r k resize-pane -U 5
bind -r l resize-pane -R 5
bind -r h resize-pane -L 5

# === PANE MANAGEMENT ===
# ------------------------------------------------------------------------------
bind -r m resize-pane -Z

# --- Vi-style Pane Switching (WITHOUT PREFIX) ---
# Requires terminal support for Alt+key combinations.
bind -n M-h select-pane -L # Alt+h
bind -n M-j select-pane -D # Alt+j
bind -n M-k select-pane -U # Alt+k
bind -n M-l select-pane -R # Alt+l

# === COPY MODE & KEY BINDINGS ===
# ------------------------------------------------------------------------------
set-window-option -g mode-keys vi
bind-key -T copy-mode-vi 'v' send -X begin-selection
bind -T copy-mode-vi 'y' send-keys -X copy-pipe-and-cancel "xclip -selection clipboard"
bind P paste-buffer
unbind -T copy-mode-vi MouseDragEnd1Pane

# --- Vi-style Copy Mode Enhancements ---
bind-key -T copy-mode-vi 'Y' send-keys -X copy-end-of-line # Capital Y to copy EOL
bind-key -T copy-mode-vi 'C-v' send-keys -X rectangle-toggle # Ctrl+v for block selection

# === INDEXING ===
# ------------------------------------------------------------------------------
set -g base-index 1
set -g pane-base-index 1
set -g renumber-windows on

# === PLUGIN MANAGEMENT (TPM) ===
# ------------------------------------------------------------------------------
set -g @plugin 'tmux-plugins/tpm'
set -g @plugin 'christoomey/vim-tmux-navigator'
set -g @plugin 'tmux-plugins/tmux-resurrect'
set -g @plugin 'tmux-plugins/tmux-continuum'
set -g @plugin 'hendrikmi/tmux-cpu-mem-monitor'
# Add tmux-battery for better integration
set -g @plugin 'tmux-plugins/tmux-battery'

# === RESURRECT PLUGIN SETTINGS ===
# ------------------------------------------------------------------------------
set -g @resurrect-capture-pane-contents 'on'
# Uncomment the line below to automatically restore the last saved environment
# set -g @continuum-restore 'on'

# === BATTERY PLUGIN SETTINGS ===
# ------------------------------------------------------------------------------
# Customize battery icons (example using Nerd Font icons)
set -g @batt_icon_charge_tier8 '󰁹' # 100%
set -g @batt_icon_charge_tier7 '󰂁'
set -g @batt_icon_charge_tier6 '󰁿'
set -g @batt_icon_charge_tier5 '󰁾'
set -g @batt_icon_charge_tier4 '󰁽'
set -g @batt_icon_charge_tier3 '󰁼'
set -g @batt_icon_charge_tier2 '󰁻'
set -g @batt_icon_charge_tier1 '󰁺' # 0-10%
set -g @batt_icon_status_charging '󰂄'
set -g @batt_icon_status_discharging '󰂃'
set -g @batt_icon_status_unknown '󰂑'
set -g @batt_icon_status_full '󰁹'

# === THEME & STATUS BAR ===
# ------------------------------------------------------------------------------
# --- Nord Simple Theme with Enhanced Features and System Info ---
bg="#3B4252"
default_fg="#D8DEE9"
session_fg="#A3BE8C"
session_selection_fg="#3B4252"
session_selection_bg="#81A1C1"
active_window_fg="#88C0D0"
active_pane_border="#abb2bf"

# --- Status Bar Appearance ---
set -g status-left-length 250
set -g status-right-length 350
set -g status-justify centre
set -g status-style "bg=${bg}"

# --- Status Bar Content ---
# Enhanced Left Status with Git Branch
set -g status-left "#[fg=${session_fg},bold,bg=${bg}] #S \
#[fg=${bg},bg=${session_selection_bg}]#[fg=${session_selection_fg},bg=${session_selection_bg}] #(whoami)@#h \
#[fg=${session_selection_bg},bg=${bg}]#[fg=${session_fg},bg=${bg}] #( \
  dir=\$(basename \"\#{pane_current_path}\"); \
  branch=\$(git -C \"\#{pane_current_path}\" rev-parse --abbrev-ref HEAD 2>/dev/null || echo ''); \
  if [ -n \"\$branch\" ]; then \
    echo \" \$dir  \$branch\"; \
  else \
    echo \" \$dir\"; \
  fi \
)"

# Enhanced Right Status with CPU, Mem, Battery, Date/Time
set -g status-right "#[fg=${session_selection_fg},bg=${session_selection_bg}] |  #{cpu_percentage} |  #{ram_percentage} | #{battery_color_fg}#{battery_icon} #{battery_percentage}#[default] #[fg=${session_fg},bg=${session_selection_bg}]#[fg=${session_selection_fg},bg=${session_fg}] %d %b %I:%M %p "

# --- Window Status Formatting ---
set -g window-status-format "#[fg=${default_fg},bg=default] #I:#W "
set -g window-status-current-format "#[fg=${active_window_fg},bg=default]  #I:#W "
set -g window-status-last-style "fg=${default_fg},bg=default"

# --- Message and Mode Styling ---
set -g message-command-style "bg=default,fg=${default_fg}"
set -g message-style "bg=default,fg=${default_fg}"
set -g mode-style "bg=${session_selection_bg},fg=${session_selection_fg}"

# --- Pane Border Styling ---
set -g pane-active-border-style "fg=${active_pane_border},bg=default"
set -g pane-border-style "fg=brightblack,bg=default"

# === PLUGIN INITIALIZATION ===
# ------------------------------------------------------------------------------
# This line MUST be at the very end of the file.
run '~/.tmux/plugins/tpm/tpm'

# === ADDITIONAL TMUX FEATURES (Commented Out Examples) ===
# ------------------------------------------------------------------------------
# --- Pane Synchronization ---
# Send keystrokes to all panes in the current window simultaneously.
# bind y setw synchronize-panes on \; display-message 'Sync panes ON'  # Prefix + y to enable
# bind u setw synchronize-panes off \; display-message 'Sync panes OFF' # Prefix + u to disable

# --- Session Management Shortcuts ---
# bind C command-prompt -p"New session name:" "new-session -s '%%'" # Prefix + Shift+C
# bind S choose-session # Prefix + S

# --- Custom Window/Pane Renaming ---
# bind , command-prompt -I "#W" "rename-window '%%'" # Prefix + ,
# bind R command-prompt -I "#{pane_index}" "select-pane -t :.%%" # Prefix + R

# --- Buffer Management ---
# bind b choose-buffer \; display-message "Choose buffer to paste" # Prefix + b

# --- Notes ---
# - Install new plugins with `Prefix + I` (Shift + I).
# - Update plugins with `Prefix + U` (Shift + U).
# - Remove plugins with `Prefix + Alt + U` after removing from @plugin list.
# - Ensure Nerd Fonts are installed for icons (e.g., 󰁹, 󰂄, , , , ).
# - On macOS, disable Ctrl+Space input source switching.
# - Reload config with `Prefix + r`.
# - If battery status doesn't appear, check `upower` installation and battery device name (`upower -e`).
```

---