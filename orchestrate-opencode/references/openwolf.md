# OpenWolf repos

Only for repos with `.wolf/`. A worktree gets tracked files only, so `wolf-sync` copies the rules and memory in and merges what the worker learned back out. The script is `~/.claude/scripts/wolf-sync.mjs`; run it from inside the worktree as `node "$(cygpath -m ~/.claude/scripts/wolf-sync.mjs)" <in|out>`.

## Step 0: `wolf-sync in`

- Copies `AGENTS.md`, `.claude/settings.json` and `.wolf/{OPENWOLF.md,config.json,cerebrum.md,buglog.json,STATUS.md,anatomy*}`.
- Only `cerebrum.md` and `buglog.json` are merged back. The rest are read-only snapshots; the anatomy copy is a snapshot of `BASE` for `openwolf find`.
- With `settings.json` copied, Claude workers run the OpenWolf hooks against the worktree's own `.wolf`. Their `memory.md`, anatomy and ledger stay there and are never merged back.
- `.opencode/` is copied only when its plugin has a default export, which OpenCode v2 requires. OpenWolf 2.5.2's plugin has none, so OpenCode runs no hooks until 2.5.3+ is installed.
- Keep `.wolf` git-excluded; never un-exclude it.

## Step 1: lines for the OpenCode brief

- Follow the worktree's `AGENTS.md` and `.wolf/OPENWOLF.md`. They hold the find-first, Do-Not-Repeat and logging rules, so do not restate them.
- Name any git-excluded local rules file (e.g. `CLAUDE.local.md`) by absolute path: it reaches Claude workers on its own, not OpenCode.
- OpenCode runs no hooks, so it edits the worktree's `.wolf/cerebrum.md` and `.wolf/buglog.json` itself, append only. It lists each addition in its report or says "no new learnings".

## Step 4: record memory

- `.wolf/cerebrum.md` must hold each convention or gotcha learned, and `.wolf/buglog.json` each failed command, test, build or bug met. Take them from the worker's report or write them yourself.
- Add durable reviewer findings to the worktree's Do-Not-Repeat.
- Run `wolf-sync out --dry-run` and keep its output. An empty delta needs a stated reason.

## Step 5: `wolf-sync out`

Run it before removing any worktree, landed or discarded (failed attempts are worth keeping), and paste its output in the report.

- It merges only what the worker added since `in`: new `cerebrum.md` bullets under their section, and new `buglog.json` entries with ids continuing root's sequence and `related_bugs` remapped.
- Exact repeats are dropped, a lock makes parallel lanes safe, files are written LF-only, and a parse error leaves root untouched (exit 2). Running it twice is safe.
- Judge its "orchestrator review" lines yourself (use the `openwolf-merge` skill if it exists): near-duplicates, and entries the worker changed or removed (those are not merged).
- An empty delta needs a stated reason. The lane audit rejects a report with neither.
