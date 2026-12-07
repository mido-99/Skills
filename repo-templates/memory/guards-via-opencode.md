---
name: guards-via-opencode
description: Per-ticket review = lanes rev-1/rev-2/rev-3 (guards in rev-3), spares rev-spare-1 then rev-spare-2; the final pass is a three-stage debate (main, challenger, final call) in the pr worktree
metadata:
  node_type: memory
  type: feedback
---

Per ticket, Step 2B runs three read-only reviewer lanes in parallel with one brief: `rev-1`, `rev-2`, `rev-3` (models live in the global delegate lanes, `config.md` of `orchestrate-opencode`; Hy4 replaced MiMo as a per-ticket reviewer, user 2026-11-29). Spares, only when one fails: `rev-spare-1` (the implementer's model, so a fresh session), then `rev-spare-2`, which drifts off the diff (user, 2026-10-24: 10-15k visible tokens per step, temp-dir probes). The clean-code, docs and test guards go in the `rev-3` brief, with `rev-1` as the fallback. The Sonnet child only triages the findings.

After the last ticket, Step 6 runs the final review in `pr_ISSUE` (`review-main` finds and makes the final call, `review-debate` tries to refute) over the whole branch diff against the plan; reviewers may run the touched tests. It replaced the MiniMax + MiMo bug collectors on 2026-12-02; on 2026-12-03 it moved off `debate-review --local`, whose throwaway clone hid the OpenCode sessions from this repo and whose reviewers could not run tests. The `/debate-plan` panel is separate and runs with `--variant high`.

**Why:** the user saw that a slow per-ticket reviewer (~15 min, verifies everything itself) was each lane's bottleneck (2026-10-21). Depth pays off more as one final pass, which also catches bugs between tickets. Guards went to OpenCode earlier (2026-10-20) to cut Sonnet cost.

**How to apply:** encoded in `workflow-{{REPO}}` Steps 2B, 4 and 6, and in the `orchestrate-{{REPO}}` audit. Judge a reviewer by unique findings, not speed: the user keeps a slow reviewer that finds something the others miss (a slow spare once found the only unique check on a ticket, so it stays).
