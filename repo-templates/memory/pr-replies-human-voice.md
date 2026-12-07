---
name: pr-replies-human-voice
description: GitHub review replies must sound like the user, not templated AI; answer each inline thread in its own thread
metadata:
  type: feedback
---

Draft PR review replies in a casual human voice: no bold "**N. Title:** fixed in X" templates, no repro detail the reviewer already has, no stiff lines like "No good reason." Answer each inline comment in its own thread (one full answer, one-liners like "Renamed in <sha>." for repeats), and keep the top-level comment for the numbered review items.

**Why:** on PR #3174 (2026-10-22) the user called the drafted replies "horrible very robotic" and asked for /humanizer; they wrote the private-names reply themselves ("AI stuff.. I reviewed it all but don't remember this one").

**How to apply:** run the humanizer patterns on any reply draft before showing it. Related: [[never-post-without-permission]], [[github-sha-no-backticks]].
