<a href="Home"><img src="https://raw.githubusercontent.com/allisonhere/moo/master/assets/moo-logo.png" alt="moo" width="48" align="left" /></a> <strong>moo wiki</strong> · <a href="Home">Home</a> · <a href="Documentation">Documentation</a>

# Agent handoff

Send one agent's recent output to another agent as a prompt.

```bash
moo agent handoff <from> <to> [--lines N] [--note TEXT]
```

- `<from>` and `<to>` are agent names or pane IDs (for example `builder`, `w1:p2`).
- It reads the last `--lines` lines (default 40) of `<from>`'s recent output.
- With `--note`, your text goes first, then `Output from <from>:` and the output.
- It exits 1 with a message if `<from>` has no output.

```bash
moo agent wait builder --until idle --timeout 120000
moo agent handoff builder reviewer --lines 80 --note "Review this change"
```

## In the TUI

Open the command palette (`prefix+space`) and choose **agent handoff**. It appears when at least two agents exist.

Pick the source in the **from** column and the target in the **to** column. `↑` `↓` or `j` `k` move, `Tab` or `←` `→` switch columns, `Enter` sends, `Esc` closes, and clicking a row selects it. It sends the same read-then-prompt request as the CLI, so a blocked or busy target shows an error and the picker stays open to retry. It needs a server that is new enough to advertise those requests; an older one says "update and restart".

## How it works

Handoff is two ordinary requests, `agent read` then `agent prompt`, so their usual checks apply. A blocked target returns `agent_blocked`. It copies what is on screen at that moment, not the agent's final answer, so a long reply that has scrolled away is cut off at `--lines`.

Every other `moo agent` command is documented in the repo's CLI reference.

[Credits and documentation changes](Docs-credits).
