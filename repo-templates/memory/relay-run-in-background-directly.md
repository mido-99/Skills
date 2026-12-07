---
name: relay-run-in-background-directly
description: "Launch opencode/claude relay.mjs as the Bash call itself with run_in_background, never wrapped in nohup/&"
metadata:
  node_type: memory
  type: feedback
---

Run `node .../relay.mjs ...` directly as a Bash call with `run_in_background: true`. One background call per relay, including parallel tickets.

**Why:** On ticket 04 I wrapped it in `nohup ... &` inside a background call. The tool tracked the wrapper, which exited at once, so I got no completion notification and sat idle until the user asked. The opencode-delegate skill already says to use `run_in_background: true`; my own summary note about `nohup &` for parallel runs contradicted it.

**How to apply:** No `nohup`, no trailing `&`, no polling loops. Redirect output to a file with `>`, and rely on the completion notification. Related: [[opencode-delegate-for-dispatch]], [[orchestrate-idle-timeout-10m]].
