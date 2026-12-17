id: OD-GSP-ISO-001-007
title: Is the one opt-out variable named in the GSP_* namespace?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-12-17
scope: ENS-GSP-ISO-001 §0.3, §6, FR-011
supersedes: none
enforced_by: ENS-GSP-ISO-001 FR-011
revisit_when: the GSP_* namespace freeze is enforced corpus-wide
---
**The call taken.** `GSP_SANDBOX`, which adds one name to the namespace
ENS-GSP-SKEPTIC-001 FR-043's acceptance froze.

**Why.** The owner asked for one documented opt-out variable and did
not name it. An operator looking for it will grep the family it belongs
to — `GSP_ON_LIMIT`, `GSP_NO_FALLBACK`, `GSP_QUOTA`, `GSP_SKEPTIC` —
and `tests/skill`'s drift guard checks that every `GSP_*` an env
profile assigns is read by the code, which a differently named variable
would escape.

**The departure, measured.** The freeze is enforced mechanically in two
places only: `tests/skeptic:4654-4663`, which fires solely when the
diff touches `libexec/gsp-skeptic`, and `tests/install:719`, which
names `GSP_STATUS_PRS_LIB`. `GSP_LANE` was added after the freeze with
no red. The alternative — `LANE_SANDBOX`, on the `LAUNCH_DIR`
precedent — is in §6, and the owner may take it.
