id: OD-GSP-HARD-001-003
title: Do FR-005's wall-clock defaults rise to match issue #186's measurements?
status: accepted
decided_by: owner (by merge of PR #331)
date: 2026-12-23
scope: ENS-GSP-HARD-001 FR-005
supersedes: OD-GSP-HARD-001-001 (spec-author and pr-fix values only)
enforced_by: tests/run (FR-005's resolution case)
revisit_when: telemetry shows a p90 above 80 percent of a default
---
**The question.** Issue #186 measured p90 `goose run` wall-clock
lengths against FR-005's then-current defaults: about 56 minutes for
pr-fix (default 2400s) and 41 minutes for spec-author (default
1200s), both already past their budget at the median-to-p90 edge. It
counted 32 timeouts in one month costing 24.4 model-hours: a writer
killed at the limit is re-run from the start on the next rung, so
each timeout pays for the writer's whole attempt again, not just the
remainder. Do FR-005's defaults rise to match, and by how much?

**The proposed answer.** spec-author becomes 3600; pr-fix becomes
5400. Each stays overridable by its existing `GSP_TIMEOUT_<ROLE>`
variable, unchanged by this record. spec-write and impl are
untouched by this record: spec-write stays at 2400
(OD-GSP-HARD-001-002) and impl stays at 5400
(OD-GSP-HARD-001-001). Neither has a measurement of its own the way
issue #186 gave spec-author and pr-fix theirs; both wait for their
own timeout measurements before either default moves. Every other
FR-005 default — spec-review, spec-verify, spec-draft and pr-review
at 1500, and the 600-second catch-all — is likewise untouched: issue
#186 measured only pr-fix and spec-author, and the owner's
delegation reaches only those two.

**Reasons.** The brief that raised this question gave issue #186's
numbers directly and asked for these two values; no further
derivation is made here. The owner delegated the call on 2026-12-23
("make the necessary decisions without waiting on me") and reviews
it at the merge of the pull request carrying this record.

**Alternatives considered.** A resume-from-checkpoint restart, so a
killed writer resumes rather than re-running from the start, was
raised against this question (Skeptic ask-mode, ask `8b223398eae4`,
point 1) as a fix for the 24.4 model-hours figure that does not
depend on retuning any default. It is not taken up here: the brief
that poses this question scopes it to FR-005's two values and the
one decision record that confirms them, and a restart mechanism is a
different piece of `goose_run`'s attempt loop, not a wall-clock
default. Nothing above claims raising the ceiling is the cheapest fix
for the measured cost, only that it is the fix this delegation asked
for; a resume-from-checkpoint restart remains open for a future unit
to pursue on its own evidence.

Keeping the two values at their pre-#186 defaults was the other
alternative, rejected on the same evidence FR-005's prose already
names: both measured roles were running past their own p90 at the
old numbers.

**Why `revisit_when` names a threshold rather than a mechanism.**
Skeptic ask-mode point 2 asked this field to name where the p90 it
describes is measured and checked, pointing at
ENS-GSP-METRICS-001 or ENS-GSP-TELE-001. Neither currently computes
it: ENS-GSP-METRICS-001 family B's `B2` tracks turns p50/p90 against
the turn cap (`cap-invocations.jsonl`), and family E's p50/p90/max
distributions measure PR lead time in wall-clock hours, not a role's
own `goose run` wall-clock seconds against its FR-005 budget; no
metric id in that document's §5.4 addresses the statistic this record
names. Pointing `revisit_when` at either document without such a
metric would trade one unchecked promise for another, naming a
mechanism rather than fixing the gap the point itself raises. Until
a metric like it exists, revisiting rests on the same kind of manual
measurement issue #186 itself performed, read from `fallback.log` and
`run-*.ledger` timestamps.

**Acceptance.** This record is written `status: accepted` under house
rule H-07: the drafter proposed it under the owner's standing
delegation of 2026-12-23, and a delegated record that supersedes an
accepted record takes effect at the owner's merge of the pull request
that carries it, not before. Until that merge, this is shown in the
pull request body's Decisions line as "accepted on merge".
