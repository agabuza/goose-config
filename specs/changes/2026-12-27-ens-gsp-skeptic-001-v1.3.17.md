| 1.3.17 | 2026-12-27 | Round 1 of #387: F1 - FR-046's `gates` |
| | | parameter was "identical in shape and default" to |
| | | ENS-GSP-GATES-001 FR-015's, but FR-015's default ends |
| | | "establish it yourself", handing the role the exact order |
| | | FR-045 forbids on every path that falls back to it (spec |
| | | mode, the FR-022 resume invocation, a dead `gates_ensure`). |
| | | FR-046 now carries its own default, stating the review round |
| | | is the evidence and naming no gate to run; §5.3 and §10 item |
| | | 28 restated to match. F2 - FR-046's normative sentence told |
| | | the `skeptic)` arm to call the per-head reader and, in the |
| | | same sentence, forbade calling it, while its own acceptance |
| | | required `gates_ensure`'s caller count unchanged; reworded so |
| | | the arm is handed the result, never a caller of its own, and |
| | | the FR-046 table row restated to match. F3 - FR-047 read |
| | | `last_attempt_row` against "the same `$pr`/round pair", but |
| | | `$pr` is unbound under `set -u` in ask mode; corrected to the |
| | | correlation pair, read as `$GSP_CORR_PR`/`$GSP_CORR_ROUND` |
| | | and never as `$pr`; its acceptance gains an ask-mode fixture. |
| | | F4 - FR-047's ladder-exhaustion class list named `local`, |
| | | which never reaches that branch, and omitted `empty`; |
| | | corrected to the class set `last_attempt_row` actually |
| | | reports. F5 - §7's risk block restated §2.9's incident count |
| | | and FR-045's sentence a third time; now points back to §2.9 |
| | | and to FR-045/FR-046 instead of repeating them. F6 - §5.12 |
| | | gains the bullet this amendment's own never was missing: the |
| | | role never runs the gate. F7 - FR-046 now states the `gates=` |
| | | key is passed on the model call in code mode only, so |
| | | `tests/skeptic`'s exact spec-mode argv key list stays |
| | | unchanged. F8 - bookkeeping sweep, this row. F9 - owner |
| | | question on whether ask mode should get the `gates` parameter |
| | | at all: the default already taken stands - code mode only |
| | | carries a real value, with spec mode, ask mode and the resume |
| | | invocation all carrying the recipe's own default - pending |
| | | the owner's own answer. No recipe, mode bit or decision |
| | | record changed, so `specs/state/` is owed no regeneration. |
| | | History pointer brought even with this line. |
