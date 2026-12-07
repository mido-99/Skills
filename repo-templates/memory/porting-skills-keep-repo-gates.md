---
name: porting-skills-keep-repo-gates
description: When porting skills from another repo, bring only general workflow steps; keep this repo's contribution-guide gates
metadata:
  node_type: memory
  type: feedback
---

Porting ramalama skills (2026-11-02): the user rejected a plan that copied orchestrate-ramalama's gates (DCO, ruff/mypy, `test/`, `make validate`).

**Why:** those come from containers/ramalama's CONTRIBUTING; {{REPO}}'s gates (pre-commit, `-n 5` pytest, notebooks, no trailers) must stay as today.

**How to apply:** edit our skills in place with the generic parts (wolf-sync, real-output audit, shallow-review rule); on any repo-technical conflict, ours wins.
