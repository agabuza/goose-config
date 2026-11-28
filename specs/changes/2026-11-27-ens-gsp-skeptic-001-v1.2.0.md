| 1.2.0 | 2026-11-27 | Ask mode (owner request, 2026-11-25): a third |
| | | Skeptic point that challenges the owner's brief BEFORE any |
| | | drafting, as the mandatory first step of `define`, `specnew`, |
| | | `specpr`, `feature`, `impl` with a bare brief and |
| | | `build`/`build-pr` without an ask record — §5.13, FR-037 to |
| | | FR-044, eight records `-024` to `-031`, one risk block, and |
| | | the §1 order ask → spec PR → implementation PR. Review depth |
| | | is exactly five areas and no deeper; the two PR points of |
| | | §5.9 are unchanged. ENS-GSP-SKILL-001 §0.7/§4.14 are |
| | | reconciled in the same PR (FR-038) and a third follow-up |
| | | specpr is ordered against ENS-GSP-PROV-001 (FR-031). Lands on |
| | | top of main's v1.1.0 (#199): the owner's no-wait request, |
| | | which this unit's ask-mode stop also follows — `SLIMMER` and |
| | | `RECONSIDER` exit 0 and move on, never an exit-7 wait. |
| | | Owner's "go slimmer" answer, 2026-11-28, to the Skeptic's own |
| | | verdict on this PR's head (f2a3101, run 2): `build`/`build-pr` |
| | | dropped from ask mode's call sites, five arms run it and |
| | | seven never do — `OD-...-024` narrowed, `status: accepted`, |
| | | `decided_by: owner (by merge of PR #192)` per H-07. The ask |
| | | record's `lineage` and `brief_source` fields, kept only to |
| | | serve the retired `build`/`build-pr` lookup, are removed from |
| | | FR-041. No backfill command is added: no build is ever gated |
| | | on a missing ask under the narrowed table. |
