# Here are fix of some common issues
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