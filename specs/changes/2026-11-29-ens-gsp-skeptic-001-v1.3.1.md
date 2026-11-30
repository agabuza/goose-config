| 1.3.1 | 2026-11-29 | Second amendment for issue #215 (owner, |
| | | 2026-11-29), evidenced by #212, #213 and #214, on the same PR |
| | | as v1.3.0's #216 amendment: FR-033 names `skeptic` at the |
| | | `response.json_schema` strip for `claude-acp`, explicitly |
| | | beside `_verdict_schema_recipe`'s own four recipes rather than |
| | | inside that list, so a Claude rung in the walk can answer; the |
| | | shape is stated once, in `recipes/skeptic.yaml`'s own prompt as |
| | | one fenced `json` block, read by `extract_candidate`'s existing |
| | | fenced-block branch; FR-033's and FR-043's ask-mode walk notes |
| | | name the ask id, never `$pr`, under `set -u`; FR-043 states that |
| | | `skeptic_ask_gate` hashes the brief after `@file` expansion, the |
| | | same content `gsp skeptic --ask` hashes, so `define`, `specnew`, |
| | | `specpr`, `feature` and `impl` file one ask id per brief; and an |
| | | `implicit-unavailable` head answers again on a later |
| | | `gsp skeptic <pr>` call with no `GSP_FORCE`, once a rung is |
| | | available. `OD-GSP-SKEPTIC-001-033`, `status: accepted`, |
| | | `decided_by: owner (by merge of this PR)` per H-07. |
| | | `gsp-freeze`'s `status_block` first-paragraph rule (issue #215's |
| | | related note) is out of scope, owned by ENS-GSP-FREEZE-001. |
