| 1.3.15 | 2026-12-26 | FR-031, issue #376: `tests/skeptic`'s |
| | | `skbase()` chose a candidate base only when it was a literal |
| | | ancestor of HEAD (`git for-each-ref --merged HEAD`), so the |
| | | default branch dropped out of the candidates the moment it |
| | | gained a commit past the fork point, and its exclusion of the |
| | | branch's own remote ref was disabled on a detached HEAD, both |
| | | letting a stale or wrong base through and failing FR-031's own |
| | | acceptance (and FR-043's "no new `GSP_*` name" check, which |
| | | reads the same base) in a review worktree while the hosted gate |
| | | passed on the same head - one PR blocked for four review rounds |
| | | by this. FR-031 now states the base is the branch's merge base |
| | | with the default branch, found as such whether or not the |
| | | default branch has advanced since the fork and whether or not |
| | | HEAD is detached, with the branch's own remote ref never chosen |
| | | either way; the two overrides FR-031 already ordered ahead of |
| | | the search are unchanged. No existing assertion is weakened or |
| | | removed - the change is to how the base is found, never to what |
| | | is checked against it, and the implementing PR owes only that |
| | | one shared resolution. History pointer brought even with this |
| | | line. |
