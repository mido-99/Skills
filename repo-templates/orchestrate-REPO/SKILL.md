---
name: orchestrate-{{REPO}}
description: Run a set of agreed {{REPO}} tickets for me from this one chat. You dispatch a Sonnet subagent per ticket chain that runs /workflow-{{REPO}}, audit each report, have it land, then send the next ticket. Use when the user says "orchestrate the tickets", "run tickets 1-4", "dispatch ticket 1", "run issue N's tickets", or hands over a tickets folder, even if they do not name the skill.
---

<!-- TEMPLATE: fill every {{PLACEHOLDER}} from the repo's CONTRIBUTING / PR template / CI (see new-project.md Step 1 for the list); change no other line. Delete this banner when done. -->

# Orchestrate tickets ({{REPO}})

You stay the single chat; subagents do the shell work. Each runs `/workflow-{{REPO}}` (read it once so you can audit against it). Never `git push`, `gh`, or post.

`ROOT=$(dirname "$(git rev-parse --path-format=absolute --git-common-dir)")`. Input, in order: (1) an argument, an issue number or a tickets folder `$ROOT/sandbox/issue-N/**/issues/`; if the issue has several ticket folders, take the newest one with unlanded tickets and say which in your first message. (2) No argument: read the `## 🎫 Tickets ready` block of `$ROOT/.wolf/STATUS.md` (written by `/debate-plan`): one `ready` line, use it and say so; several, ask which; none, ask for the issue. As tickets land, update that line's `state` (`running`, `done (01, 02)`); remove the line once Step 5 below is finished.

## 1. Plan the lanes
Read the tickets and their blocked-by edges. Independent tickets get one subagent each, in parallel; a blocking chain shares one subagent, in order. Decide this from the graph at run time, and fix `ISSUE`, `PR_BRANCH` and each `TICKET_FILE` (absolute path) from the folder or ask if unclear.

## 2. Dispatch
`Agent` with `subagent_type: general-purpose`, `model: sonnet`, `run_in_background: true`. Prompt: "Load the skill `workflow-{{REPO}}` and run it for ticket N. TICKET=…, ISSUE=…, PR_BRANCH=…, TICKET_FILE=…. Stop after Step 4 and report." If its Skill tool is missing, tell it to Read the SKILL.md. A subagent's stop notice that says it is "waiting on background work" is interim; its final report arrives later.

## 3. Audit
From the report check: a `Step N done` line for 0-4 (3 only if needed), all three reviewer lanes run (`rev-1`, `rev-2`, `rev-3`; `rev-spare-1` then `rev-spare-2` only as spares, with the reason), the `rev-3` `## Guards` section present with all three guards named, disagreements checked and verdicts recorded, the gates (`GATES` in `/workflow-{{REPO}}`) and tests rerun after any fix with **their real output shown**, the `wolf-sync out --dry-run` delta pasted verbatim with its cerebrum/buglog entries (an empty delta needs a stated reason; if the report mentions a failed command, test or build, an empty buglog is rejected: send it back to log it), and a diff stat that matches the ticket. Spot-check `git diff --stat` in the worktree. Anything missing goes back to the subagent. Ask the user only for a decision that is theirs.

## 4. Land and continue
`SendMessage` the subagent: "Audit passed, do Step 5 locally." Verify `git log --oneline` of `PR_BRANCH` and `git worktree list`. Its Step 5.3 report shows what `wolf-sync out` merged into `$ROOT/.wolf/`: read the "orchestrator review" lines and dedupe near-duplicates per `openwolf-merge`. Discarded tickets run Step 5.3 too. Then `SendMessage` the same subagent the next ticket in its chain ("Run `/workflow-{{REPO}}` for ticket N+1, same rules") so it keeps its context.

## 5. Finish
When all tickets have landed, tell a subagent to do Step 6 (the final review over the whole branch, final gates and `pr.md`). Read its triage of `scratch/issue-ISSUE/review/final.json` and settle any design question it reports; you are the only one who takes those to the user. Then stop: the user reviews, pushes and opens the PR.

Report one line per ticket (ticket, SHA, time, cost if known, notable findings) and the final paths.
