# Multiple tickets (lanes)

You stay the single chat; subagents do the shell work. Each runs Steps 0-4 of `SKILL.md` for its ticket (give it the absolute path to read if it has no Skill tool).

## 1. Plan the lanes

- Read the tickets and their blocked-by edges. Independent tickets get one subagent each, in parallel; a blocking chain shares one subagent, in order.
- Fix `BASE` and each `TICKET_FILE` (absolute) from the folder, or ask if unclear.
- If the repo keeps a "tickets ready" line in `.wolf/STATUS.md`, use it as the input and update its state as tickets land (`running`, `done (01, 02)`); remove it when finished.

## 2. Dispatch

- `Agent`, `subagent_type: general-purpose`, `model: sonnet`, `run_in_background: true`.
- Prompt: "Run orchestrate-opencode Steps 0-4 for ticket N. TICKET=…, TICKET_FILE=… (absolute), BASE=…. Stop after Step 4 and report."
- A stop notice saying it is "waiting on background work" is interim; the final report arrives later.

## 3. Audit

The report must have:

- a `Step N done` line for 0-4 (3 only if needed);
- all three reviewer lanes (`rev-1`, `rev-2`, `rev-3`) run, or the spare named with the reason, and the `rev-3` `## Guards` section present;
- disagreements checked and verdicts recorded;
- tests and lint rerun after any fix, with real output quoted and any tool that could not run listed as "not run: <why>";
- OpenWolf repos: the `wolf-sync out --dry-run` delta pasted verbatim, or a stated reason it is empty. Reject a report with neither, and reject an empty buglog when the report mentions a failed command, test or build;
- a diff stat that matches the ticket (spot-check `git diff --stat` in the worktree).

Gaps go back to the subagent. Ask the user only for a decision that is theirs.

## 4. Land and continue

- `SendMessage` the subagent "Audit passed, do Step 5" (this is the approval Step 5 needs). Verify `git log --oneline` of `BASE` and `git worktree list`.
- Send the next ticket in its chain to the same subagent to keep its context.

## 5. Finish

When all tickets have landed, have a subagent run Step 6 (final review and gates). Read its `final.json` triage and settle any design question it reports; you are the only one who takes those to the user. Report one line per ticket: ticket, SHA, time, cost if known, notable findings.

## Inside a subagent

- If its turn would otherwise end while OpenCode runs, `Monitor` until `result.json` exists.
- A `/claude-delegate` child has no Skill, Agent or task tools and cannot commit: it reads each referenced `SKILL.md` instead.
