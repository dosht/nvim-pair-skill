---
name: nvim-pair
description: >-
  Drive a live Neovim instance running inside a tmux session over its
  msgpack-RPC socket, so a human and an agent edit the SAME buffers in real
  time. Use this to pair program in nvim / drive neovim / control a tmux nvim /
  run a shared editor session: open files, jump to lines, read exact buffer
  ranges, run ex/lua commands, and make live edits that appear instantly in the
  human's attached terminal. Triggers: "pair program in nvim", "drive neovim",
  "tmux nvim", "shared editor session", "edit my open buffer".
---

# nvim-pair

Control a real Neovim over its RPC socket via the bundled `bin/nvim-pair` CLI.
The human's TUI and you are two clients of the **same** nvim process, so every
navigation and edit you make shows up instantly in their view. This is RPC, not
screen-scraping.

## Safety invariant (read first)

Edits act on the **live, possibly-unsaved buffer**. This tool **never auto-saves**.
Only save when the human explicitly asks, by running `cmd ... -- write`. Do not
issue `:w` / `:wq` on your own initiative.

## Setup: target a session

Always start by ensuring a session exists, then use `--session <name>` for every
verb. `ensure-session` creates a detached tmux session with `nvim` on a
deterministic socket if one isn't already running, and prints how the human
attaches. It is idempotent — safe to call every time.

```sh
# Create-or-reuse the session, then tell the human to attach:
bin/nvim-pair ensure-session pair --cwd "$PWD"
#   -> prints:  tmux attach -t pair

# (Optional) just resolve the socket of an already-running session:
bin/nvim-pair discover --session pair
```

If the human already has a session running nvim, skip `ensure-session` and pass
`--session <their-name>` directly. To target a raw socket instead of a session,
pass `--socket <path>` to any verb.

## Verbs

```sh
# Read (no UI chrome — exact buffer text):
bin/nvim-pair cursor      --session pair                       # FILE:LINE:COL
bin/nvim-pair read        --session pair                       # whole buffer
bin/nvim-pair read-range  --session pair --start 40 --end 80   # lines 40..80

# Navigate:
bin/nvim-pair open  --session pair src/Main.scala --line 120   # opens + centers
bin/nvim-pair goto  --session pair --line 120

# Live edit (NOT saved):
bin/nvim-pair edit   --session pair --start 42 --end 45 --text $'new line a\nnew line b'
echo "$NEWCODE" | bin/nvim-pair edit --session pair --start 42 --end 45 --stdin
bin/nvim-pair insert --session pair --line 42 --text "prepended line"

# Escape hatches:
bin/nvim-pair cmd  --session pair -- normal gg=G     # any ex command
bin/nvim-pair lua  --session pair -- print(vim.fn.bufnr())
bin/nvim-pair cmd  --session pair -- write           # ONLY explicit save

# Shared-view screenshot (plain text of the human's pane):
bin/nvim-pair capture --session pair
```

`edit` replaces 1-based inclusive lines `[start..end]` with the supplied text
(line count may change). `insert` adds text before a 1-based line, shifting the
rest down. Pass replacement text via `--text` or `--stdin`.

## Workflow guidance

1. `ensure-session` and surface the attach command to the human once.
2. `open` the file, `read-range` the region you intend to touch (don't guess —
   read first), make the `edit`, then `read-range` again to confirm.
3. Leave the buffer unsaved unless the human asks you to `write`.
4. If a command errors with "no listening nvim RPC socket" or "session does not
   exist", run `ensure-session` (or ask which session to target).
