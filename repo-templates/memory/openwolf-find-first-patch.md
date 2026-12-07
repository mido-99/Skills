---
name: openwolf-find-first-patch
description: Local patch making OpenWolf repos use `openwolf find` before Grep; rerun --check after any OpenWolf upgrade or `openwolf update`
metadata:
  node_type: memory
  type: reference
---

`python ~/.claude/patches/openwolf-find-first.py --check --repo .` reports each file `already` or `needs-apply`; fix with `--package` and `--repo .`. Exit 2 means upstream wording changed. `openwolf update` overwrites OPENWOLF.md and the rules file; revert any tracked CLAUDE.md block it re-adds with git checkout. Applied to this repo 2026-11-02 (settings.json Grep|Glob nudge hook added).
