id: OD-GSP-TELE-001-002
title: Archive a run ledger whatever `GSP_RETRO` says
status: proposed
decided_by: drafter (delegated default, proposed for owner ratification)
date: 2026-11-13
scope: ENS-GSP-TELE-001 FR-019, §3, §7 item 13
supersedes: none
enforced_by: ENS-GSP-TELE-001 FR-019
revisit_when: the owner wants `$GSP_CACHE/retro/ledger.tsv` to stay …
---
**revisit_when:** the owner wants `$GSP_CACHE/retro/ledger.tsv` to stay
empty unless `GSP_RETRO=1`, which is one condition in `gsp_exit_retro`
and nothing else

**The call taken: archiving is unconditional; `GSP_RETRO` keeps gating
only the model retro.** `gsp_exit_retro` (`bin/gsp:gsp_exit_retro`) returns at
`[[ ${GSP_RETRO:-0} == 1 ]] || exit $st` before `retro_ledger_append`
runs, so with the default every profile sets, no command's rows are
ever archived. FR-019 moves the archive and the removal of the per-run
file ahead of that condition and leaves `do_retro` — the one step that
costs a model call — behind it.

Why this is a changed default and not a bug fix. ENS-GSP-HARD-001
FR-021 flipped `GSP_RETRO` off deliberately, for issue #23: the retro
"fired 113 times a week and wrote nothing anyone read". That reasoning
is about a model call. Keeping six tab-separated fields per attempt
costs no call, no token and no network, so the two were coupled only by
where the code put them. Still, a reader of FR-021 could reasonably
expect `$GSP_CACHE/retro/` to stay untouched with the flag unset, and
that expectation is what changes — which is why this is recorded rather
than done quietly.

What it costs if the owner refuses it. `gsp retro <hours>` keeps
reading only orphan `run-*.ledger` files (ENS-GSP-PROV-001 FR-015), and
every ledger swept by `gsp clean` keeps being archived under the
command name `clean-sweep` instead of the command that spent it —
measured on this host 2026-11-13, 360 of the 1,252 rows in
`retro/ledger.tsv`, whose last write was 2026-10-06. Refusing costs the
per-command attribution of §4.4's correlation record for every run
whose rows are archived by the janitor rather than by its own exit.

What accepting it changes. One condition in `bin/gsp`, the acceptance
case of ENS-GSP-TELE-001 FR-019, and one sentence of ENS-GSP-HARD-001
FR-021's acceptance text, which belongs to that unit to reconcile
(ENS-GSP-TELE-001 §3). No other requirement, no recipe and no report
moves.
