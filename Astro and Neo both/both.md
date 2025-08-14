Thanks for the clarification! You want to use **`nvim-java` plugin** with **AstroNvim** and **also separately with vanilla Neovim**, both on the **same Fedora system**.

✅ **Yes, this is possible**, and here’s exactly how to do it **without conflicts**.

---

## 💡 Summary of What You Need

|Tool|Config Location|Java Plugin Setup|
|---|---|---|
|AstroNvim|`~/.config/astronvim/`|Use `nvim-java` inside AstroNvim config|
|Vanilla Neovim|`~/.config/nvim/`|Use `nvim-java` inside basic config|

Each one keeps:

- Its own `init.lua` or `init.vim`
    
- Its own plugins
    
- Its own LSPs
    

---

## 🛠 Setup Step-by-Step

---

### 🔹 1. Clone AstroNvim to a custom config folder

```bash
git clone https://github.com/AstroNvim/AstroNvim ~/.config/astronvim
```

Create a _user config_ inside AstroNvim:

```bash
mkdir -p ~/.config/astronvim/lua/user
```

---

### 🔹 2. Create custom launcher for AstroNvim

```bash
mkdir -p ~/.local/bin

cat << 'EOF' > ~/.local/bin/astronvim
#!/bin/bash
XDG_CONFIG_HOME="$HOME/.config/astronvim" \
XDG_DATA_HOME="$HOME/.local/share/astronvim" \
XDG_CACHE_HOME="$HOME/.cache/astronvim" \
XDG_STATE_HOME="$HOME/.local/state/astronvim" \
nvim "$@"
EOF

chmod +x ~/.local/bin/astronvim
```

Now run:

```bash
astronvim
```

---

### 🔹 3. Install `nvim-java` in AstroNvim

Create the AstroNvim plugin config:

**File**: `~/.config/astronvim/lua/user/plugins/java.lua`

```lua
return {
  {
    "nvim-java/nvim-java",
    dependencies = {
      "nvim-java/lua-async-await",
      "nvim-java/nvim-java-core",
      "nvim-java/nvim-java-test",
      "nvim-java/nvim-java-dap",
      "mfussenegger/nvim-dap",
      "neovim/nvim-lspconfig",
    },
    config = function()
      require("java").setup()
    end,
  },
}
```

Then open AstroNvim and run:

```bash
:Lazy sync
```

---

### 🔹 4. Install `nvim-java` in Vanilla Neovim

Use your `~/.config/nvim/init.lua` like this:

```lua
require("lazy").setup({
  {
    "nvim-java/nvim-java",
    dependencies = {
      "nvim-java/lua-async-await",
      "nvim-java/nvim-java-core",
      "nvim-java/nvim-java-test",
      "nvim-java/nvim-java-dap",
      "mfussenegger/nvim-dap",
      "neovim/nvim-lspconfig",
    },
    config = function()
      require("java").setup()
    end,
  },
})
```

If you haven’t set up Lazy.nvim yet:

```bash
git clone https://github.com/folke/lazy.nvim ~/.local/share/nvim/site/pack/lazy/start/lazy.nvim
```

Then open Neovim:

```bash
nvim
```

And run:

```vim
:Lazy sync
```

---

## ✅ Usage Summary

|Editor|Java Plugin|Launch Command|
|---|---|---|
|AstroNvim|Yes (`astronvim`)|`astronvim`|
|Vanilla Neovim|Yes (`init.lua`)|`nvim`|

---

## 📦 Optional: Install JDTLS (Java LSP)

You may need [jdtls](https://github.com/eclipse/eclipse.jdt.ls) installed:

```bash
sudo dnf install java-lsp
```

Or manual setup using:

```bash
mkdir -p ~/.local/share/java-lsp
cd ~/.local/share/java-lsp
curl -LO https://www.eclipse.org/downloads/download.php?file=/jdtls/snapshots/jdt-language-server-latest.tar.gz
tar -xvf jdt-language-server-latest.tar.gz
```

---

## Need Help With:

- Setting up DAP for Java debugging?
    
- Adding custom keybinds for `nvim-java`?
    
- Java test runner integration?
    

Just let me know.