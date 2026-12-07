# Reviewer briefs

Paste the blocks below into briefs **verbatim**. A paraphrased scope block drifts: a reviewer that lacked the exact text went off-task into scratch probes.

## Scope block (every per-ticket reviewer, spares included)

> Stay on this diff. Read only the diff, the ticket and files the brief or the diff names. Allowed commands: `git diff/log/show`, reading and grepping files in the worktree, and at most one targeted test run of a single test id (parallelism capped at 2 workers) to check a specific claim - never a whole file or suite. Do not write, create or edit any file, including scratch scripts or temp files anywhere; do not probe the environment, venv, installed packages or library behaviour unrelated to the diff. If you cannot check a claim within these limits, report it as unverified instead of investigating further.

Fill in the repo's test command where the brief shows it.

## Watching a reviewer

Read each run's `events.jsonl` while it works. If it shows commands outside the scope block (scratch files, temp dirs, venv greps, whole-file test runs), stop the run at once (Windows: `taskkill /PID <relay pid> /T /F`) and re-dispatch it once with the same brief. A second off-task run counts as that reviewer failing: use the spare lane and tell the user.

## Guards add-on (`rev-3` only)

Append to its brief:

> Also read `<GUARDS paths>` (absolute; worktrees have no `.claude/skills`). Report violations in the diff under a `## Guards` heading, one subsection per guard. In the same section, check the diff against the repo's code conventions file if it has one (name its absolute path).

If `rev-3` fails, run only this add-on on `rev-1`.

## Final review (Step 6)

Three OpenCode sessions, one after another, from the final worktree. Running them in the worktree (not a clone) keeps their sessions in this project's `opencode session list` and lets them run the touched tests. Each stage writes no files; you save its JSON.

Prompts live in `final-review/` next to this file: `main.md`, `debate.md`, `final.md`, and `schema.md` for the JSON. Fill each `{{...}}` yourself and pass the result as the brief: `BASE` is `<start>`, `HEAD` is `BASE`'s tip, `SCHEMA` is the absolute path of `schema.md`, `SPEC` is the plan from `/debate-plan` (`plan.md`) or else every ticket file, `STANDARDS` lists whichever of `CONTRIBUTING.md`, `AGENTS.md`, `CLAUDE.md` and `docs/agents/` exist, `GUARDS` and `TEST_CMD` as in Step 1. Paths are absolute.

`REVIEW_DIR` holds the three JSON files and each stage's `--out-dir`. It sits outside the worktree (a repo overlay may name it; otherwise a temp dir).

1. **Main:** `/opencode-delegate --lane review-main --cd <worktree> --timeout FINAL_TIMEOUT --out-dir REVIEW_DIR/main` with `main.md`. Save its JSON as `main.json`, dropping findings under 0.5 confidence. Note the `sessionId` from `result.json`. If it approves with no findings, skip stages 2 and 3.
2. **Debate:** `--lane review-debate`, a new session, `--out-dir REVIEW_DIR/debate`, with `debate.md` and `main.json` inlined. Save `debate.json`.
3. **Final call:** `--lane review-main --session <main sessionId>`, `--out-dir REVIEW_DIR/final`, sending only `final.md` with `debate.json` inlined. Resuming keeps the code the main reviewer already read, so this stage is short. Save `final.json`.

Then fix the `agreed` findings through OpenCode, check each `contested` one against the code yourself, and leave `withdrawn` ones. A design question the code cannot settle goes into your report to whoever dispatched you, never to the reviewers or straight to the user.

**When a stage fails:**
- A timeout gets one `continue` on the same session (`recovery.md` A). A reviewer often finishes its thought just after the cutoff.
- Main fails twice: run `main.md` through `/claude-delegate --lane final-fb` and skip the debate; say so in the report.
- Debate fails twice: triage `main.json` alone and say the debate was skipped.

The final review does not re-run the guards per ticket; `rev-3` did that. `main.md` only checks the branch against them as a whole.
