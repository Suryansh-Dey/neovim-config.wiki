# Neovim Daily Keymaps Reference

> **Leader Key**: `<Space>`  
> All shortcuts are organized by category and daily workflow.

---

## Table of Contents
1. [Core Ergonomic Remaps ("Removing Control")](#1-core-ergonomic-remaps-removing-control)
2. [Window & Buffer Management](#2-window--buffer-management)
3. [Editing & Clipboard](#3-editing--clipboard)
4. [LSP & Code Intelligence](#4-lsp--code-intelligence)
5. [Fuzzy Finding (Telescope & Clipboard History)](#5-fuzzy-finding-telescope--clipboard-history)
6. [File Explorer (Neo-tree)](#6-file-explorer-neo-tree)
7. [Fast Motion (Flash & To-Future)](#7-fast-motion-flash--to-future)
8. [Git Integration (Gitsigns & Gitlinker)](#8-git-integration-gitsigns--gitlinker)
9. [Surround (nvim-surround)](#9-surround-nvim-surround)
10. [Multi-Cursor (multicursor.nvim)](#10-multi-cursor-multicursornvim)
11. [Treesitter Textobjects & Context](#11-treesitter-textobjects--context)
12. [Code Execution & Testing](#12-code-execution--testing)
13. [Terminal Management (Nvterm)](#13-terminal-management-nvterm)
14. [Comments (Comment.nvim)](#14-comments-commentnvim)
15. [Completion & Snippets (Blink.cmp)](#15-completion--snippets-blinkcmp)
16. [Quickfix, Location List & Utilities](#16-quickfix-location-list--utilities)

---

## 1. Core Ergonomic Remaps ("Removing Control")

Custom single-key remaps designed to eliminate awkward `Ctrl` combinations and make navigation effortless:

| Key | Mode | Action | Original Vim Equivalent |
| :--- | :---: | :--- | :--- |
| `J` | `n`, `x` | Scroll viewport down | `<C-e>` |
| `K` | `n`, `x` | Scroll viewport up | `<C-y>` |
| `U` | `n` | Redo | `<C-r>` |
| `M` | `n` | Jump to previous position in jump list | `<C-o>` |
| `L` | `n`, `x` | Concatenate / join lines | `J` |
| `H` | `n` | Show LSP hover documentation | `K` |
| `x` | `n`, `v` | Delete character (black hole register, won't clobber clipboard) | `"_x` |
| `X` | `n`, `v` | Delete character backwards (black hole register) | `"_X` |
| `S` | `n`, `x`, `o` | Substitute line (black hole register) | `"_S` |
| `_` | `n`, `x`, `o` | Move to first non-blank character of line | `^` |
| `;` | `n`, `x` | Repeat last `f`/`t`/`F`/`T` or search jump forward (always right/down) | `;` |
| `,` | `n`, `x` | Repeat last `f`/`t`/`F`/`T` or search jump backward (always left/up) | `,` |
| `n` | `n`, `x`, `o` | Next search match (always forward) | `n` |
| `N` | `n`, `x`, `o` | Previous search match (always backward) | `N` |
| `j` / `k` | `n` | Move down / up visually on wrapped lines (respects count) | `gj` / `gk` |
| `g;` | `n` | Jump to previous change location (skips current position) | `g;` |
| `<leader>;` | `n`, `x` | Execute 1-character Vim Ex command | `:char<CR>` |

---

## 2. Window & Buffer Management

### Window Navigation & Controls
| Key | Mode | Description |
| :--- | :---: | :--- |
| `<C-h>` | `n` | Focus window to the left (`<C-w>h`) |
| `<C-l>` | `n` | Focus window to the right (`<C-w>l`) |
| `<C-j>` | `n` | Focus window below (`<C-w>j`) |
| `<C-k>` | `n` | Focus window above (`<C-w>k`) |
| `<leader>q` | `n` | Close the previously focused window |

### Buffer Management (Lualine Tabline)
| Key | Mode | Description |
| :--- | :---: | :--- |
| `<Tab>` | `n` | Go to next buffer (`:bnext`) |
| `<S-Tab>` | `n` | Go to previous buffer (`:bprevious`) |
| `<M-x>` | `n` | Delete current buffer and switch to adjacent (`:LualineBuffersDelete`) |
| `<leader>1` – `<9>` | `n` | Jump directly to buffer tab 1 through 9 |
| `<leader>a` | `n` | Switch to alternate / previously focused buffer (`<C-^>`) |
| `<leader>b` | `n` | Open a new empty text buffer (`:enew`) |

---

## 3. Editing & Clipboard

| Key | Mode | Description |
| :--- | :---: | :--- |
| `<C-s>` | `i`, `v`, `n` | Format file with LSP, save (`:w`), and return to normal mode |
| `<C-c>` | `v` | Copy selection to system clipboard (`"+y`) |
| `<C-c>` | `n` | Select whole file (`<Esc>ggVG`) |
| `<C-v>` | `i`, `c` | Paste from system clipboard |
| `p` | `x` | Paste without overwriting clipboard register (`P`) |
| `P` | `x` | Paste and replace clipboard register (`p`) |
| `<leader>p` | `n`, `v`, `x` | Paste last yanked text (`"0p`, ignores deleted text) |
| `<C-i>` | `i` | Jump to beginning of line (`<ESC>^i`) |
| `<C-e>` | `i` | Jump to end of line (`<End>`) |
| `>` | `i` | Auto-skip closing `>` if cursor is already right before it |
| `<Esc>` | `n` | Clear search highlights, clear LSP references, stop active snippet |
| `<leader>n` | `n` | Toggle relative line numbering for current buffer |

---

## 4. LSP & Code Intelligence

Full Language Server Protocol integration via `nvim-lspconfig` and Mason:

| Key | Mode | Description |
| :--- | :---: | :--- |
| `gd` | `n` | Go to definition |
| `gs` | `n` | Document symbols in current file (via Telescope) |
| `H` | `n` | LSP hover documentation (rounded popup) |
| `<leader>fs` | `n` | Search workspace symbols (via Telescope) |
| `<leader>fd` | `n` | Workspace diagnostics picker (via Telescope) |
| `<leader>ld` | `n` | Show floating line diagnostic |
| `<leader>ls` | `n` | Show signature help |
| `[d` | `n` | Jump to previous diagnostic |
| `]d` | `n` | Jump to next diagnostic |
| `<leader>s` | `n` | Toggle inline inlay hints (types & parameter names) |
| `<leader>lf` | `n` | Format document asynchronously |
| `<leader>ct` | `n` | Set buffer filetype for LSP (`:set filetype=`) |
| `<leader>wa` | `n` | Add workspace folder |
| `<leader>wr` | `n` | Remove workspace folder |
| `<leader>wl` | `n` | List all workspace folders |

---

## 5. Fuzzy Finding (Telescope & Clipboard History)

Powered by `telescope.nvim` and `nvim-neoclip.lua`:

| Key | Mode | Description |
| :--- | :---: | :--- |
| `<leader>ff` | `n` | Find files in project |
| `<leader>fa` | `n` | Find all files (including hidden and `.gitignore` files) |
| `<leader>fw` | `n` | Live grep (search text across all project files) |
| `<leader>fb` | `n` | List and switch open buffers |
| `<leader>fo` | `n` | Find recently opened files (oldfiles) |
| `<leader>fz` | `n` | Fuzzy find within current buffer |
| `<leader>y` | `n` | Clipboard history (Neoclip register history) |
| `<leader>Y` | `n` | Clipboard history directly to system clipboard |
| `<leader>fm` | `n` | List Telescope bookmarks / marks |
| `<leader>ft` | `n` | Pick and focus a hidden terminal |
| `<leader>fh` | `n` | Search help tags |

---

## 6. File Explorer (Neo-tree)

Toggle or focus the file explorer:
* `<A-f>` (`n`): Toggle Neo-tree sidebar
* `<leader>e` (`n`): Focus Neo-tree and reveal current file

### Inside the Neo-tree Window:
| Key | Action |
| :--- | :--- |
| `l` | Open file and automatically close Neo-tree (or expand directory) |
| `h` | Close / collapse directory node |
| `s` | Trigger Flash jump within the file tree |
| `S` | Open file in a vertical split |
| `<leader>s` | Open file with system default application (`xdg-open`) |
| `d` | Move file/folder to system trash |
| `<C-c>` | Copy absolute file path to clipboard |
| `a` | Add new file or folder (append `/` for directory) |
| `r` | Rename file or folder |
| `y` | Copy file name to clipboard |
| `c` | Copy file / directory |
| `x` | Cut file / directory |
| `p` | Paste file / directory |
| `R` | Refresh file tree |
| `?` | Toggle Neo-tree built-in help |

---

## 7. Fast Motion (Flash & To-Future)

### Flash.nvim
Smart cursor jumping across the visible screen:
* `s` (`n`, `x`, `o`): Flash jump (type 2 characters and select label to instantly jump anywhere)
* `m` (`o`): Remote Flash (operate on remote text without moving your cursor)

### To-Future.nvim
Enhances native `f` and `t` motions:
* Pressing `f{char}` or `t{char}` highlights every matching character on the line with color-coded numbers showing how many `;` strokes are needed to reach it.
* `;` repeats forward (always right/down).
* `,` repeats backward (always left/up).

---

## 8. Git Integration (Gitsigns & Gitlinker)

### Gitsigns (Hunks & Diffs)
| Key | Mode | Description |
| :--- | :---: | :--- |
| `]g` | `n`, `x` | Jump to next git hunk |
| `[g` | `n`, `x` | Jump to previous git hunk |
| `<leader>gs` | `n` | Stage current hunk |
| `<leader>gr` | `n` | Reset current hunk |
| `<leader>gd` | `n` | Preview hunk inline diff |
| `<leader>gb` | `n` | Show git blame for current line |
| `<leader>ga` | `n` | Toggle showing deleted lines inline |
| `<leader>gc` | `n` | Browse git commits in Telescope |
| `<leader>gt` | `n` | Browse git status in Telescope |

### Gitlinker (GitHub Permalinks)
| Key | Mode | Description |
| :--- | :---: | :--- |
| `<leader>gl` | `n`, `v` | Copy permanent GitHub URL for current line/selection |
| `<leader>go` | `n`, `v` | Open permanent GitHub URL in browser |

---

## 9. Surround (nvim-surround)

*Note: Remapped to use `m` since `s` is used for Flash jump.*

| Key | Mode | Description | Example |
| :--- | :---: | :--- | :--- |
| `m{motion}{char}` | `n` | Add surround around motion | `miw"` wraps word in `"` |
| `mm{char}` | `n` | Add surround around current line | `mm(` wraps line in `()` |
| `m{char}` | `x` | Add surround around visual selection | Select text, `m[` wraps in `[]` |
| `mm{char}` | `x` | Add surround around visual lines | Select lines, `mm{` wraps in `{}` |
| `md{char}` | `n` | Delete surrounding pair | `md"` turns `"text"` into `text` |
| `mc{old}{new}` | `n` | Change surrounding pair | `mc"'` turns `"text"` into `'text'` |
| `<leader>m` | `n` | Set standard Vim mark (since `m` is surround) | `<leader>ma` sets mark `a` |

---

## 10. Multi-Cursor (multicursor.nvim)

Add and manipulate multiple cursors simultaneously:

| Key | Mode | Description |
| :--- | :---: | :--- |
| `<M-j>` | `n`, `x` | Add cursor on the line below |
| `<M-k>` | `n`, `x` | Add cursor on the line above |
| `<M-J>` | `n`, `x` | Skip adding cursor below |
| `<M-K>` | `n`, `x` | Skip adding cursor above |
| `<M-n>` | `n`, `x` | Add cursor matching word/selection |
| `<M-N>` | `n`, `x` | Skip cursor matching word/selection |
| `<M-p>` | `n`, `x` | Add cursor matching previous occurrence |
| `<M-P>` | `n`, `x` | Skip cursor matching previous occurrence |
| `<M-LeftMouse>` | `n` | Add / remove cursor by clicking |
| `<M-LeftDrag>` | `n` | Drag multiple cursors |

### When Multi-Cursors are Active:
| Key | Mode | Description |
| :--- | :---: | :--- |
| `<Up>` / `<Down>` | `n`, `x` | Select next / previous cursor as primary |
| `<M-x>` | `n`, `x` | Delete current primary cursor |
| `<Esc>` | `n` | Clear all extra cursors (or re-enable if disabled) |

---

## 11. Treesitter Textobjects & Context

### Textobject Selections (Visual & Operator Mode)
Use with `v` (visual selection), `d` (delete), `c` (change), or `y` (yank):

| Key | Description |
| :--- | :--- |
| `af` / `if` | Around / Inside function |
| `ac` / `ic` | Around / Inside class / struct |
| `al` / `il` | Around / Inside code block |

### Structural Jumps (`n`, `x`, `o`)
| Next Start | Prev Start | Next End | Prev End | Target |
| :---: | :---: | :---: | :---: | :--- |
| `]F` | `[f` | `]f` | `[F` | Function |
| `]C` | `[c` | `]c` | `[C` | Class |
| `]L` | `[l` | `]l` | `[L` | Loop |
| `]Z` | `[z` | `]z` | `[Z` | Fold |

### Treesitter Context
* `<leader>cc` (`n`): Jump directly to the top sticky parent context line.

---

## 12. Code Execution & Testing

Execute scripts or run tests directly in dedicated terminal buffers:

| Key | Mode | Description |
| :--- | :---: | :--- |
| `<leader>Xi` | `n` | Run current file in a full-screen floating terminal |
| `<leader>Xv` | `n` | Run current file in a vertical split terminal |
| `<leader>Xh` | `n` | Run current file in a horizontal split terminal |
| `<leader>xi` | `n` | Run tests in a full-screen floating terminal (C++, Rust) |
| `<leader>xv` | `n` | Run tests in a vertical split terminal |
| `<leader>xh` | `n` | Run tests in a horizontal split terminal |

Supported languages: Python, JavaScript/TypeScript, C++, C, Rust, Java, HTML (`live-server`).

---

## 13. Terminal Management (Nvterm)

Fast toggles for embedded terminals:

| Key | Mode | Description |
| :--- | :---: | :--- |
| `<A-v>` | `n`, `t` | Toggle persistent vertical terminal |
| `<A-s>` | `n`, `t` | Toggle persistent horizontal terminal |
| `<A-i>` | `n`, `t` | Toggle persistent floating terminal |
| `<leader>v` | `n` | Spawn a new vertical terminal |
| `<leader>h` | `n` | Spawn a new horizontal terminal |
| `<C-x>` | `t` | Exit terminal insert mode back to terminal normal mode (`<C-\><C-N>`) |

---

## 14. Comments (Comment.nvim)

Context-aware commenting with `nvim-ts-context-commentstring`:

| Key | Mode | Description |
| :--- | :---: | :--- |
| `gcc` | `n` | Toggle line comment on current line |
| `gbc` | `n` | Toggle block comment on current line |
| `gc{motion}` | `n`, `o` | Toggle line comment over motion (e.g. `gcap`) |
| `gb{motion}` | `n`, `o` | Toggle block comment over motion |
| `gc` | `x` | Toggle line comment on visual selection |
| `gb` | `x` | Toggle block comment on visual selection |
| `<leader>/` | `n`, `v` | Quick toggle comment (linewise) |

---

## 15. Completion & Snippets (Blink.cmp)

Intelligent autocompletion with Rust fuzzy engine:

| Key | Mode | Description |
| :--- | :---: | :--- |
| `<Tab>` | `i` | Expand snippet / jump to next placeholder, or show & select next completion item |
| `<S-Tab>` | `i` | Jump to previous snippet placeholder, or select previous item |
| `<CR>` | `i` | Accept completion item (smart handling for ambiguous completions) |
| `<C-space>` | `i` | Manually invoke completion menu |
| `<C-e>` | `i` | Hide completion menu |
| `<C-y>` | `i` | Accept current item |
| `<C-p>` / `<Up>` | `i` | Select previous item in completion list |
| `<C-n>` / `<Down>` | `i` | Select next item in completion list |
| `<C-b>` / `<C-f>` | `i` | Scroll documentation popup up / down |

---

## 16. Quickfix, Location List & Utilities

### Quickfix & Location List Navigation
| Key | Mode | Description |
| :--- | :---: | :--- |
| `<leader>j` | `n` | Jump to next quickfix list item (`:cnext`) |
| `<leader>k` | `n` | Jump to previous quickfix list item (`:cprev`) |
| `<leader>J` | `n` | Jump to next location list item (`:lnext`) |
| `<leader>K` | `n` | Jump to previous location list item (`:lprev`) |

### Keymap Discovery (Which-Key)
| Key | Mode | Description |
| :--- | :---: | :--- |
| `<leader>wK` | `n` | Open WhichKey explorer showing all registered keymaps |
| `<leader>wk` | `n` | Look up keymaps by prefix prompt |

### Firenvim (Browser Neovim)
| Key | Mode | Description |
| :--- | :---: | :--- |
| `<C-CR>` | `i`, `x`, `n` | Save text area and exit Firenvim |

### Special Plugin Commands
* **Markdown Preview**: `:MarkdownPreview` / `:MarkdownPreviewStop` / `:MarkdownPreviewToggle`
* **Rust Crates**: `:Crates update`, `:Crates show_versions_popup`, etc. (inside `Cargo.toml`)
* **Mason**: `:Mason` (package manager UI), `:MasonToolsInstall`
