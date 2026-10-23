<p align="center">
  <img src="https://raw.githubusercontent.com/allisonhere/moo/master/assets/moo-logo.png" alt="moo logo" width="160" />
</p>

# moo — Multiple Operators Orchestrated

moo is a fork of [Herdr](https://github.com/herdrdev/herdr), the terminal runtime for coding agents. It keeps Herdr's detachable server, panes and agent status. The binary is `moo`, and its config, state and sockets live under `moo` paths, so it never touches an upstream Herdr install. This wiki covers what moo adds; everything else follows upstream, with `moo` in place of `herdr`.

```bash
moo
```

`ctrl+b q` detaches and `moo` reattaches.

## Pages

- [Install](Install): prebuilt binary, building from source, updating
- [Documentation](Documentation): the full docs, mirrored from the repo
- [Agent handoff](Agent-handoff): forward one agent's output to another
- [Settings and keys](Settings-and-keys): navigating the Settings dialog
- [What survives a restart](What-survives-a-restart): layout, history and agent sessions
- [Web UI with Ovis](Web-UI-with-Ovis): the browser and phone client, run as a moo plugin

## Links

- Source and README: <https://github.com/allisonhere/moo>
- Fork guide: `docs/next/website/src/content/docs/moo.mdx` in the repo
- Licence: Apache-2.0, as upstream
