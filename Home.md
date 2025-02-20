## Here are some bindings which I use on daily basis

*`<leader>` refers to space bar*
- `<leader>`e to open file tree and `<leader>`o to open the file under cursor and close file tree.
- `Alt-i` and `Alt-v` to toggle full screen and horizontal terminal respectively.
- Use leap plugin to navigate around everything, even file tree
    - to go to something below the cursor, hit f then \<first character of target word\> \<second character of target word\> \<label being shown at 3rd character\>
    - to go to something above the cursor, hit s then \<first character of target word\> \<second character of target word\> \<label being shown at 3rd character\>
- Refer to [nvim-surround](https://github.com/kylechui/nvim-surround?tab=readme-ov-file#rocket-usage) to surround with brackets in a blink! *Note the remaps mentioned in readme*
- Use `nvim` command to open a neovim in a directory. Instead of `nvim <file name>`. Since this way your session gets saved so when you reopen it on same from same directory, even cursor position stays as it is!!
- Use `<leader>`\<tab number\> to jump to that tab. `<leader><leader>` to jump back to previously focused tab. Harpoon who?
- Hit `<leader>`ch to know basic NvChad key bindings.

# Troubleshooting
### Markdown-preview clone fail
<details>
<summary>Linux</summary>

```bash
rm ~/.local/share/nvim/lazy/markdown-preview.nvim -rf && nvim
```
</details>
<details>
<summary>Windows</summary>
In powershell

```powershell
rm $HOME/AppData/Local/nvim-data/lazy/markdown-preview.nvim -Force
nvim
```
</details>