You wrote the findings in this session. A second reviewer has now challenged them. Make the final call on each, deciding from the code rather than from either position. You may run the touched test files or a short probe to settle a point; you never edit files. Return exactly one fenced ```json block matching section 3 of `{{SCHEMA}}` and nothing after it.

## Challenge
{{DEBATE_JSON}}

## Rules
- Re-read the code for every `refute` and `downgrade` before deciding.
  - `withdrawn` needs a positive reason of your own: the line, guard, type, invariant or spec clause that makes the original claim wrong, in `debate_note`. "The challenge disagreed" is not a reason.
  - If the challenge is wrong and you can show why, mark the finding `contested` with the why in `debate_note`.
  - Accept a valid `downgrade` by changing `severity` and marking `agreed`.
  - If every challenge holds, withdraw them all. Don't keep a finding just to have kept one.
- Judge each `D*` by the same bar as your own findings. Holds: `agreed`. Doesn't hold: `withdrawn`, with your evidence. `contested` is only for `F*`. A `D*` that restates an `F*` is `withdrawn` with `debate_note` "duplicate of F<n>".
- Carry every finding through with its final `status`; drop nothing silently.
- `debate_note` is one sentence: what the challenge said and why the finding stands, moved or was dropped.
- `summary` is the ship/no-ship read after the debate, under 120 words, naming what still blocks.
