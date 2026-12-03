id: OD-GSP-COCKPIT-001-020
title: What is the smallest addition that makes a running call visible
  before it finishes?
status: accepted
decided_by: owner (by merge of this PR)
date: 2026-12-03
scope: ENS-GSP-COCKPIT-001 §5.11, FR-047
supersedes: none
enforced_by: tests/cockpit FR-047
revisit_when: ENS-GSP-TELE-001 changes when its own call record is
  written
---
**The call taken (delegated; accepted on merge, H-07).** The owner's
brief asked this amendment to "specify the smallest addition to
`bin/gsp` that records a call start... next to the existing end-of-call
ledger row, with its test." Settled: `bin/gsp` appends one row to a new
`$GSP_CACHE/retro/inflight.tsv` before an attempt starts (role, recipe,
provider/model, session id if known, a prompt reference, start time,
plus the five correlation columns), and removes it, best-effort, after
the attempt's existing end-of-call writes.

**Why not a field on ENS-GSP-TELE-001's own call record.** The Skeptic
ask (point 1) recommended checking whether `cap-invocations.jsonl`
could carry a start-time field instead. Verified against the code:
that record is written once, after session attribution, on every
outcome and never on `ok` alone (`libexec/gsp-calibration:715-724`).
A record written only at a call's end cannot, by adding a field to it,
make the call visible before it ends — a start-of-call write is
unavoidable regardless of which file receives it. A new, small record
of this unit's own, read beside the ledger row rather than inside
another specification's file, is the smaller change of the two.

**Why also not reusing the attempt log.** §2.7 verifies that
`attempt-<run-id>-<k>.log` is written only for a non-`ok` outcome, at
the attempt's end (`bin/gsp:2904-2911`) — not at its start, despite
the brief's own evidence list assuming otherwise. No existing file
serves this purpose; the new one is unavoidable.
