# Pair-programming walkthrough

A realistic session: the agent sets up a shared editor, the human attaches, and
they work the same buffer together. Commands below assume `nvim-pair` is on
`PATH`; otherwise call it by absolute path.

## 1. Start (or reuse) the shared session

```sh
$ nvim-pair ensure-session pair --cwd ~/src/myproject
nvim-pair: creating detached tmux session 'pair' (cwd: /Users/me/src/myproject).
nvim-pair: nvim ready. Attach with:  tmux attach -t pair
/Users/me/.../nvim-pair/pair.sock
```

The agent relays the attach hint to the human, who runs (in their own terminal):

```sh
tmux attach -t pair
```

Now both sides are looking at the same nvim.

## 2. Open the file the human wants to work on

```sh
$ nvim-pair open --session pair src/app/router.ts --line 48
nvim-pair: opened /Users/me/src/myproject/src/app/router.ts at line 48
```

The human's screen jumps to line 48, centered — they see it move.

## 3. Read exactly what's there (no guessing)

```sh
$ nvim-pair cursor --session pair
/Users/me/src/myproject/src/app/router.ts:48:1

$ nvim-pair read-range --session pair --start 46 --end 52
  app.get("/health", (_req, res) => {
    res.status(200).send("ok");
  });

  app.get("/users/:id", async (req, res) => {
    const user = await db.users.find(req.params.id);
```

## 4. Make a live edit (unsaved)

Replace lines 50-51 with a guarded version. The human watches it change in place.

```sh
$ nvim-pair edit --session pair --start 50 --end 51 --text $'  app.get("/users/:id", async (req, res) => {\n    if (!req.params.id) return res.status(400).send("missing id");\n    const user = await db.users.find(req.params.id);'
nvim-pair: replaced lines 50..52 (buffer not saved)
```

Confirm the result:

```sh
$ nvim-pair read-range --session pair --start 50 --end 53
  app.get("/users/:id", async (req, res) => {
    if (!req.params.id) return res.status(400).send("missing id");
    const user = await db.users.find(req.params.id);
```

Piping from a heredoc/file works too:

```sh
$ cat patch.txt | nvim-pair edit --session pair --start 50 --end 52 --stdin
```

## 5. Glance at the human's actual screen

```sh
$ nvim-pair capture --session pair
 46   app.get("/health", (_req, res) => {
 ...
 50   app.get("/users/:id", async (req, res) => {
 51     if (!req.params.id) return res.status(400).send("missing id");
 ...
 INSERT --  router.ts                                   50:1
```

## 6. Save — only when the human asks

The buffer stays dirty until explicitly told to save:

```sh
$ nvim-pair cmd --session pair -- write
nvim-pair: ran ex command :write
```

## Escape hatches

```sh
# reformat the whole buffer
$ nvim-pair cmd --session pair -- normal gg=G

# arbitrary lua
$ nvim-pair lua --session pair -- vim.lsp.buf.format()

# target a raw socket instead of a session name
$ nvim-pair read --socket /tmp/some/nvim.sock
```
