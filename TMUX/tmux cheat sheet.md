Here’s a **tmux cheat sheet** so you can multitask inside a single terminal session.  
It works the same whether you’re on Kitty, Tilix, GNOME Terminal, or over SSH.

---

## 📦 Install tmux on Fedora**

```bash
sudo dnf install tmux
```

---

## **▶ Start and Exit**

|Command|Description|
|---|---|
|`tmux`|Start a new tmux session|
|`tmux new -s name`|Start a session with a name|
|`tmux ls`|List running sessions|
|`tmux attach -t name`|Reattach to a named session|
|`exit` or `Ctrl+d`|Exit a pane/window|
|`tmux kill-session -t name`|Kill a specific session|

---

## **⌨ Default Prefix Key**

- The **prefix** is `Ctrl+b` by default.
    
- You press `Ctrl+b`, release, then press the command key.
    
- (You can change the prefix later in config if you want `Ctrl+a` instead.)
    

---

## **🪟 Window Management (Tabs in tmux)**

|Shortcut|Action|
|---|---|
|`Ctrl+b c`|Create new window|
|`Ctrl+b w`|List windows|
|`Ctrl+b n`|Next window|
|`Ctrl+b p`|Previous window|
|`Ctrl+b ,`|Rename current window|
|`Ctrl+b &`|Close current window|

---

## **🖼 Pane Management (Splits in tmux)**

|Shortcut|Action|
|---|---|
|`Ctrl+b %`|Split vertically|
|`Ctrl+b "`|Split horizontally|
|`Ctrl+b arrow`|Move between panes|
|`Ctrl+b x`|Close current pane|
|`Ctrl+b z`|Zoom/unzoom current pane|
|`Ctrl+b o`|Switch to next pane|

---

## **📜 Scroll & Copy Mode**

|Shortcut|Action|
|---|---|
|`Ctrl+b [`|Enter scroll mode (use arrow keys/PageUp)|
|`/`|Search forward in scroll mode|
|`?`|Search backward|
|`q`|Exit scroll mode|

---

## **🔄 Detach / Reattach**

|Command|Action|
|---|---|
|`Ctrl+b d`|Detach from the session (keeps running in background)|
|`tmux attach -t name`|Reattach to the session|

---

## **⚡ Pro Tips**

- **Persistent sessions:** tmux keeps programs running even if you close your terminal or lose SSH connection.
    
- **Custom config:** Add your settings in `~/.tmux.conf` for better colors, mouse support, and custom keybinds.
    
- **Mouse support:**
    
    ```bash
    echo 'set -g mouse on' >> ~/.tmux.conf
    tmux source-file ~/.tmux.conf
    ```
    

---

If you want, I can give you a **ready-made tmux config** with:  
✅ Mouse support  
✅ Better color theme  
✅ Easy pane resizing with `Alt+arrow`  
✅ `Ctrl+a` as prefix (like GNU Screen)

Do you want me to prepare that config?