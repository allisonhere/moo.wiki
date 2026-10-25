<a href="Home"><img src="https://raw.githubusercontent.com/allisonhere/moo/master/assets/moo-logo.png" alt="Moo" width="40" align="left" /></a> <strong>Moo wiki</strong> · <a href="Home">Home</a> · <a href="Documentation">Documentation</a>

# Install Moo

Use the [installation guide](Docs-install) for supported downloads, source builds, updates, and platform limitations.

## Linux binary

The installer verifies the release checksum and installs to `~/.local/bin`. Set `MOO_VERSION` to pin a release or `MOO_INSTALL_DIR` to change the destination.

```sh
curl -fsSL https://raw.githubusercontent.com/allisonhere/moo/master/scripts/install.sh | sh
moo
```

## Source build

Install Rust and Zig **0.16.0**. Put Zig on `PATH` or set `ZIG=/path/to/zig`. On Linux or macOS:

```sh
git clone https://github.com/allisonhere/moo
cd moo
./scripts/install-moo.sh
```

Windows requires a configured native build environment or an available Moo Windows archive, including its app-local ConPTY runtime. See [Windows support](Docs-windows-beta).

## Update

Rerun the installer, or pull the desired source revision and rerun `./scripts/install-moo.sh`. `moo update` explains the update process; it does not download binaries.

## Paths and removal

Release builds use `~/.config/moo` and `~/.local/state/moo`. Debug builds use `moo-dev` directories. Deleting the binary leaves sessions and configuration in place. Back up needed data before deleting those directories.

See the [Moo guide](Fork-guide) for troubleshooting and complete removal instructions.

[Credits and documentation changes](Docs-credits).
