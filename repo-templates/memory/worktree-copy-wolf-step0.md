---
name: worktree-copy-wolf-step0
description: workflow-{{REPO}} Step 0/4/5.3 use ~/.claude/scripts/wolf-sync.mjs (in / out --dry-run / out) instead of manual .wolf copies
metadata:
  node_type: memory
  type: feedback
---

Worktree agents get OpenWolf memory through `node "$(cygpath -m ~/.claude/scripts/wolf-sync.mjs)" in` (Step 0, inside the worktree), report `out --dry-run` in Step 4, and `out` merges new cerebrum bullets and buglog entries into root `.wolf/` in Step 5.3. Ported from the ramalama skills 2026-11-02.

**Why:** `.wolf/` is git-excluded, so `git worktree add` never copies it. Never un-exclude `.wolf` (its churn would leak into upstream PRs).

**How to apply:** follow the skill; the orchestrator rejects reports with no delta or stated reason. See [[orchestrate-idle-timeout-10m]], [[porting-skills-keep-repo-gates]].
