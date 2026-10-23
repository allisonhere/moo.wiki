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

## Stopping with the server

Ovis stops when its moo server does. Its supervisor watches the server's socket, and once the server has been unreachable for 10 seconds Ovis shuts itself down, so about 15 seconds after `moo server stop`, a crash or a kill. A quick stop and start of the server leaves it running, and the startup hook starts it again with the next server. Set `OVIS_STOP_WITH_MOO=0` in the plugin's `env` file to keep it running without a server, or `OVIS_HOST_GRACE_MS` to change the 10 seconds. Started by hand outside moo, it never stops itself. Needs the updated Ovis, so run `stop` then `start` once after updating.

## Autostart

```bash
moo plugin action invoke devswha.ovis.autostart-off   # stop it starting with moo
moo plugin action invoke devswha.ovis.autostart-on
moo plugin action invoke devswha.ovis.stop            # stop it now
```

`OVIS_AUTOSTART=0` in the plugin's `env` file does the same as `autostart-off`. A plain `start` always starts it. List what a plugin offers with `moo plugin list`, and read an action's output with `moo plugin log list`.

## Network access

**Settings → Phone & devices → Network access** in the app chooses who can open it:

- **This PC only** (the default) listens on `127.0.0.1`.
- **Local network** listens on every interface but answers only connections from this PC or a private address (`10/8`, `172.16/12`, `192.168/16`, link-local, IPv6 loopback and unique-local). Anything else, including a forwarded router port, a public interface or a Tailscale address used directly, gets a 403. The check uses the connection's own address, not headers.

It switches immediately without a restart (open connections drop and reconnect), and it won't turn on until `OVIS_TOKEN` is set or a device is paired. The same switch is the plugin actions:

```bash
moo plugin action invoke devswha.ovis.network-lan
moo plugin action invoke devswha.ovis.network-local
```

An explicit `HOST` overrides the setting. The filter is in the app, not the network, so keep a firewall in front of a PC that is reachable from the internet. Your Ovis needs a restart (`stop` then `start`) after updating to get this setting.

## Privacy and safety

- **Usage counts are off.** Stock Ovis reports anonymous usage counts to its author's server by default; the moo build does not unless you set `OVIS_TELEMETRY=1`.
- It binds to `127.0.0.1` by default. The app can send prompts to your agents, so set a token or pair devices before exposing it to a LAN, Tailscale or a proxy.

## Known issues

- **Terminal view and the TUI.** The browser's Terminal view attaches directly to a pane and moo resizes that pane's terminal to the browser's size. The moo TUI can look frozen or garbled for that pane until the view is closed. This is the suspected cause and has not been fully confirmed. The Chat view does not attach.
- Each server (installed, debug) links and starts its own copy; if two run, the second should move to another port.
