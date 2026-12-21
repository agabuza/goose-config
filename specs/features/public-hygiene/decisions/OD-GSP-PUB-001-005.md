id: OD-GSP-PUB-001-005
title: Is PR #259 closed in favour of this change?
status: accepted
decided_by: owner (by merge of PR #302)
date: 2026-12-20
scope: ENS-GSP-PUB-001 §2.5, §5.6, FR-020, FR-022
supersedes: none
enforced_by: ENS-GSP-PUB-001 FR-022 (the PR body names it)
revisit_when: this unit does not land and the slow-drive problem returns
---
**Accepted: PR #259 closes.** On 2026-12-20 the owner was told, before
merging, that merging PR #302 accepts the recommended default of each
open question, and merged it; logged on the owner's behalf and
confirmed by the owner's merge of this PR, which the owner may still
withhold. The `Recommended:` below is that decision, not drafting
advice. No default changes.

**The question.** PR #259 is open. It moves the two path defaults off
the Windows-mounted drive onto `$HOME`-relative paths, in `bin/gsp` and
in the committed downstream profile. The owner asked whether it closes.

**Recommended: close it.** Its change is to the two lines FR-001
deletes outright, so merging it first would mean editing them twice and
would leave both new values still naming the downstream repository in
the public tree — which is what §2.5 means by going the wrong way.

**What is kept, not discarded.** The measurement is the whole value of
that PR and it is carried into §2.5 and §5.6: 9 s against 111 s for a
full test run, and 6–11 ms against 1.4–3.3 s for a 309-file source
walk, measured 2026-12-13 on an idle machine. FR-020 turns it into a
warning that fires for any repository whose checkout or review
directory sits on such a drive, which is strictly more than PR #259
bought for one.

**What closing it does not do.** It does not move anybody's checkout.
Where the operator keeps a checkout becomes a profile value, set
outside this repository, and FR-020 tells them when that value is on a
drive that costs them twelve times the wall clock.
