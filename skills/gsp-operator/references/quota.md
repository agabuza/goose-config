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

## Re-pinning a checking role to Codex, for one run

Both profiles pin Claude for every checking role
(`OD-GSP-SKILL-001-008`); `chatgpt_codex` is an operator's deliberate
choice and never a default, and nothing falls back to it. The
procedure, stated once here rather than once per profile:

1. Run `gsp quota` and read the row for the exact rung you want —
   provider *and* model, not the vendor. Re-pin only when that row
   says `ok`. A `soft` or `hard` row is the answer to the question:
   leave the committed Claude pin alone.
2. Make the re-pin in the *lane's* own copy of the profile block, as
   the role's `_PROVIDER` and `_MODEL` pair together. The committed
   profile and its named Claude fallback pair are unchanged by a
   re-pin, and the re-pin lasts one run.
3. Record the re-pin where the run is recorded, not by stacking
   another assignment onto the committed profile.

`spec-verify` needs none of this: its rung 0 is already Codex, pinned
in its own recipe, and the profiles name it as the exception.

The specification resolves by id, not by remembered path:
`gsp spec path ENS-GSP-QUOTA-001`.
