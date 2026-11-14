# Architecture

## Deployment

`~/.config/<app>` is a symlink to `.dotfiles/.config/<app>`. The repository is
the source of truth; the live configuration is the linked tree. Stow manages the
links, and `.stow-local-ignore` excludes session data, caches and generated
Markdown assets.

Changing a file through `~/.config/<app>` changes the repository file. Commit it
there only after reviewing the diff.

## Hyprland modules

`.config/hypr/hyprland.lua` is the entry point. It loads:

| Module | Responsibility |
|---|---|
| `config/animations` | animation curves and transitions |
| `config/autostart` | session processes |
| `config/common` | cursor and fonts |
| `config/colors` | generated colour palette |
| `config/env` | environment variables |
| `config/input` | input devices and gestures |
| `config/keybinds` | keybindings and dispatchers |
| `config/layouts` | dwindle layout |
| `config/misc` | misc, xwayland and ecosystem options |
| `config/monitors` | outputs, resolution and scaling |
| `config/style` | general, group and decoration |
| `config/variables` | shared paths and defaults |
| `config/window-state` | remembered geometry |
| `config/windowrules` | window and layer rules |

## Colour generation

Matugen reads one colour source, renders templates, and writes application
outputs. The outputs are generated artefacts: edit the source palette or
template, never the output file. The full pipeline and output list live in
[matugen.md](matugen.md).

## Other applications

Each `.config/<app>` directory owns one application's configuration. Keep
application-specific notes beside that configuration only when they are not
already covered here.
