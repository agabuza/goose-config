# Quota — the operator's consequence of each verdict

The rules are ENS-GSP-QUOTA-001's and are not restated here. Read the
current rows with `gsp quota`; read what a verdict means from
`libexec/gsp-quota`, whose four exit codes are its contract. The
ceiling a window is compared against is `GSP_QUOTA_MAX_PCT`, and what
a lane does at a hard limit is `GSP_ON_LIMIT`. Neither value is
written down here — read them from `gsp help`.

What the operator does with each verdict:

- **ok** — start the rung.
- **soft** (a window at or above the cap, the platform still says yes)
  — prefer an alternative rung whose own check says it has quota. When
  no alternative has quota, continue on the original rather than
  waiting. A soft verdict never parks a lane.
- **hard** (the platform says it will refuse this rung now) — that
  rung does not start. Wait as `GSP_ON_LIMIT` says, or skip to a rung
  that has quota; wait only when no other rung does.
- **unknown** — fail-open. It changes nothing: the lane proceeds
  exactly as it would with no check at all.

Order of operations for a lane: check the rung you intend to pin,
switch the pin if the verdict sends you elsewhere, then launch. Do not
re-check in a loop while a lane runs — that is the polling mistake
(`gotchas.md`, row 6).

The specification resolves by id, not by remembered path:
`gsp spec path ENS-GSP-QUOTA-001`.
