id: OD-GSP-ASBUILT-001-001
title: Does the sweep run on a cadence, or only when a human runs it?
status: proposed
decided_by: owner
date: 2026-11-09
scope: ENS-GSP-ASBUILT-001 FR-004
supersedes: none
enforced_by: tests/asbuilt (FR-004's no-clock case)
revisit_when: the owner has read two or three reports and knows which …
---
**revisit_when:** the owner has read two or three reports and knows
which interval would have caught the drift earlier

**Proposed: manual only.** No cron entry, no `/schedule` routine, no
post-merge hook, and no clock anywhere in the `asbuilt` arm, until the
owner chooses a cadence. This is the owner's own call, dictated on
2026-11-09 and recorded here as a proposed delegated decision because
ENS-WORKFLOW-001 FR-020 makes a delegate's call a `proposed` record
rather than an open question.

The reason it costs nothing to wait: §2 measured that selection does
not make a periodic sweep cheap. A weekly window selects 20–33 of 39
storefront documents, so the obvious cadence would schedule something
close to a full pass, and the only thing keeping the spend bounded
would be `--max` — which bounds a manual run equally well. A cadence
would buy regularity, not cheapness, and regularity is worth choosing
once there is evidence about which interval catches drift before it
reaches a build.

What changes if the owner picks a cadence: FR-004's last paragraph and
its acceptance case, plus whatever schedules it — and nothing else.
Every other requirement is written to be indifferent to who starts the
run, which is why this record gates nothing.
