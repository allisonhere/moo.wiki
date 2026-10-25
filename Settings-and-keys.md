<a href="Home"><img src="https://raw.githubusercontent.com/allisonhere/moo/master/assets/moo-logo.png" alt="moo" width="48" align="left" /></a> <strong>moo wiki</strong> · <a href="Home">Home</a> · <a href="Documentation">Documentation</a>

# Settings and keys

Open the command palette with `prefix+space` (default prefix `ctrl+b`) and choose settings, or use the settings keybinding.

## Moving around

Settings opens with the **left pane** (the section list) focused.

| Where | Key | Does |
| --- | --- | --- |
| Section list | `↑` `↓` or `j` `k` | Move between sections |
| Section list | `→`, `l` or `Enter` | Move into the section's choices |
| Choices | `↑` `↓` or `j` `k` | Move the selection |
| Choices | `Enter` | Apply the selected choice |
| Choices | `←` or `h` | Back to the section list |
| Either | `Tab` / `Shift+Tab` | Next / previous section |
| Either | `Esc` | Close |

Clicking a section or a choice works too. The footer hint changes with the focused pane.

## Plugins

**plugins** lists the actions of every linked plugin that the server's host can run, such as *Start Ovis*, *Stop Ovis* and the autostart and network switches. Select one and press `Enter` (or click **run**) to invoke it, the same as `moo plugin action invoke`. The status line says the action started; read its output with `moo plugin log list`. Needs a server that advertises the plugin requests (an older one says "update and restart").

## Dialog size

The dialog is as tall as its tallest section, so it does not resize as you switch sections. On a short terminal it is clamped to the screen and the long lists scroll.

## Related dialogs

`moo agent history` prints recorded agent status changes (newest last, up to 500 kept across restarts). The same timeline is in the command palette as **session replay** for the focused pane.

[Credits and documentation changes](Docs-credits).
