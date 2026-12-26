| 1.0.9 | 2026-12-26 | FR-029 added: §5.4 step 2's clause classifier |
| | | gains a third exclusion — a labelled blocker naming a unit other |
| | | than every labelled authorisation's in the same Status block is |
| | | reclassified out of scope, so it no longer reaches step 4's |
| | | `contradictory` row (issue #253, `OD-GSP-FREEZE-001-011`). The |
| | | exclusion only fires where an authorisation in the block is |
| | | itself labelled, so none of FR-004's twenty-one existing fixtures |
| | | changes verdict. Takes the Skeptic's SLIMMER (ask 5035db03d931): |
| | | the companion `gsp build-pr` multi-spec-id change is left out of |
| | | this amendment and named as ENS-GSP-CORPUS-001's to make, since |
| | | §0.2 already limits this document's scope to the two mechanical |
| | | checks that change does not touch. |
