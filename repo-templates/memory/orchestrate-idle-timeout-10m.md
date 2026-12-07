---
name: orchestrate-idle-timeout-10m
description: OpenCode dispatches in workflow-{{REPO}} use --idle-timeout 10m exactly as the skill says; never change it on my own
metadata:
  node_type: memory
  type: feedback
---

Use `--idle-timeout 10m` on every OpenCode dispatch and resume, as `.claude/skills/workflow-{{REPO}}/SKILL.md` says (the user changed it from 7m to 10m on 2026-10-15). Do not carry over a different value from earlier notes or from how a previous ticket went. One exception, the user's call on 2026-10-22: the final review (Step 6, `FINAL_TIMEOUT` in `config.md`) uses 30m. Its reviewers run pytest and probe silently for more than 10 min, and on #3007 r5 the 10m watchdog cut off a run that then finished anyway.

**Why:** On ticket 04 (#3007) I passed 15m instead of the skill's value. OpenCode went silent after reading skill files, and the watchdog only fired after 15m, wasting time. The user introduced the idle timeout specifically for such stalls and expects the skill's value to be followed.

**How to apply:** If a ticket genuinely needs a different idle window, ask the user before changing it. When the skill and my own earlier notes disagree, the skill wins. Related: [[opencode-delegate-for-dispatch]].
