---
name: plan-mode-agree-before-exit
description: "In plan mode, discuss and agree with the user before calling ExitPlanMode; don't treat a finished draft as ready"
metadata:
  node_type: memory
  type: feedback
---

Do not call ExitPlanMode right after writing a plan draft. Present the draft and open questions in chat, and wait for the user to agree.

**Why:** On 2026-10-16 I exited plan mode twice without agreement. The user said "why do you exit plan? we should agree first".

**How to apply:** Plan mode's built-in "end with ExitPlanMode" does not override this. Stay in plan mode and ask in text. Call ExitPlanMode only after the user says the plan is OK. Related: [[phase-scope-discipline]].
