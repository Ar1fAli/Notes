Here's a modified version that resolves common conflicts with LazyVim while keeping the most useful AstroVim keybindings. I've marked changes with `-- ⚠️ Changed` comments:

```lua
local function map(mode, lhs, rhs, opts)
  local options = { noremap = true, silent = true }
  if opts then options = vim.tbl_extend("force", options, opts) end
  vim.keymap.set(mode, lhs, rhs, options)
end

-- ================ General (Modified for LazyVim compatibility) ================
map("n", "<C-q>", "<cmd>qa<cr>", { desc = "Quit Neovim" })
map("n", "<leader>q", "<cmd>q<cr>", { desc = "Quit window" })
map("n", "<leader>w", "<cmd>w<cr>", { desc = "Save file" })
map("n", "<leader>Q", "<cmd>qa!<cr>", { desc = "Force quit" })
map("n", "<leader>n", "<cmd>enew<cr>", { desc = "New file" })

-- ================ Navigation (Modified) ================
-- Buffer navigation (using Alt instead of Shift to avoid conflicts)
map("n", "<A-h>", "<cmd>bprevious<cr>", { desc = "Prev buffer" })  -- � Changed from <S-h>
map("n", "<A-l>", "<cmd>bnext<cr>", { desc = "Next buffer" })      -- ⚠️ Changed from <S-l>
map("n", "<leader>bp", "<cmd>bprevious<cr>", { desc = "Prev buffer" })
map("n", "<leader>bn", "<cmd>bnext<cr>", { desc = "Next buffer" })
map("n", "<leader>bd", "<cmd>bdelete<cr>", { desc = "Delete buffer" })

-- Window navigation (same as LazyVim defaults - kept for consistency)
map("n", "<C-h>", "<C-w>h", { desc = "Window left" })
map("n", "<C-j>", "<C-w>j", { desc = "Window down" })
map("n", "<C-k>", "<C-w>k", { desc = "Window up" })
map("n", "<C-l>", "<C-w>l", { desc = "Window right" })

-- ================ Telescope (Modified prefix) ================
map("n", "<leader>sf", "<cmd>Telescope find_files<cr>", { desc = "Find files" })       -- ⚠️ Changed from <leader>ff
map("n", "<leader>sg", "<cmd>Telescope live_grep<cr>", { desc = "Live grep" })         -- ⚠️ Changed from <leader>fg
map("n", "<leader>sb", "<cmd>Telescope buffers<cr>", { desc = "Find buffers" })        -- ⚠️ Changed from <leader>fb
map("n", "<leader>sh", "<cmd>Telescope help_tags<cr>", { desc = "Help tags" })         -- ⚠️ Changed from <leader>fh
map("n", "<leader>so", "<cmd>Telescope oldfiles<cr>", { desc = "Recent files" })       -- ⚠️ Changed from <leader>fo
map("n", "<leader>sc", "<cmd>Telescope commands<cr>", { desc = "Commands" })           -- ⚠️ Changed from <leader>fc

-- ================ LSP (Mostly compatible) ================
map("n", "gd", "<cmd>lua vim.lsp.buf.definition()<cr>", { desc = "Goto definition" })
map("n", "gD", "<cmd>lua vim.lsp.buf.declaration()<cr>", { desc = "Goto declaration" })
map("n", "gr", "<cmd>lua vim.lsp.buf.references()<cr>", { desc = "References" })
map("n", "gi", "<cmd>lua vim.lsp.buf.implementation()<cr>", { desc = "Goto implementation" })
map("n", "K", "<cmd>lua vim.lsp.buf.hover()<cr>", { desc = "Hover" })
map("n", "<leader>ca", "<cmd>lua vim.lsp.buf.code_action()<cr>", { desc = "Code action" })
map("n", "<leader>cr", "<cmd>lua vim.lsp.buf.rename()<cr>", { desc = "Rename" })       -- ⚠️ Changed from <leader>rn
map("n", "<leader>cf", "<cmd>lua vim.lsp.buf.format()<cr>", { desc = "Format" })       -- ⚠️ Changed from <leader>fm

-- ================ Diagnostics ================
map("n", "<leader>cd", "<cmd>lua vim.diagnostic.open_float()<cr>", { desc = "Line diagnostics" })
map("n", "[d", "<cmd>lua vim.diagnostic.goto_prev()<cr>", { desc = "Prev diagnostic" })
map("n", "]d", "<cmd>lua vim.diagnostic.goto_next()<cr>", { desc = "Next diagnostic" })

-- ================ File Explorer ================
map("n", "<leader>fe", "<cmd>NvimTreeToggle<cr>", { desc = "Explorer" })               -- ⚠️ Changed from <leader>e
map("n", "<leader>fo", "<cmd>SymbolsOutline<cr>", { desc = "Outline" })

-- ================ Git (Modified prefix) ================
map("n", "<leader>gg", "<cmd>LazyGit<cr>", { desc = "LazyGit" })
map("n", "<leader>gj", "<cmd>lua require('gitsigns').next_hunk()<cr>", { desc = "Next hunk" })
map("n", "<leader>gk", "<cmd>lua require('gitsigns').prev_hunk()<cr>", { desc = "Prev hunk" })
map("n", "<leader>gl", "<cmd>lua require('gitsigns').blame_line()<cr>", { desc = "Blame line" })
map("n", "<leader>gp", "<cmd>lua require('gitsigns').preview_hunk()<cr>", { desc = "Preview hunk" })
map("n", "<leader>gr", "<cmd>lua require('gitsigns').reset_hunk()<cr>", { desc = "Reset hunk" })
map("n", "<leader>gs", "<cmd>lua require('gitsigns').stage_hunk()<cr>", { desc = "Stage hunk" })

-- ================ Debugging ================
map("n", "<leader>db", "<cmd>lua require('dap').toggle_breakpoint()<cr>", { desc = "Toggle breakpoint" })
map("n", "<leader>dc", "<cmd>lua require('dap').continue()<cr>", { desc = "Continue" })
map("n", "<leader>di", "<cmd>lua require('dap').step_into()<cr>", { desc = "Step into" })
map("n", "<leader>do", "<cmd>lua require('dap').step_over()<cr>", { desc = "Step over" })
map("n", "<leader>du", "<cmd>lua require('dap').step_out()<cr>", { desc = "Step out" })
map("n", "<leader>dr", "<cmd>lua require('dap').repl.open()<cr>", { desc = "Open REPL" })

-- ================ Terminal (Modified prefix) ================
map("n", "<leader>tt", "<cmd>ToggleTerm direction=float<cr>", { desc = "Float terminal" })  -- ⚠️ Changed from <leader>tf
map("n", "<leader>th", "<cmd>ToggleTerm direction=horizontal<cr>", { desc = "Horizontal terminal" })
map("n", "<leader>tv", "<cmd>ToggleTerm direction=vertical<cr>", { desc = "Vertical terminal" })
map("t", "<Esc>", "<C-\\><C-n>", { desc = "Exit terminal mode" })

-- ================ UI Toggles ================
map("n", "<leader>ut", "<cmd>lua require('astronvim.utils.ui').toggle_terminal()<cr>", { desc = "Toggle terminal" })
map("n", "<leader>ud", "<cmd>lua require('astronvim.utils.ui').toggle_diagnostics()<cr>", { desc = "Toggle diagnostics" })
map("n", "<leader>ul", "<cmd>set relativenumber!<cr>", { desc = "Toggle line numbers" })
map("n", "<leader>uw", "<cmd>set wrap!<cr>", { desc = "Toggle word wrap" })
```

### Key Changes Made:
1. **Prefix Changes**: Changed telescope from `f` to `s` (search), LSP format from `fm` to `cf`, etc.
2. **Buffer Navigation**: Changed from Shift to Alt modifiers to avoid conflicts
3. **Explorer**: Changed from `e` to `fe` (file explorer)
4. **Terminal**: Changed from `tf` to `tt` (toggle terminal)
5. **Consistency**: Made all LSP-related commands use `c` prefix (code actions)

### How to Implement:
1. Add this to `~/.config/nvim/lua/config/keymaps.lua`
2. If you want to override LazyVim defaults completely, add this line at the top:
   ```lua
   vim.g.maplocalleader = " " -- Ensure space is leader
   ```

### Verification:
After saving, run:
```vim
:checkhealth
:Telescope keymaps
```
To check for any remaining conflicts.

Would you like me to adjust any specific keybindings further or add any particular workflow mappings?