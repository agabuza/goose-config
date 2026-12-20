id: OD-GSP-CONT-001-007
title: GSP_CASE_CHURN_CAP and GSP_CASE_SCOPED_DIFF_LIMIT are provisional
  defaults, with no incident-backed sizing yet
status: accepted
decided_by: owner (by merge of PR #292)
date: 2026-12-20
scope: ENS-GSP-CONT-001 FR-026, FR-030
supersedes: none
enforced_by: ENS-GSP-CONT-001 FR-026, FR-030
revisit_when: the churn-cap stop rate over the first 20 PRs that reach
  it, or the scoped-diff-limit fallback rate over the first 100
  round>=2 reviews post-rollout, exists and is read
---

**The call taken.** The Skeptic's SLIMMER ask on this amendment (ask
67a1827ef833, point 1) asked for FR-030's churn cap to get a decision
record of its own, modeled on how FR-010's round cap was sized
(OD-GSP-CONT-001-003). The owner's brief (R2T2, point 1) takes that in
part: a separate record, not a record folded into
OD-GSP-CONT-001-003's own — the two caps being coupled through one
`--round-cap-grant` (FR-033) is a fact about how a grant is spent, not
a reason to keep their defaults in one file that two different
requirements would then have to keep in sync by hand. The Skeptic's own
alternative — one shared record for both caps — is declined on that
ground (§ask-point disposal, the change record for this version).

What this record adds beyond the ask: `GSP_CASE_SCOPED_DIFF_LIMIT`
(FR-026, default 150) gets the same provisional marking and the same
kind of revisit condition as `GSP_CASE_CHURN_CAP` (FR-030, default 2),
per the owner's brief point 3, which names
`GSP_NOTRUN_RETRIES`/OD-GSP-CONT-001-005 as the pattern to follow and
leaves it to this record whether the two share a file. They do: both
are v1.0.8 defaults with no post-rollout measurement behind them yet,
both are sized by analogy rather than by data (150 lines because it is
"enough of the PR that a narrow check cannot be trusted," 2 churn
rounds because it is "separate from and typically reached sooner than"
the round cap's 3), and both are revisited the same way — a sample of
real post-rollout behaviour, read once it exists.

**Why provisional.** Neither figure has a baseline the way FR-010's
round cap (OD-GSP-CONT-001-003, the 2026-10-18 retro's 58-of-222 late
rounds) or `GSP_NOTRUN_RETRIES` (OD-GSP-CONT-001-005, the explicit "no
post-#260 sample yet" in this document's own §2) does. §4.7's own
secondary metric (§6) already says the token-saving figure the whole
v1.0.8 amendment leans on is an October study, pre-dating FR-026,
FR-027 and FR-030 entirely — so neither this unit nor any prior one has
measured how often 150 lines or 2 churn rounds is the right line to
draw. Marking both provisional says so in the record a later reviewer
would otherwise have to infer from the absence of a citation.

**The measurement that must exist first.** For `GSP_CASE_CHURN_CAP`:
how often a PR actually reaches the churn cap (two churn rounds) versus
how often one churn round resolves on its own, over the first 20 PRs
that produce at least one churn finding after this unit ships. For
`GSP_CASE_SCOPED_DIFF_LIMIT`: how often a round>=2 fix diff exceeds 150
changed lines and falls back to a full round, over the first 100
round>=2 reviews after this unit ships — a high fallback rate would say
150 is too low to deliver the scoped-review saving §4.7 is for; a
near-zero churn-cap-reached rate would say 2 is generous rather than
tight. Until either sample exists, the current defaults are what this
record can defend, not what it claims is correctly sized.

**Alternatives considered and rejected.** One record shared with
OD-GSP-CONT-001-003 (round cap) — the Skeptic's own suggestion —
rejected per the owner's brief: the round cap's sizing answers a
different question (ENS-WORKFLOW-001 §2.3's three-round budget) with
its own retro evidence, and folding the churn cap's still-unmeasured
default into that file would make one record read as settled when half
of it is not. Separate records for FR-026 and FR-030 — available, since
the owner's brief leaves it open — not taken here because the two
defaults are provisional for the identical reason (v1.0.8 shipped
without a post-rollout sample) and a reader checking one is likely
checking both.

**What reversing it changes.** Raising either default once its own
measurement is read is a one-line edit to the requirement that names it
(FR-026 or FR-030) and that requirement's own test fixture; it reopens
neither FR-027 through FR-033 nor this record's sibling default, which
stays exactly as provisional as it was until its own measurement is
read in turn.
