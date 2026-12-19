id: OD-GSP-OBS-001-003
title: Which PR registers the fifth owner-notification trigger?
status: proposed
decided_by: drafter (delegated, ENS-WORKFLOW-001 FR-020)
date: 2026-12-17
scope: ENS-GSP-OBS-001 §0.3, §5.6, FR-012
supersedes: none
enforced_by: ENS-GSP-OBS-001 FR-012
revisit_when: PR #272 merges, or is closed unmerged
---
**The call taken.** Whichever of PR #272 and this document's
implementing PR lands second amends ENS-GSP-OWNER-001 FR-014's
"Exactly four triggers" to name the lane-end trigger as a fifth. This
document defines no delivery primitive of its own either way.

**Why it is open rather than answered here.** PR #272 revives
ENS-GSP-OWNER-001 and adds §10, including FR-017's `GSP_NOTIFY_HOOK`
and FR-014's trigger count. It is open, so neither exists on `main`,
and a document branched off `main` cannot amend a requirement that is
not there yet. Writing a second channel instead would duplicate the
one thing §10.3 there already settled.

**Why nothing blocks on it.** The wake this unit needs is the bounded
wait the operator already makes: FR-001 puts the record on disk before
the `DONE` line that wait returns on. FR-012's send is additive, and
with the primitive absent the observer sends nothing and still records
everything.

**What the owner may take instead.** Sequencing this unit's
implementation behind PR #272 so the fifth trigger lands in one PR
rather than two. That costs a wait and saves an amendment.
