| 1.1.0 | 2026-11-26 | Owner request 2026-11-26: no `gsp` workflow |
| | | step waits on an owner command. §5.7 extended from `PROCEED` |
| | | to every verdict: `unavailable` retries once on the named |
| | | fallback rung, then resolves `implicit-unavailable` |
| | | (FR-033); a code-mode `SLIMMER` runs one automatic `gsp fix` |
| | | round on the named alternative, or `auto-proceed` on the |
| | | acceptance-criterion exception (FR-034); a spec-mode |
| | | `SLIMMER` is resolved by the owner's merge of the spec PR |
| | | with the verdict already posted, never blocking `build`/ |
| | | `build-pr` (FR-035); `RECONSIDER` parks the PR (draft, |
| | | label, comment) and the lane exits 0 and moves on (FR-036). |
| | | `gsp decide <pr> --skeptic` stays an optional override, |
| | | never required. Reverses `OD-GSP-SKEPTIC-001-007`'s |
| | | blocking clause (new `OD-...-019`, owner); adds `OD-...-020` |
| | | to `-023` (drafter, delegated). §§5.8-5.10, §7-§10 updated |
| | | to match; §2.7 cites #168/#193/#196/#191/#192 as evidence. |
