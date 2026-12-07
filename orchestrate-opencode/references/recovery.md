# Recovery (Step 3)

Applies at any point in Steps 1-2. Signs of degradation: repeated hallucinated fixes, worse output after several rounds, breaking existing code, a loop that does not converge, or relay `status: "timeout"`.

## A. Timeout: check whether it finished anyway

The watchdog stops only the client; the OpenCode background service keeps running the session, so a long run often completes.

1. From the run's `--cd` directory, run `opencode session export <sessionId>` (id from `result.json`).
2. If the last message is `idle` with `outcome: "succeeded"`, save the text of the last assistant message as `final-recovered.txt` and use it as the report. Do not re-run.
3. Stop every session you recovered or abandoned: a leftover session keeps running commands such as tests. If it will not stop, restart `opencode serve`.

## B. Real degradation: restart with clean context

1. Inspect the worktree. Write a compact summary: current state, changes done, open findings, original requirements.
2. End the session and start a fresh one on the same lane, seeded with the summary.
3. If that degrades too, switch to the next lane in its row (`config.md`).

## C. After any OpenCode run (Windows hygiene)

- Grep changed files for mojibake (`â€`): OpenCode has rewritten untouched non-ASCII comments (em dashes) while editing the same file. Check the diff for lines outside the intended change.
- Normalize CRLF on touched files before committing (`sed -i 's/\r$//' <files>`); a CRLF file makes exact-match edits fail and draws git warnings.
