# Powerlevel10k Configuration

A feature-rich [Powerlevel10k](https://github.com/romkatv/powerlevel10k) zsh theme configuration with the Rainbow style.

## Theme Details

- **Style**: Powerline with colorful background (Rainbow variant)
- **Icon Pack**: Nerd Font v3 (small icons)
- **Prompt Style**: Angled separators, round heads/tails
- **Layout**: 2-line prompt, disconnected
- **Time Format**: 12-hour (e.g., `02:30:45 PM`)
- **Prompt Mode**: Transient (clean prompt after each command)
- **Instant Prompt**: Enabled (verbose mode)

## Color Palette

The color scheme uses a soft, muted palette inspired by **Nord** and pastel themes:

| Element | Background | Foreground | Hex Approx. |
|--------|------------|------------|-------------|
| OS Icon | White (#ffffff) | Black (#111111) | Clean contrast |
| Directory | Blue (#5c6bc0) | Near-white (#eeeeee) | Calm, readable |
| Git Clean | Green (#4cd964) | Black | Fresh, positive |
| Git Modified | Yellow (#ffcc02) | Black | Warning without harsh |
| Git Conflicts | Yellow (#ffcc02) | Black | Attention-grabbing |
| Git Loading | Gray (#555555) | - | Neutral |
| Prompt (success) | Transparent | Green (#4cd964) | Clear success |
| Prompt (error) | Transparent | Red (#ff2d55) | Clear error |
| Command time | Yellow (#ffcc02) | Black | Duration indicator |
| Time | White (#ffffff) | Black (#111111) | Clock display |

**Color Philosophy**: The config favors muted, desaturated colors over harsh primaries. This makes the prompt visually comfortable for extended terminal sessions while maintaining clear semantic meaning. The palette pairs naturally with terminal themes like **Nord**, **Tokyo Night**, **Catppuccin**, and **Gruvbox**.

## Left Prompt Elements

| Segment | Description |
|---------|-------------|
| `os_icon` | OS identifier (black on white) |
| `dir` | Current directory (blue background, shortened intelligently) |
| `vcs` | Git status with custom formatter showing branch, commits ahead/behind, stashes, and file states |
| `prompt_char` | Vi-mode aware prompt symbol (`❯` insert, `❮` normal) |

## Right Prompt Elements

### Development Tools
| Segment | Description |
|---------|-------------|
| `status` | Exit code of last command |
| `command_execution_time` | Duration of commands taking 3+ seconds |
| `background_jobs` | Presence of background jobs |
| `direnv` | Direnv status |

### Language Version Managers
Supports multiple version managers for various languages via **asdf** and direct integrations:
- **Python**: `virtualenv`, `anaconda`, `pyenv`
- **Node.js**: `nodenv`, `nvm`, `nodeenv`
- **Go**: `goenv`
- **Ruby**: `rbenv`, `rvm`
- **Java**: `jenv`
- **Rust**: (asdf)
- **Lua**: `luaenv`
- **Flutter**: `fvm`
- **Perl/PHP/Scala/Haskell**: Various version managers

### Cloud & Infrastructure
| Segment | Trigger Command |
|---------|-----------------|
| `aws` | `aws`, `terraform`, `cdk` |
| `azure` | `az`, `terraform` |
| `gcloud` | `gcloud`, `gsutil` |
| `google_app_cred` | `terraform`, `pulumi` |
| `kubecontext` | `kubectl`, `helm`, `k9s` |
| `terraform` | Terraform workspace |
| `nordvpn` | NordVPN connection status (Linux) |

### Task Management
- `todo` - Todo.txt task count
- `timewarrior` - Time tracking status
- `taskwarrior` - Task count

### File Managers & Shells
- `ranger`, `nnn`, `lf`, `xplr` - File manager shells
- `vim_shell` - Vim `:sh` indicator
- `midnight_commander` - Midnight Commander
- `nix_shell` - Nix shell
- `chezmoi_shell` - Chezmoi

### Other
- `per_directory_history` - Local/global history indicator
- `time` - Current time (12h format)

## Git Status Features

Custom git formatter displays:
- Branch name (truncated if >32 chars)
- Remote tracking branch (when different)
- WIP indicator (for commits with "wip" in message)
- Sync status: `⇡`/`⇣` for commits ahead/behind remote
- Push status: `⇢`/`⇠` for push remote
- Stashes: `*N`
- Merge conflicts: `~N`
- Staged: `+N`
- Unstaged: `!N`
- Untracked: `?N`

## Installation

1. Clone the repo
2. Source the config in your `.zshrc`:

```zsh
source /path/to/.p10k.zsh
```

3. Restart zsh or run `source ~/.zshrc`

## Requirements

- Zsh 5.1+
- [Powerlevel10k](https://github.com/romkatv/powerlevel10k) installed
- [Nerd Fonts](https://github.com/ryanoasis/nerd-fonts) (v3 recommended)

## Customization

Run `p10k configure` for the interactive setup wizard, or edit `.p10k.zsh` directly. See [Powerlevel10k docs](https://github.com/romkatv/powerlevel10k#configuration) for details.
