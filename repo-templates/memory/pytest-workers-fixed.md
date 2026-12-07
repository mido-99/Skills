---
name: pytest-workers-fixed
description: "pytest runs use the workflow skill's fixed worker count, never `-n auto`; never override it in dispatch prompts"
metadata:
  node_type: memory
  type: feedback
---

Run pytest with the fixed worker count in the `PYTEST` rule of `workflow-{{REPO}}` (drop by one if the PC still lags), and never with `-n auto`, which starts one worker per thread. Do not put `-n auto` in orchestrate dispatch prompts: that overrides the skill. Together with reviewers running full suites, that lagged the user's PC.

**Why:** the user saw their PC lag while tests from several sources ran in parallel.

**How to apply:** dispatch prompts say only "tests per the skill's PYTEST". Per ticket, run only the touched test files once; run the full PR test set only after the last ticket. Related: [[orchestrate-idle-timeout-10m]].
