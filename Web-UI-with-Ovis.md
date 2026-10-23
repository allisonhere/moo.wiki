<a href="Home"><img src="https://raw.githubusercontent.com/allisonhere/moo/master/assets/moo-logo.png" alt="moo" width="48" align="left" /></a> <strong>moo wiki</strong> · <a href="Home">Home</a> · <a href="Documentation">Documentation</a>

# Web UI with Ovis

[Ovis](https://github.com/devswha/ovis) is a browser and phone client for herdr-style runtimes: a chat view of each agent's transcript, tap-to-approve cards, a live terminal and push alerts. moo runs it as a plugin. Ovis itself is MIT-licensed, by devswha.

moo needs a moo-compatible build of Ovis. Stock Ovis expects herdr's names. The moo build reads moo's `MOO_*` plugin environment, drives the `moo` CLI and `~/.config/moo/moo.sock`, and has the changes below.

The moo-compatible build is the `moo` branch of [allisonhere/ovis](https://github.com/allisonhere/ovis/tree/moo), a fork of devswha/ovis. Stock Ovis will not work with moo.

## Set it up

A linked checkout is not built for you, so build it first:

```bash
git clone -b moo https://github.com/allisonhere/ovis
cd ovis
bun install && bun run build
moo plugin link "$PWD"
moo plugin action invoke devswha.ovis.start
```

It listens on `http://127.0.0.1:7317`. moo's startup hook then starts it with every moo server start.

## Autostart

```bash
moo plugin action invoke devswha.ovis.autostart-off   # stop it starting with moo
moo plugin action invoke devswha.ovis.autostart-on
moo plugin action invoke devswha.ovis.stop            # stop it now
```

`OVIS_AUTOSTART=0` in the plugin's `env` file does the same as `autostart-off`. A plain `start` always starts it. List what a plugin offers with `moo plugin list`, and read an action's output with `moo plugin log list`.

## Privacy and safety

- **Usage counts are off.** Stock Ovis reports anonymous usage counts to its author's server by default; the moo build does not unless you set `OVIS_TELEMETRY=1`.
- It binds to `127.0.0.1`. The app can send prompts to your agents, so set a token or pair devices before exposing it to a LAN, Tailscale or a proxy.

## Known issues

- **Terminal view and the TUI.** The browser's Terminal view attaches directly to a pane and moo resizes that pane's terminal to the browser's size. The moo TUI can look frozen or garbled for that pane until the view is closed. This is the suspected cause and has not been fully confirmed. The Chat view does not attach.
- Each server (installed, debug) links and starts its own copy; if two run, the second should move to another port.
