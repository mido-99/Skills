---
name: orchestrate-opencode
description: Orchestrate one ticket, or a set of tickets, end to end through OpenCode - per-ticket git worktree, OpenCode implements, a code review plus three parallel OpenCode reviewers, then rebase and fast-forward onto the branch and clean up; for several tickets, one Sonnet subagent per lane and a final whole-branch debate review (main reviewer, challenger, final call) run in the final worktree. Use when the user wants to run a ticket or a folder of tickets through OpenCode with a worktree, reviewer loop and landing on a feature branch, or says "orchestrate opencode", "dispatch this ticket to OpenCode and land it", or "run the OpenCode workflow". If the repo has its own `.claude/skills/orchestrate-<repo>` skill, use that one instead. Prefer opencode-delegate when the user will review and commit the diff themselves.
---

# Orchestrate OpenCode

You orchestrate and review; OpenCode writes the code. Each ticket gets its own worktree, so a bad run is discarded, not repaired.

- **Repo overlay:** if `.claude/skills/orchestrate-<repo>/SKILL.md` exists in the repo, follow it instead.
- **References** (next to this file, absolute paths; read each when a step needs it, not before): `config.md` lanes, timeouts, test env, skill paths · `reviewer-briefs.md` Steps 2 and 6, with its prompts in `final-review/` · `recovery.md` Step 3 and hygiene · `openwolf.md` repos with `.wolf/` · `lanes.md` several tickets.
- **Several tickets:** read `lanes.md` first; each subagent then runs Steps 0-4.
- **Discipline:** re-read a step when you start it; never skip or merge steps. Each step ends with `Step N done: <few words>`; those lines are the gate.

## Variables

- `TICKET` (`01-foo`), `TICKET_FILE` (absolute), `BASE` (branch tickets land on), `TICKET_BRANCH` = `BASE-TICKET`. Ask the user if any is unclear.
- `ROOT=$(dirname "$(git rev-parse --path-format=absolute --git-common-dir)")` is the main checkout, even from inside a worktree. Re-derive it per command.
- Report gates honestly: quote real tool output, write "not run: <why>" for a tool this machine lacks, and never call a combined gate (`make validate`) passed unless it ran whole.

## 0. Setup

**Goal:** isolated worktree on `TICKET_BRANCH` with a working test and lint env.

- If `.worktrees/TICKET` exists, resume it. Otherwise:
  ```bash
  ROOT=$(dirname "$(git rev-parse --path-format=absolute --git-common-dir)")
  git -C "$ROOT" rev-parse --verify BASE                       # create BASE first if needed
  grep -qx '.worktrees/' "$ROOT/.git/info/exclude" || echo '.worktrees/' >> "$ROOT/.git/info/exclude"
  git -C "$ROOT" worktree add -b TICKET_BRANCH "$ROOT/.worktrees/TICKET" BASE
  ```
- OpenWolf repos: run `wolf-sync in` inside the worktree (`openwolf.md`).
- Install or locate the test and lint env once in `ROOT` and reuse it (`TEST_ENV` in `config.md`). Print the imported module's path to prove it is the worktree's code.
- From here, run every subagent, edit and tool call inside `$ROOT/.worktrees/TICKET`.

**Exit:** `Step 0 done: <few words>`

## 1. Execute

**Goal:** OpenCode implements the ticket and reports test and lint output.

- Dispatch with `/opencode-delegate --lane impl --cd <worktree> --idle-timeout IDLE_TIMEOUT`. Run `relay.mjs` itself as the Bash call with `run_in_background: true`; never wrap it in `nohup` or `&`.
- The brief names, as absolute paths under `$ROOT` (untracked and git-excluded files are not in the worktree): the ticket file and the repo's conventions skills.
- It tells OpenCode to read `KARPATHY` first and follow it, use `TDD` where seams are agreed, and apply the three `GUARDS`.
- Tests: exact test node ids, never a whole file; if it needs a broader check it stops and reports. No slow new tests, no churn in unrelated ones.
- Lint changed files only. Run tests and lint before reporting, and include the output.
- OpenWolf repos: add the brief lines from `openwolf.md`.
- After it reports, run the Windows hygiene checks (`recovery.md` C).

**Exit:** `Step 1 done: <few words>` (done reported with test and lint output, not yet trusted; hygiene clean)

## 2. Verify

**Goal:** every confirmed defect fixed; you have run the tests yourself.

- **A. Primary review.** `/mattpocock-skills:code-review` at medium effort, fixed point `BASE`, spec `TICKET_FILE`. `git add -N` new files first. Run both axes inline, no sub-agents: this runs inside a lane subagent, which cannot spawn them. Send OpenCode the exact findings; repeat until clean.
- **B. Three reviewers.** Read `reviewer-briefs.md`. Run `/opencode-delegate --lane <rev-1|rev-2|rev-3> --cd <worktree>` in parallel, each with its own `--out-dir`, the same brief, and no sight of the others' findings. Every brief carries the scope block verbatim; `rev-3`'s also carries the Guards add-on. Watch each `events.jsonl`. A reviewer that fails gets a spare lane (`config.md`).
- **Triage.** If reviewers disagree, check the claim yourself and record the verdict before sending anything. Send confirmed critical issues to the implementer. Re-dispatch a reviewer only for complex bugs; fix 1-3 simple ones yourself and rerun only tests and lint.
- Run the touched tests yourself and read the output.

**Exit:** `Step 2 done: <reviewers, findings fixed>`

## 3. Fallback (only if needed)

Timeout or degraded output: follow `recovery.md` A and B.

**Exit:** `Step 3 done: <recovered, or restarted on lane X>`

## 4. Guards re-check

- Triage the `## Guards` findings from Step 2B: check each against the code, fix the real ones, record rejected ones with a reason. Do not re-apply the guard checklists yourself.
- After the last fix, run the touched test files once and lint on changed files. A base check (new test fails on old code) runs only the new tests, once. Full gates run in Step 6.
- OpenWolf repos: record memory and run `wolf-sync out --dry-run` (`openwolf.md`).

**Exit:** `Step 4 done: <fixed N, rejected M, memory delta or why empty>`

## 5. Land

**Goal:** `BASE` contains the commits; worktree and branch are gone.

- Pre-land check: the `Step 0-4 done` lines all exist; if not, do the missing step.
- Show the user branch names, diff summary and proposed commit message(s); ask before committing, landing or removing anything. (Under lanes, the caller's "Audit passed, do Step 5" is the approval.)
- Commit in the worktree: one logical change per commit, `git add` specific paths, repo lint on staged files, never `--no-verify`. If hooks auto-fix and abort, review, re-stage the same paths, commit again. The repo's commit and attribution rules beat any default.
- Rebase, then fast-forward (nothing is checked out in the main checkout). On a rebase conflict, stop, report, keep the worktree.
  ```bash
  git -C "$ROOT/.worktrees/TICKET" rebase BASE
  git -C "$ROOT" fetch . TICKET_BRANCH:BASE
  ```
- OpenWolf repos: run `wolf-sync out` before removing any worktree and paste its output in the report (`openwolf.md`).
- Clean up from `$ROOT`, not inside the worktree. `-D` after the ancestor check, because `-d` compares against the checked-out branch, not `BASE`:
  ```bash
  cd "$ROOT"
  git worktree remove "$ROOT/.worktrees/TICKET"
  git merge-base --is-ancestor TICKET_BRANCH BASE && git branch -D TICKET_BRANCH
  ```
- PR instead of fast-forward only if the user asks and the remote is theirs: push `TICKET_BRANCH`, `gh pr create --base BASE --head TICKET_BRANCH`, keep the worktree until the PR is merged or closed, report the URL. Never on a public upstream (`origin` may be a fork). Otherwise never `git push` or `gh pr create`.

**Exit:** `Step 5 done: <SHA>`

## 6. Final (after the last ticket)

**Goal:** whole-branch bug sweep and the repo's full gates.

- Create the worktree `.worktrees/final_<name>` at `BASE`'s tip. `<start>` is `BASE`'s tip before the first ticket.
- Run the final review over `<start>..BASE` in that worktree: main reviewer, debate, then the main reviewer's final call (`reviewer-briefs.md`, Final review). Fix the agreed findings through OpenCode, check contested ones yourself, rerun the gates. Report design questions to your caller; reviewers never reach the user.
- Rebase onto the upstream main if any. Run the repo's full pull-request checklist (lint, format, tests for every touched module, docs checks); offer the full suite rather than running it. Grep docs and examples for each changed public symbol or default; list matches or record "no affected examples".
- If the repo uses PRs, draft the body to a file; never open it. Remove the final worktree once the user confirms. Stop: the user reviews, pushes and opens the PR.

**Exit:** `Step 6 done: <gates, PR draft path>`
