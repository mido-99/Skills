---
name: parallel-independent-reviews
description: "For plan reviews via OpenCode, run several models independently with the same brief; never feed one reviewer's findings to another"
metadata:
  node_type: memory
  type: feedback
---

When the user asks for extra reviewers on a plan (e.g. "step 5 preview", "GLM-5.3-Flash", "ds"), dispatch each as an **independent** read-only review with the identical brief, in parallel, then synthesise consensus myself.

**Why:** The user killed a "debate" run that passed deepseek's findings to GLM. They said "I want it independent reviewer same like ds" and "2 is sure better than 1".

**How to apply:** Model ids are `opencode-go/step-5-preview-free` (slow, about 30 min, thorough), `opencode-go/glm-5.3-flash` and `opencode-go/deepseek-v4.1-flash`. Use separate `--out-dir` per run. Report the overlap and the unique findings. See [[opencode-delegate-for-dispatch]].
