# Config

Everything you might change lives here or in the global delegate lanes. `SKILL.md` and the other references name roles and lanes, never a model or a path.

Models live in the global delegate lanes (`~/.config/delegate-skills/config.json`, edited with `/delegate-setup`). A lane is a name, an implementer and a model, and a lane marked read-only runs read-only. Change a model by editing its lane, not the skill.

## Lanes by role

Pass a lane to the relay as `--lane <name>`. When a lane fails, use the next one in its row.

| Role | Lanes, in order | Notes |
|---|---|---|
| Implementer | `impl` → `impl-fb` → `impl-spare` | |
| Reviewers (three, parallel, read-only) | `rev-1`, `rev-2`, `rev-3` | `rev-3` also runs the Guards add-on; if it fails, run the add-on alone on `rev-1`. `rev-3`'s model needs the workspace setting "allow paid endpoints that train on request data", else `provider.invalid-request`; only the user can change it. |
| Reviewer spares | `rev-spare-1` → `rev-spare-2` | `rev-spare-1` is the implementer's model, so start a fresh session, never `--resume`. `rev-spare-2` drifts off the diff (see `lessons.md`). |
| Final review (Step 6) | `review-main` (main and final call), `review-debate` (debate) | Run through `/opencode-delegate`, one after another (`reviewer-briefs.md`). `review-debate` has no `--variant`: that model has no route with one. |
| Final fallback | `final-fb` | Runs the main prompt through `/claude-delegate` when `review-main` fails. |
| Plan panel (four, parallel, read-only, one persona each) | `panel-codebase`, `panel-critic`, `panel-zoom-out`, `panel-readiness` | Persona per lane is in `plan-panel-roles.md`. `panel-zoom-out` needs the workspace setting "allow paid endpoints that train on request data" (only the user can change it). `panel-critic` has no `--variant high`: that model has no route with one. `panel-readiness` reads the least code; its model once wrote to a database during a "read-only" run, so check `git status` after. |
| Plan panel spares | `panel-spare-1` → `panel-spare-2` | A spare takes over the failed slot's persona and brief, not a new one. |

Before a run, `node "$HOME/.agents/skills/delegate-setup/scripts/config.mjs" load` must list every lane above. If one is missing, tell the user and use the next lane in its row. If a relay reports an unknown model, the id was renamed: tell the user to update that lane.

## Timeouts

- `IDLE_TIMEOUT`: `10m` on every run except Step 6.
- `FINAL_TIMEOUT`: `30m` per stage in Step 6, as a total `--timeout`. A reviewer there runs tests silently for longer than 10 minutes.

## TEST_ENV

- Fixed worker count below the core count, never `-n auto`.
- `OMP_NUM_THREADS=1 MKL_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1`, and `PYTHONUTF8=1` on Windows.
- A non-project parallel plugin goes in the shared env and runs with `--no-sync`.
- If the venv is an editable install of `ROOT`, `import pkg` resolves to the main checkout even inside a worktree: run `python -m pytest|ruff|mypy` from the worktree (`-m` puts the cwd first), never the bare command.

## Skill paths

Expand `~` to an absolute path in every brief. The first two sit in versioned plugin caches: update them when a plugin is bumped.

- `KARPATHY`: `~/.claude/plugins/cache/karpathy-skills/andrej-karpathy-skills/1.0.0/skills/karpathy-guidelines/SKILL.md`
- `TDD`: `~/.claude/plugins/cache/claude-plugins-official/mattpocock-skills/1.3.1/skills/engineering/tdd/SKILL.md`
- `GUARDS`: `~/.claude/skills/clean-code-guard/SKILL.md`, `~/.claude/skills/docs-guard/SKILL.md`, `~/.claude/skills/test-guard/SKILL.md`
