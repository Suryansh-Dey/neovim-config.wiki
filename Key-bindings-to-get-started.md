## Navigation
*`<leader>` refers to space bar*

- **Hit `<leader>ch` to know basic NvChad key bindings.**
- `<leader>e` to open file tree and `<leader>q` to close previous window, in this case, to close file tree. *(`Alt-f` also toggles file tree)*
- `<leader>ff` to fuzzy find through files.
- `Alt-i` and `Alt-v` to toggle full screen and horizontal terminal respectively.
- Use `<TAB>` key to cycle through auto-completion menu.
- Use leap plugin to navigate around everything, even file tree
    - to go to something below the cursor, hit `f` then \<first character of target word\> \<second character of target word\> \<label being shown at 3rd character\>
    - to go to something above the cursor, hit `s` then \<first character of target word\> \<second character of target word\> \<label being shown at 3rd character\>
- Refer to [nvim-surround](https://github.com/kylechui/nvim-surround?tab=readme-ov-file#rocket-usage) to surround with brackets in a blink! *Note the remaps mentioned in readme*
- Use `nvim` command to open a neovim in a directory. Instead of `nvim <file name>`. Since this way your session gets saved so when you reopen it on same from same directory, even cursor position stays as it is!!
- Use `<leader>`\<tab number\> to jump to that tab. `<leader><leader>` to jump back to previously focused tab. Harpoon who?

## LSP helps
- `Shift-k` to know about the symbol or variable.
- `gd` to go to definition.
- `gs` to search through all symbols or variables.
- `<leader>ra` to rename a variable.
- `<leader>ca` for LSP fix.

## Git integration
- `]h` for next git change or `[h` for previous git change.
- `<leader>gh` to show git change on that area.
- `<leader>rh` to undo gi change in that area.
- `<leader>gt` to see all git changes across files.

## Multi-cursor
- `Ctrl-n` to do get cursor on next match of file under cursor too. Use `q` to skip a match.
- `Ctrl-arrow` to make multiple cursors in that direction.
- `<Tab>` to switch to normal mode from visual mode 

## Build and run
You can hit `<leader>xi` or `<leader>xh` or `<leader>xv` to execute file under cursor in full-screen or horizontal or vertical terminal respectively.  
Edit `~/.config/nvim/lua/executors.lua` for custom build or test script!

## Bonus
Let's say you are at position 2. `''` brings you back to where you came from (let say position 1) but, unlike `Ctr-o`, considers only current buffer. 
 Also after jumping back to position 1, again hitting `''` you will go again at position 2, unlike `Ctr-o` or `Ctr-i` which pollutes jump-list. So you can switch between two places in a buffer again and again!