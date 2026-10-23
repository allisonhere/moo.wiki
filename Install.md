<a href="Home"><img src="https://raw.githubusercontent.com/allisonhere/moo/master/assets/moo-logo.png" alt="moo" width="40" align="left" /></a> <strong>moo wiki</strong> · <a href="Home">Home</a> · <a href="Documentation">Documentation</a>

# Install moo

moo has its own installers and release downloads. The install steps on herdr.dev (and the [upstream install page](Docs-install) in this wiki) install **upstream Herdr**, not moo, so don't use them for this.

## Prebuilt binary (Linux)

Checksum-verified; installs to `~/.local/bin`. Set `MOO_VERSION` to pin a release.

```bash
curl -fsSL https://raw.githubusercontent.com/allisonhere/moo/master/scripts/install.sh | sh
```

Make sure `~/.local/bin` is on your `PATH`, then run:

```bash
moo
```

## Build from source (macOS, or any platform)

You need:

- a Rust toolchain compatible with the checkout (it follows `rust-toolchain` and `Cargo.lock`);
- **Zig 0.16.0 exactly**, for the vendored libghostty-vt terminal core. Newer Zig (0.17) does not build it. Put `zig` on your `PATH` or set `ZIG=/path/to/zig`; with [mise](https://mise.jdx.dev), `mise use -g zig@0.16.0` pins it;
- a real terminal emulator with ANSI and mouse support.

```bash
git clone https://github.com/allisonhere/moo
cd moo
./scripts/install-moo.sh
```

That builds the locked release binary and installs it to `~/.local/bin`. Set `MOO_INSTALL_DIR` to choose another directory. The script does not edit your shell configuration.

## Run from a checkout

For development, run the debug build directly:

```bash
cargo run --bin moo
```

Debug builds use separate `moo-dev` directories, so they share no state with a release install.

## Where things live

| | Upstream Herdr | moo | moo debug build |
| --- | --- | --- | --- |
| Binary | `herdr` | `moo` | `moo` |
| Config | `~/.config/herdr` | `~/.config/moo` | `~/.config/moo-dev` |
| State and logs | `~/.local/state/herdr` | `~/.local/state/moo` | `~/.local/state/moo-dev` |
| Environment variables | `HERDR_*` | `MOO_*` | `MOO_*` |

moo never touches an upstream Herdr install.

## Update

moo does not fetch upstream Herdr updates, and `moo update` only explains this. To update, run the installer again (the one-line command above, or `git pull` and `./scripts/install-moo.sh`).

## Remove

```bash
rm -f ~/.local/bin/moo
rm -rf ~/.config/moo ~/.local/state/moo
```

This does not touch upstream Herdr data.

## Troubleshooting

- **`zig executable not found`, or a Zig version error:** install Zig 0.16.0 (see above).
- **`moo: command not found`:** `~/.local/bin` (or your `MOO_INSTALL_DIR`) is not on your `PATH`.
- **`refusing to use a Moo socket inherited from another product`:** you started moo inside a managed pane of another product, such as upstream Herdr. Start it from a normal terminal.

More is in the [fork guide](Fork-guide).
