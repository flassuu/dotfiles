# AGENTS.md — Dotfiles

## What this is

Arch Linux and Hyprland configuration managed in one repository. Each
`~/.config/<app>` directory is a symlink to `.dotfiles/.config/<app>`, created by
GNU Stow.

## Commands

| Task | Command |
|---|---|
| Inspect link | `readlink -f ~/.config/<app>` |
| Inspect all links | `find ~/.config -maxdepth 1 -type l -lname '*dotfiles*'` |
| Review state | `git status`, `git diff` |
| Fish syntax | `fish -n .config/fish/config.fish` |
| Neovim load | `nvim --headless -c 'qa'` |

Hyprland, Waybar, Kitty and Quickshell validation is application-specific and
requires the running desktop session. Do not run Stow or replace links without
confirmation.

## Layout

```text
.config/hypr/        Hyprland entry point and modules
.config/matugen/     colour generation config and templates
.config/kitty/       terminal
.config/fish/        shell
.config/nvim/        editor
.config/waybar/      status bar
.config/rofi/        launcher
.config/quickshell/  desktop shell widgets
.config/cava/        audio visualiser
.config/btop/        resource monitor
.config/yazi/        file manager
.config/mpv/         media player
.config/vesktop/     Discord client theme
.config/gowall/      wallpaper tooling
.config/fastfetch/   system info
docs/                architecture and matugen notes
```

## Rules

- Never hand-edit generated colour files. `docs/matugen.md` lists the pipeline
  and the generated outputs.
- Change templates or source palettes, not their output targets.
- Do not move or rename `.config` directories without checking existing Stow
  links.
- Do not add machine-specific secrets, session data, caches or crash dumps.
- Preserve `.stow-local-ignore`.
- System-level changes require confirmation and a backup.
- One concern per commit; Conventional Commits in English. Never push without
  confirmation.

## Vault context

The owner's notes live in:

```text
~/Documents/Obsidian/kernel.v02/06 - Projects/200_DOTFILES/
```

The vault holds decisions and session history; this repository holds the
configuration and technical notes. Use `project-vault` for meaningful work.

## Verification

Minimum: `git diff`, `fish -n` for shell changes, `nvim --headless -c 'qa'` for
editor changes, and link resolution. Visual/desktop checks are manual.
