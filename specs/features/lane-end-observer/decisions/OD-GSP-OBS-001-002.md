id: OD-GSP-OBS-001-002
title: Are the observer's two opt-outs named in the GSP_* namespace?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-12-17
scope: ENS-GSP-OBS-001 §5.7, FR-010
supersedes: none
enforced_by: ENS-GSP-OBS-001 FR-010
revisit_when: the GSP_* namespace freeze is enforced corpus-wide
---
**The call taken.** `GSP_OBSERVE` and `GSP_OBSERVE_TIMEOUT`, which add
two names to the namespace ENS-GSP-SKEPTIC-001 FR-043's acceptance
froze.

**Why.** Both are read by `libexec/gsp-observe`, which is where
`tests/skill`'s drift guard looks (check 2 reads `bin/gsp` and
`libexec/`), and an operator looking for the opt-out will grep the
family it belongs to — `GSP_ON_LIMIT`, `GSP_SKEPTIC`, `GSP_SANDBOX`.
A differently named variable would escape that guard.

**The departure, measured.** The freeze is enforced mechanically in two
places only: `tests/skeptic:4654-4663`, which fires solely when the
diff touches `libexec/gsp-skeptic`, and `tests/install:719`, which
names `GSP_STATUS_PRS_LIB`. `GSP_LANE` was added after the freeze with
no red.

**The alternative.** `LAUNCH_OBSERVE`, on the `LAUNCH_DIR` and
`LAUNCH_GSP` precedent — those two are deliberately not `GSP_*`-named
so the drift guard stays meaningful (`scripts/launch:20-25`). It reads
well for a variable the supervisor alone honours. The owner may take
it; this unit's helper, not only the supervisor, reads both names,
which is why the family won here.
