# Final review JSON

Each stage returns its document as the only fenced ```json block in its final message. The orchestrating agent saves it as `main.json`, `debate.json` or `final.json` and passes it to the next stage.

## 1. `final-review.findings.v1`

```json
{
  "schema": "final-review.findings.v1",
  "head": "<head sha reviewed>",
  "verdict": "approve | needs-attention",
  "summary": "one-paragraph ship/no-ship read",
  "findings": [
    {
      "id": "F1",
      "file": "src/foo.py",
      "line_start": 42,
      "line_end": 48,
      "severity": "blocking | non-blocking",
      "axis": "correctness | security | spec | standards | tests | docs",
      "claim": "what is wrong, one sentence",
      "evidence": "why: the code path, the quoted line, the spec line",
      "recommendation": "concrete change",
      "confidence": 0.0
    }
  ]
}
```

- `id` is `F<n>` for the main reviewer and `D<n>` for findings the debate reviewer adds.
- `line_start` and `line_end` are lines on the new side of the diff. If the problem is outside the diff, anchor the nearest changed line and say so in `evidence`.
- `severity`: blocking means it ships a defect, a security or data exposure, a spec violation, a migration hazard or a failing check. Everything else is non-blocking.
- `confidence` is 0 to 1. The orchestrating agent drops findings under 0.5 before the debate.

## 2. `final-review.debate.v1`

```json
{
  "schema": "final-review.debate.v1",
  "head": "<same sha>",
  "verdicts": [
    { "id": "F1", "verdict": "confirm | refute | downgrade", "reason": "one sentence", "evidence": "file:line or quoted code" }
  ],
  "new_findings": [ /* same shape as findings[], ids D1, D2, ... */ ]
}
```

- Every `F*` id gets exactly one verdict. A missing id counts as `confirm` with reason "no objection".
- `downgrade` means the defect is real but severity or confidence was overstated.
- `refute` must carry evidence. A bare "I disagree" is recorded but weighted as `downgrade`.
- `new_findings` is a gap sweep, not a second review: blocking only, with a named trigger, 0.5 confidence or more. Zero is the expected outcome.

## 3. `final-review.final.v1`

```json
{
  "schema": "final-review.final.v1",
  "head": "<same sha>",
  "summary": "final ship/no-ship read after debate",
  "findings": [
    {
      "id": "F1",
      "status": "agreed | contested | withdrawn",
      "severity": "blocking | non-blocking",
      "file": "...", "line_start": 0, "line_end": 0,
      "claim": "...", "evidence": "...", "recommendation": "...",
      "debate_note": "one sentence: what the challenge said and why the finding was kept, dropped or changed"
    }
  ]
}
```

- `agreed`: both reviewers stand behind it. The orchestrating agent fixes it.
- `contested`: the debate refuted it and the main reviewer holds, with evidence. The orchestrating agent checks it against the code before fixing.
- `withdrawn`: the main reviewer accepts the refutation. Not fixed; kept in `final.json`.
- `D*` findings end only as `agreed` or `withdrawn`, never `contested`. A `D*` that duplicates an `F*` is `withdrawn` with `debate_note` "duplicate of F<n>".
