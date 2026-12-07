---
name: answer-howto-dont-run
description: "When the user asks \"how do I do X\" / \"should I pull first\", answer with steps only; never run the commands (not even read-only git fetch)"
metadata:
  node_type: memory
  type: feedback
---

When the user asks how to do something (git sync, PR steps, etc.), give the steps and let them run them. Do not run any of it yourself, not even read-only commands like `git fetch`.

**Why:** 2026-10-24, the user asked "how to do clean PR... I should first pull to sync with origin right" and I ran `git fetch upstream/origin` to check. They were angry: they wanted hands-on experience doing it themselves.

**How to apply:** a "how do I" question is a request to learn, not to act. If state matters to the answer, tell them which command shows it instead of running it, or ask first.
