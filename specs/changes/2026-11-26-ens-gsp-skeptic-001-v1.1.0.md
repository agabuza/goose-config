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
| | | Round 1 F1 fix: `OD-...-014` renamed `prior_decision` to |
| | | `prior_resolution`, matching §5.8/FR-020. Round 1 F2 fix: |
| | | `OD-...-001`'s accepted call is not reversed; §0.4, §2.6 and |
| | | §5.7 each carry a pointer that `-019` narrows `-001`'s |
| | | blocking clause, `-019` itself now says it narrows `-001` as |
| | | well as `-007`, and `-001` and `-007` each carry the same |
| | | pointer so neither reads alone as live owner-command text. |
| | | Round 1 F3 fix: §5.11, §7, FR-023 |
| | | and FR-031 state that both FR-031 amendments merged on |
| | | 2026-11-22 (INDEP v1.0.8, SPECQ v1.0.4) and that the |
| | | interval left is the code's - `bin/gsp` does not yet name |
| | | `skeptic` in `INDEP_CHECKING_ROLES`. |
