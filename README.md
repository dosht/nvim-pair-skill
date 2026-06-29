# nvim-pair-skill

A portable agent skill that lets **any** coding agent (Claude Code, opencode, Pi
agents, Cursor, …) drive a **live Neovim** running inside a **tmux** session —
for pair programming where the human and the agent see and edit the **same
buffers in real time**.

## How it works

A running `nvim` is a msgpack-RPC server. The TUI a human is attached to is just
*one client* of that process, so any edit or navigation sent over RPC appears
instantly in their view. `bin/nvim-pair` talks to that RPC socket via
`nvim --server <socket> --remote-send` / `--remote-expr`. This is **not**
screen-scraping; it is the same mechanism plugins and `nvr` use.

Two implementation details worth knowing (and the reason discovery is non-trivial):

- nvim spawns a **parent** process plus an `nvim --embed` **child**, and the
  **listening socket belongs to the `--embed` child**, not the parent. Discovery
  therefore walks the whole process subtree under the tmux pane, not just the
  pane's direct child.
- On macOS those sockets live under `$TMPDIR/nvim.<user>/<rand>/nvim.<pid>.0`.
  When *this tool* creates a session it instead launches nvim with an explicit
  `--listen <deterministic-path>` so later discovery is trivial.

Socket discovery for an existing session:

1. `tmux list-panes -t <session> -F '#{pane_pid}'`
2. walk the process subtree (`ps -o pid,ppid -ax`) from that pid to find the
   `nvim`/`nvim --embed` descendants
3. `lsof -U -a -p <those-pids>` → the unix socket path nvim is listening on
4. verify with `nvim --server <sock> --remote-expr 'getcwd()'`

## Requirements

`bash`, `tmux`, `nvim`, and standard unix tools (`lsof`, `ps`, `awk`). No Python,
no Node. Tested on macOS (nvim 0.12, tmux 3.6a, zsh).

## Safety

Edits operate on the **live, possibly-unsaved** buffer. The tool **never
auto-saves** — saving happens only when the caller explicitly runs
`nvim-pair cmd ... -- write`. See [SKILL.md](SKILL.md).

## Quick start

```sh
# create-or-reuse a session named "pair", launch nvim in it, print attach hint
bin/nvim-pair ensure-session pair --cwd "$PWD"

# in another terminal, the human attaches:
tmux attach -t pair

# now drive it:
bin/nvim-pair open       --session pair README.md --line 1
bin/nvim-pair read-range --session pair --start 1 --end 20
bin/nvim-pair edit       --session pair --start 3 --end 3 --text "edited live"
bin/nvim-pair capture    --session pair
```

See [examples.md](examples.md) for a full walkthrough and [SKILL.md](SKILL.md)
for the complete verb reference.

---

## Install per agent

### Claude Code

Claude Code auto-discovers skills via `SKILL.md` under `~/.claude/skills/<name>/`.
Symlink (recommended, so updates here propagate) or copy this repo in:

```sh
ln -s "$(pwd)" ~/.claude/skills/nvim-pair
# or:  cp -R "$(pwd)" ~/.claude/skills/nvim-pair
```

The skill triggers on phrases like "pair program in nvim", "drive neovim",
"tmux nvim", "shared editor session". The agent then calls `bin/nvim-pair`
(reference it by absolute path, e.g. `~/.claude/skills/nvim-pair/bin/nvim-pair`).

### opencode

opencode implements the Anthropic Agent Skills spec and discovers skills from,
among others, `~/.claude/skills/`, `~/.config/opencode/skills/`, and project-local
`.opencode/skills/` (first match by name wins). So the same `SKILL.md` works:

```sh
# either reuse the Claude location:
ln -s "$(pwd)" ~/.claude/skills/nvim-pair
# or install under opencode's own dir:
ln -s "$(pwd)" ~/.config/opencode/skills/nvim-pair
```

> **Assumption / accuracy note:** opencode skill discovery is provided by
> opencode core (and historically by community plugins such as
> `opencode-agent-skills`). Discovery paths and the "first name wins" rule are
> per opencode's published Agent Skills docs as of mid-2026; if your opencode
> build differs, fall back to the **generic** method below — opencode can always
> run `bin/nvim-pair` as a shell command via its bash tool.

### Pi agents

Pi coding-agent extensions are **TypeScript modules** placed in
`~/.pi/agent/extensions/` (global) or `.pi/extensions/` (project). A tool's
`execute` can shell out via `pi.exec(command, args, opts)`. A thin wrapper that
exposes `bin/nvim-pair` as a Pi tool looks like:

```ts
// ~/.pi/agent/extensions/nvim-pair.ts
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";
import { Type } from "typebox";

const BIN = "/ABSOLUTE/PATH/TO/nvim-pair-skill/bin/nvim-pair";

export default function (pi: ExtensionAPI) {
  pi.registerTool({
    name: "nvim_pair",
    label: "nvim-pair",
    description:
      "Drive a live Neovim in a tmux session (open/goto/read/edit/cmd/capture). " +
      "Subcommand reference: run with no args.",
    parameters: Type.Object({
      args: Type.Array(Type.String(), {
        description: "argv for nvim-pair, e.g. ['read-range','--session','pair','--start','1','--end','20']",
      }),
      stdin: Type.Optional(Type.String()),
    }),
    async execute(_id, params, signal) {
      const res = await pi.exec(BIN, params.args, { signal, timeout: 15000, stdin: params.stdin });
      return {
        content: [{ type: "text", text: (res.stdout || "") + (res.stderr || "") }],
        details: { code: res.code },
      };
    },
  });
}
```

> **Assumption / accuracy note:** the extension file location, `pi.registerTool`,
> and `pi.exec` shape above follow Pi's published `extensions.md` (TypeScript
> modules, `~/.pi/agent/extensions/`). The exact `pi.exec` options (e.g. whether
> `stdin` is supported as shown) may vary by Pi version — verify against your
> installed `@earendil-works/pi-coding-agent` types. If anything differs, use the
> **generic** method below; Pi can run `bin/nvim-pair` through its built-in shell
> tool without any extension.

### Generic fallback (works with ANY agent that can run shell)

No native skill format required. Any agent with a shell/bash tool just runs the
script directly. Put it on `PATH` (or call by absolute path):

```sh
ln -s "$(pwd)/bin/nvim-pair" /usr/local/bin/nvim-pair   # optional
nvim-pair ensure-session pair --cwd "$PWD"
nvim-pair open --session pair src/Main.scala --line 120
```

Point your agent's system prompt / rules file (e.g. `AGENTS.md`, `.cursorrules`)
at this README and at `bin/nvim-pair --help`. The CLI is the whole contract.

## CLI reference

Run `bin/nvim-pair --help` for the full, authoritative list. Subcommands:
`discover`, `ensure-session`, `open`, `goto`, `read`, `read-range`, `cursor`,
`cmd`, `lua`, `edit`, `insert`, `capture`.
