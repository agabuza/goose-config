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
| | | which this unit's ask-mode stop also follows — `RECONSIDER` |
| | | exits 0 and moves on, never an exit-7 wait. |
| | | Owner's "go slimmer" answer, 2026-11-28, to the Skeptic's own |
| | | verdict on this PR's head (f2a3101, run 2): `build`/`build-pr` |
| | | dropped from ask mode's call sites, five arms run it and |
| | | eight never do — `OD-...-024` narrowed, `status: accepted`, |
| | | `decided_by: owner (by merge of PR #192)` per H-07. The ask |
| | | record's `lineage` and `brief_source` fields, kept only to |
| | | serve the retired `build`/`build-pr` lookup, are removed from |
| | | FR-041. No backfill command is added: no build is ever gated |
| | | on a missing ask under the narrowed table. Narrowed again the |
| | | same day, by the owner's own written instruction (R1-R4, |
| | | `OD-...-026`, `status: accepted`, `decided_by: owner`): a |
| | | `SLIMMER` ask no longer stops the arm. Its surviving points |
| | | pass into the arm's drafting call as one advisory `ask_points` |
| | | input — binding owner preferences in the brief win over any |
| | | point, and the writer's own output disposes of each one, |
| | | `taken` or `not taken: <reason>` — visible in the PR's ask |
| | | block (FR-041's hand-off table gains that row). Only |
| | | `RECONSIDER` still stops the arm at exit 0 before any |
| | | drafting; `gsp decide --ask <id> --skeptic proceed` now exists |
| | | for `RECONSIDER` only and refuses against a `PROCEED` or |
| | | `SLIMMER` record. §5.13, FR-040 to FR-042, FR-044 and §10 |
| | | items 22-23 are rewritten to R1-R4; the five areas, the five |
| | | call sites, the two PR points and `PROCEED` are unchanged. |
| | | Round 13 (F1): item 24 had missed the R1-R4 rewrite and still |
| | | said one owner question per record; reworded to match FR-042 |
| | | — the two PR points pose one each on a non-`PROCEED` verdict, |
| | | the ask poses one only on `RECONSIDER`. `OD-...-028` and |
| | | `OD-...-031` corrected to match: no fixture or lineage case |
| | | describes a `SLIMMER` ask as stopping the arm or skipping its |
| | | drafting call. |
