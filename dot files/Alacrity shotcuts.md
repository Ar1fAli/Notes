Of course. Here are the keyboard shortcuts from your `alacritty.toml` configuration, separated into active and commented-out sections for easy identification.

---

## Active Shortcuts

This is the list of shortcuts that are currently enabled in your configuration.

- **Alt + Enter**: Toggles the terminal window between fullscreen and windowed mode.
    

---

## Available Shortcuts (Commented Out)

This is a library of useful shortcuts present in your configuration file that are currently disabled. To use any of them, you must uncomment the corresponding `[[keyboard.bindings]]` block in your `alacritty.toml` file.

### General Actions

- **Ctrl + `+`**: Increases the font size.
    
- **Ctrl + `-`**: Decreases the font size.
    
- **Ctrl + `0`**: Resets the font size to its default value.
    
- **Ctrl + Shift + C**: Copies the selected text to the clipboard.
    
- **Ctrl + Shift + V**: Pastes text from the clipboard.
    
- **Ctrl + Shift + N**: Opens a new Alacritty window.
    

### Search & Navigation

- **Ctrl + Shift + F**: Enters search mode to find text forward in the scrollback buffer.
    
- **Ctrl + Shift + B**: Enters search mode to find text backward in the scrollback buffer.
    
- **Ctrl + V**: Toggles Vi mode, allowing you to navigate the scrollback buffer with Vim keys.
    

### Tmux Integration Shortcuts

These shortcuts send commands directly to your Tmux session. They work by sending the Tmux prefix (`\x00`, which represents `Ctrl+Space` in your setup) followed by a command key.

**Note:** Some of these shortcuts are mapped to _default_ Tmux keybindings (like `"` for a vertical split). You may need to adjust the `chars` value to match your custom Tmux keybindings (e.g., `chars = "\x00-"` for your custom vertical split).

- **Ctrl + Alt + N**: Creates a new Tmux window (`Prefix + c`).
    
- **Ctrl + Alt + X**: Prompts to kill the current Tmux pane/window (`Prefix + x`).
    
- **Ctrl + Alt + W**: Prompts to kill the current Tmux window (`Prefix + &`).
    
- **Ctrl + Alt + V**: Splits the Tmux window vertically (sends `Prefix + "`).
    
- **Ctrl + Alt + H**: Splits the Tmux window horizontally (sends `Prefix + %`).
    
- **Ctrl + Alt + O**: Selects the next Tmux pane (`Prefix + o`).
    
- **Ctrl + Alt + L**: Selects the last active Tmux pane (`Prefix + ;`).
    
- **Ctrl + Alt + S**: Opens the Tmux session chooser (`Prefix + s`).
    
- **Ctrl + Alt + T**: Toggles the clock overlay in the current Tmux pane (`Prefix + t`).
    
- **Ctrl + Alt + R**: Reloads your Tmux configuration file (`Prefix + r`).
- 