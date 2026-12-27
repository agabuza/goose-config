| 1.3.16 | 2026-12-27 | Issue #364: on PR #347 the Skeptic spent three
| | | runs re-deriving a gate result the review round had already
| | | established, each ending on its own 1500s wall clock with no
| | | envelope - duplicated work the reviewer's own checklist already
| | | covers, and the one independent rung available for the role
| | | (§2.9). Three requirements: FR-045, `recipes/skeptic.yaml`'s
| | | instructions now state the role does not run `bash tests/run` or
| | | any other gate command and does not repeat the reviewer's
| | | mechanical checks; FR-046, the recipe gains an optional `gates`
| | | parameter in FR-015's own shape (ENS-GSP-GATES-001), and in code
| | | mode the `skeptic)` arm is a consumer of the one per-head reader
| | | that document's FR-039 already names for it - not a second path
| | | to a head's gate result - receiving the identical block its own
| | | call site's review or fix round already built, unchanged, never
| | | reading the cached gate log or calling `gates_ensure` itself;
| | | spec mode is untouched, since ENS-GSP-GATES-001 touches no
| | | spec-mode recipe. FR-047, the per-head record's and the
| | | `skeptic-unavailable` incident row's own detail text now names
| | | the wall clock specifically when `last_attempt_row`
| | | (ENS-GSP-CONT-001 FR-021) reads the last rung attempted as
| | | `timeout`-classed, distinct from the existing generic text used
| | | for every other ladder-exhaustion class and from the existing
| | | text for a rung that answered with an invalid envelope - reusing
| | | that document's own class vocabulary rather than building a
| | | second classifier. One risk block, one problem subsection
| | | (§2.9), one scope paragraph and one out-of-scope bullet, two
| | | citations added to the header (ENS-GSP-GATES-001,
| | | ENS-GSP-CONT-001 extended), and three §10 acceptance items
| | | (27-29). No decision record is added: both FR-046 and FR-047
| | | consume mechanisms two already-merged specifications built for
| | | exactly this consumer, rather than exercising a delegated call
| | | of this unit's own. History pointer brought even with this
| | | line.
