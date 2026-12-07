---
name: orchestrate-land-after-audit
description: /orchestrate-{{REPO}} runs in the main chat; a Sonnet subagent runs workflow-{{REPO}} Steps 0-4 per ticket; if my audit passes I send it on to land without asking the user
metadata:
  type: feedback
---

`/orchestrate-{{REPO}}` is the main-session skill: I dispatch a built-in Sonnet subagent per ticket chain (`/workflow-{{REPO}}`), it stops after Step 4 and reports each `Step N done` line, I audit against the workflow's steps, then `SendMessage` it to do Step 5 (commit, fast-forward, `.wolf` merge, clean-up) without asking the user. A dropped step goes back to the subagent. Next ticket in a chain goes to the same subagent; fresh subagent at about 30-40% of its context. Still never push, `gh`, or post ([[never-post-without-permission]]).

**Why:** the user wants to stay in one chat and trusts my audit of the report as the guarantee of workflow preservation (2026-10-20). Two smoke runs (built-in subagent vs `/claude-delegate` child) both passed; the user chose the built-in subagent because the delegate child has no Skill/Agent tools and cannot commit.

**How to apply:** only for local landing; commits follow [[commit-no-attribution-trailers]]. Step-level rules live in `workflow-{{REPO}}` (see [[orchestrate-idle-timeout-10m]], [[worktree-copy-wolf-step0]]).
