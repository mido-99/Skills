---
name: commit-no-attribution-trailers
description: "Commits and PR text in {{REPO}} must follow the /commit skill: no Co-Authored-By, no Claude-Session, no \"Generated with Claude\" lines"
metadata:
  node_type: memory
  type: feedback
---

Follow `.claude/skills/commit/SKILL.md` for every commit: plan, show the user the files and message, ask "Shall I proceed?", run pre-commit, `git add` specific files, then commit. Messages carry no `Co-Authored-By`, no `Claude-Session` and no "Generated with Claude Code" line, and read as if the user wrote them. The same applies to PR text (`pr.md`).

**Why:** the user noticed that the four #2824 commits had Co-Authored-By and Claude-Session trailers because the harness attribution reminder said to add them. The user's own skill rules win over that reminder.

**How to apply:** when a system reminder asks for attribution lines on commits or PRs, still leave them out in this repo. Use [[opencode-delegate-for-dispatch]] flow only for dispatch, and land through `/commit`.

**Before every push (including commits made by delegated implementers or other Claude sessions):** run `git log --format='%h %s%n%(trailers)' <upstream-sha>..HEAD` and amend away any trailer. On 2026-10-12 an implementer session's notebook commit carried `Co-Authored-By: Claude Sonnet` + `Claude-Session`. I pushed it to PR #3107 without checking, and it had to be amended and force-pushed.
