id: ENS-GSP-METRICS-001-ADOPT
title: Does the owner adopt ENS-GSP-METRICS-001 as drafted?
status: accepted
decided_by: owner (2026-11-18, in session)
date: 2026-11-13
scope: ENS-GSP-METRICS-001 (the whole document)
supersedes: none
enforced_by: tests/metrics (every FR row) once the unit is built
revisit_when: two weekly snapshots have been read and neither …
---
**Owner decision, 2026-11-18: accepted as proposed** (the owner, in
session, before the implementing PR #152 merged). This status
supersedes the drafting text below: where it calls this record
`proposed` or awaiting the owner, it records how the record was
drafted, not its standing now. Adoption does not ratify §5.6's
thresholds: OD-GSP-METRICS-001-013 stays `proposed`, and every
threshold keeps `ratified: false` until the owner edits the file.

**scope:** ENS-GSP-METRICS-001 (the whole document)

**revisit_when:** two weekly snapshots have been read and neither
changed a decision — which would mean the thresholds, not the
measurement, are the thing to fix

**Proposed, drafted for adoption.** The owner dictated the unit on
2026-11-13 from the guardrail-metrics assessment of the same day
(§4.2, P1): one `gsp metrics` command with `diff`, `baseline` and
`check`; a weekly snapshot under `$GSP_CACHE/metrics/`; thresholds in
a checked-in file so a change is a reviewed PR; a first metric set
limited to what existing data supports; an automatic weekly run
modelled on the as-built trigger; and bounded retention. What is not
yet given is adoption of *this drafting* of it, which is why this
record is `proposed`: the owner asked for a specification, reads it
after it is written, and grants or withholds adoption then.

What adoption would approve beyond the goal: that the thresholds file
lives at `libexec/metrics-thresholds.yaml` rather than the repo root
(OD-GSP-METRICS-001-004, and the one-clause amendment to
ENS-GSP-INSTALL-001 FR-001 that follows from it, FR-021); that `role`
is the recipe stem and the two other role keys in the repository are
mapped onto it (OD-GSP-METRICS-001-008); that retention is 26
snapshots plus the baseline (OD-GSP-METRICS-001-009); that the weekly
run takes the snapshot and then checks it (OD-GSP-METRICS-001-010);
and that §5.6's initial limits are the ones two weeks of evidence
will be judged against (OD-GSP-METRICS-001-003).

No gate attaches beyond the acceptance it grants: building the
implementing PR waits on it, drafting did not, and H-05 with M-01
governs the rest. A refusal retires the unit rather than reshaping it.
