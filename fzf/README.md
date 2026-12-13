# fzf

[fzf](https://github.com/junegunn/fzf) options shared by both shells.

`fzfrc` holds only platform-neutral options (layout, height, border). Both
[../zsh/.zshrc](../zsh/.zshrc) and
[../powershell/Microsoft.PowerShell_profile.ps1](../powershell/Microsoft.PowerShell_profile.ps1)
point `FZF_DEFAULT_OPTS_FILE` at it, so nothing needs to be linked.

| | macOS (zsh) | Windows (PowerShell) |
| --- | --- | --- |
| Key bindings from | `source <(fzf --zsh)` | [PSFzf](https://github.com/kelleyma49/PSFzf) (`Ctrl+R`, `Ctrl+T`) and a PSReadLine handler (`Alt+C`) |
| File / dir listing | `fd`, falls back to `find` | `fd`, falls back to fzf's / `Get-ChildItem` |
| `Ctrl-Y` copies in history | Yes (`pbcopy`) | No |

The path assumes the repository is cloned at `~/repos/dotfiles`.
