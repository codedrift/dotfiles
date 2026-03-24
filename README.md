# dotfiles

Personal configuration files for a Linux development environment. Managed with symlinks and a simple install script.

## Overview

This repository contains configurations for:

- **Shell**: Zsh with zplug, custom aliases, and fzf integration
- **Editor**: Vim
- **Window Manager**: i3
- **Terminals**: Alacritty, Kitty, Terminator, Hyper
- **Theme**: Custom AVIT-based Zsh theme with git status

## Repository Structure

```
dotfiles/
├── install.sh           # Setup script — symlinks everything into $HOME
├── .zshrc               # Main Zsh configuration (plugins, aliases, functions)
├── .zshenv              # Zsh environment (loaded before .zshrc)
├── .zsh/
│   └── theme.zsh-theme  # Custom prompt theme with git integration
├── .vimrc               # Vim configuration
├── .i3/
│   └── config           # i3 window manager configuration
├── terminator/
│   └── config           # Terminator terminal configuration
├── alacritty.yml        # Alacritty terminal configuration
├── kitty.conf           # Kitty terminal configuration
└── .hyper.js            # Hyper terminal configuration
```

## Installation

```bash
git clone <repo-url> ~/dotfiles
cd ~/dotfiles
./install.sh
```

The install script:

1. Installs [zplug](https://github.com/zplug/zplug) (Zsh plugin manager) to `~/.zplug`
2. Symlinks `.zshrc`, `.zshenv`, `.vimrc`, and `.zsh/` into `$HOME`
3. Symlinks the Terminator config into `~/.config/terminator/`
4. Creates `~/.zsh_local` for machine-specific overrides (not tracked by git)

After running the script, restart your shell or run `source ~/.zshrc`.

## Local Overrides

Machine-specific configuration (environment variables, secrets, paths) goes into `~/.zsh_local`. This file is sourced at the end of `.zshrc` and is not tracked by git (`.gitignore` excludes `.local/`).

```bash
# Example ~/.zsh_local
export GITHUB_TOKEN="..."
export WORK_PROXY="http://proxy.corp:3128"
```

---

## Shell (Zsh)

### Plugins

Managed via [zplug](https://github.com/zplug/zplug):

| Plugin | Purpose |
|--------|---------|
| `zsh-users/zsh-completions` | Enhanced tab completions |
| `zsh-users/zsh-syntax-highlighting` | Command syntax highlighting |
| `zsh-users/zsh-history-substring-search` | History search by substring |
| `zsh-users/zsh-autosuggestions` | History-based inline suggestions |
| `junegunn/fzf` | Fuzzy finder |
| `plugins/kubectl` | Kubernetes CLI completions |
| `plugins/yarn` | Yarn completions |
| `sindresorhus/pure` | Minimal async prompt (alternative to custom theme) |

### Aliases

#### Navigation

| Alias | Command |
|-------|---------|
| `..` | `cd ..` |
| `....` | `cd ../..` |
| `......` | `cd ../../..` |
| `cdl <dir>` | `cd <dir> && ls` |
| `take <dir>` | `mkdir -p <dir> && cd <dir>` |

#### Git

| Alias | Command |
|-------|---------|
| `gs` | `git status` |
| `gd` | `git diff HEAD` (staged + unstaged) |
| `gp` | `git push` |
| `gl` | `git pull` |
| `gco` | `git checkout` |
| `gcm` | `git commit -m` |
| `gc` | `git clone` |
| `gac` | `git add -A && git commit` (with gitmoji prompt) |
| `glo` | `git log --oneline` |
| `gsl` | `git stash list` |

#### System

| Alias | Command |
|-------|---------|
| `aptupdate` | `sudo apt update && sudo apt upgrade` |
| `aptinstall` | `sudo apt install` |
| `aptdistupgrade` | `sudo apt dist-upgrade` |
| `ports` | Show all listening ports |
| `dockercleanall` | Remove all Docker containers and images |
| `npmlinked` | List globally linked npm packages |

### Functions

| Function | Description |
|----------|-------------|
| `take <dir>` | Create directory and navigate into it |
| `llg <pattern>` | List files filtered by grep pattern |
| `cdl <dir>` | Change directory and immediately list contents |
| `findin <dir>` | Interactive file finder (fzf) with clipboard copy |

### Key Bindings

| Key | Action |
|-----|--------|
| `Alt+Right` | Move forward one word |
| `Alt+Left` | Move backward one word |
| `Ctrl+R` | Fuzzy history search (fzf) |

### fzf

fzf is configured with `FZF_DEFAULT_OPTS="-e"` (exact match mode by default). It integrates with Zsh history search and the `findin` function.

---

## Custom Prompt Theme

Located at `.zsh/theme.zsh-theme`. Based on the AVIT theme, extended with detailed git information.

**Prompt shows:**
- Current user and hostname
- Current directory (abbreviated)
- Git branch name
- Git status indicator (clean / dirty)
- Number of commits ahead/behind the remote
- Time since last commit (color-coded by age)
- Last commit message

**Git status colors:**

| State | Color |
|-------|-------|
| Clean | Green |
| Dirty (uncommitted changes) | Red |
| Untracked files | Yellow |

---

## Vim

Minimal `.vimrc`:

- Line numbers enabled
- Syntax highlighting enabled

---

## i3 Window Manager

Configuration at `.i3/config`.

### Workspaces

10 workspaces, each named after a country:

```
1:brazil  2:norway  3:russia  4:spain    5:australia
6:germany 7:america 8:france  9:china   10:sweden
```

### Key Bindings

The modifier key is `$mod` (Super/Windows key).

#### Window Management

| Key | Action |
|-----|--------|
| `$mod+Enter` | Open Terminator terminal |
| `$mod+d` | Open application launcher (rofi) |
| `$mod+k` | SSH launcher (rofi) |
| `$mod+j` | File browser (rofi) |
| `$mod+h` | Split horizontally |
| `$mod+v` | Split vertically |
| `$mod+f` | Toggle fullscreen |
| `$mod+Shift+Space` | Toggle floating |
| `$mod+Arrow keys` | Focus window |
| `$mod+Shift+Arrow keys` | Move window |
| `$mod+Shift+Q` | Close window |
| `$mod+Shift+R` | Reload i3 |

#### Workspaces

| Key | Action |
|-----|--------|
| `$mod+1`–`$mod+0` | Switch to workspace |
| `$mod+Shift+1`–`$mod+Shift+0` | Move window to workspace |

#### System

| Key | Action |
|-----|--------|
| `$mod+Pause` | Power menu (lock / logout / suspend / reboot / shutdown) |
| `XF86AudioRaiseVolume` | Volume up |
| `XF86AudioLowerVolume` | Volume down |
| `XF86AudioMute` | Toggle mute |
| `Print` | Screenshot to `~/Pictures/` |

### Autostart

| Application | Purpose |
|-------------|---------|
| `nm-applet` | Network manager tray icon |
| `blueman-applet` | Bluetooth tray icon |
| `dropbox` | Dropbox sync |
| `parcellite` | Clipboard manager |
| `feh` | Sets desktop wallpaper |
| Lock screen script | Activates on startup |

### Status Bar

Custom Python status script shown in the i3bar at the top of the screen.

---

## Terminals

All terminals use the **Hack** monospace font and a dark color scheme.

### Alacritty (`alacritty.yml`)

- Font: Monospace, 11pt
- Color scheme: Tomorrow Night Bright
- Size: 80×24

### Kitty (`kitty.conf`)

- Font: Hack, 12pt
- Scrollback: 100,000 lines
- Active border: `#e0e0e0`, Inactive: `#111111`

### Terminator (`terminator/config`)

- Font: Hack, 12pt
- Shell: `/bin/zsh`
- Transparency: enabled
- Scrollback: unlimited
- No titlebar, no scrollbar

### Hyper (`.hyper.js`)

- Font: Hack, 17pt
- Scrollback: 40,000 lines
- Cursor: blinking block

**Plugins:**

| Plugin | Purpose |
|--------|---------|
| `hyper-broadcast` | Broadcast input to all panes |
| `hyper-search` | Search terminal output |
| `hyperterm-tabs` | Tab bar |
| `hypercwd` | Preserve working directory in new tabs |
| `hyperlinks` | Clickable URLs |
| `hyper-quit` | `Cmd+Q` to quit |
| `hyper-tab-touchbar` | macOS Touch Bar tab switcher |

---

## Tools & Dependencies

| Tool | Role |
|------|------|
| [zplug](https://github.com/zplug/zplug) | Zsh plugin manager |
| [fzf](https://github.com/junegunn/fzf) | Fuzzy finder |
| [rofi](https://github.com/davatorium/rofi) | Application launcher |
| [i3](https://i3wm.org/) | Tiling window manager |
| [gitmoji](https://gitmoji.dev/) | Emoji-based commit conventions |
| [pass](https://www.passwordstore.org/) | Password manager |
| [parcellite](http://parcellite.sourceforge.net/) | Clipboard manager |
| [feh](https://feh.finalrewind.org/) | Image viewer / wallpaper setter |
| [blueman](https://github.com/blueman-project/blueman) | Bluetooth manager |
