---
name: stop-opencode-session
description: Killing relay/opencode processes does not stop an OpenCode run; use the patched relay's --stop
metadata:
  node_type: memory
  type: reference
---

The session lives in the shared `opencode serve`. Stop it with `node <opencode-delegate>/scripts/relay.mjs --stop <out-dir | ses_id>` (the patched relay from D:/code/rf-detr has `--stop`; a stock copy may not; if `session.txt` is missing take the `ses_...` id from `events.jsonl`). Verify `events.jsonl` stops growing. Never kill the OpenCode service while another lane runs.
