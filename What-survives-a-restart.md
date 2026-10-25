<a href="Home"><img src="https://raw.githubusercontent.com/allisonhere/moo/master/assets/moo-logo.png" alt="moo" width="48" align="left" /></a> <strong>moo wiki</strong> · <a href="Home">Home</a> · <a href="Documentation">Documentation</a>

# What survives a restart

What moo keeps when a server stops and starts again, and what it can't.

## Kept

- **Layout:** workspaces, tabs and panes are saved to `session.json`.
- **Agent status history:** `agent-history.json` keeps up to 500 status changes.
- **Agent conversations:** with `[session] resume_agents_on_restore` on (the default), moo relaunches a pane's agent with its own resume command, such as `claude --resume <id>`, when the agent's integration reported a session reference. Claude Code also keeps its transcript on disk, so `claude --resume` works regardless of moo.

## Not kept

- **Running processes.** A restarted agent is a new process. A turn in flight is cut off.
- **Terminal scrollback**, unless pane history is on.

## Pane history (opt in)

Off by default, because pane output can contain secrets. Turn it on in `config.toml`:

```toml
[experimental]
pane_history = true
```

It stores recent screen contents in `session-history.json` next to `session.json`, and replays them only when the pane layout matches the saved layout exactly. It only helps for output produced after it is on and saved. Treat the file like shell history.

## Separate servers

The installed `moo` and a debug build (`cargo run`) use different config directories (`~/.config/moo` and `~/.config/moo-dev`), so their sessions, history and plugin links are separate.

[Credits and documentation changes](Docs-credits).
