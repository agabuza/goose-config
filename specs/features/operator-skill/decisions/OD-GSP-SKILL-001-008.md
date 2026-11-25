id: OD-GSP-SKILL-001-008
title: Claude first for every checking role; is Codex optional?
status: accepted
decided_by: owner
date: 2026-11-25
scope: ENS-GSP-SKILL-001 §0.6, FR-005, FR-006
supersedes: none
enforced_by: tests/skill (FR-005 profile pins); ENS-GSP-INDEP-001
  FR-016/FR-020 (the identical-rung drop, in code)
revisit_when: Codex session capacity is reliably available again, or
  a third vendor is live
---
**Owner decision, 2026-11-25: accepted as instructed.**

> 2026-11-22: "Make sure we're not stuck with Codex reviewers because
> there's no session capacity on Codex. Everything should run purely
> on Claude, swapping between Opus and Sonnet for reviews."

> 2026-11-25: "If we run out of Codex capacity, switch between the
> available Claude-based models to unblock yourself." The owner then
> asked for this to be part of `gsp` and to apply to
> `agabuza/ensans-storefront` as well.

**The answer.** Every checking role — `spec-review`, `pr-review`,
`spec-verify`, the post-READY amendment round, the paraphrase check
and the Skeptic — is checked by Claude by default, in both committed
profiles. The checker is the other Claude model from the writer, and
the fallback is the writer's own model, serving only a PR another
model wrote. Codex becomes an operator's deliberate re-pin, made in a
lane's own copy of the profile and only after `gsp quota` shows that
rung `ok` — never the committed default, and never something a round
falls back to. `spec-verify` and `spec-paraphrase` cannot move their
rung 0 within this unit's bounds (no recipe edit here) and are named
as exceptions rather than silently left on Codex.

## Alternatives considered

1. **Keep Codex primary, Claude the fallback — today's arrangement.**
   Rejected: this is the arrangement that has repeatedly blocked on
   Codex session capacity, which is the problem the owner's two
   instructions name directly. Keeping it would answer neither.
2. **Codex only for the Skeptic**, leaving the other five checking
   roles as they were. Rejected: the Skeptic is a blocking last gate
   on every PR `gsp` drives (ENS-GSP-SKEPTIC-001), so pinning it to a
   capacity-constrained vendor alone would still park a merge whenever
   that one seat is spent, and it was already the one checking role
   with no named Claude fallback at all before this amendment.

## Risks and failure modes

- **One vendor family reviewing its own family.** Every checking round
  is now same-vendor by construction — a Claude model checks a Claude
  model's own output, never a different vendor's — which is a real
  loss of cross-vendor independence, labelled on every round by
  ENS-GSP-INDEP-001 FR-014's `same-vendor fallback` provenance line
  rather than hidden.
- **The Claude five-hour window becomes the binding limit.** With both
  the writer and the checker drawing from the same subscription
  window, a busy day can exhaust that window rather than one vendor's
  share of two; observed at 92% of the window on 2026-11-25, the date
  of this decision, which is why Codex stays available as a
  deliberate, quota-gated re-pin rather than being removed outright.
