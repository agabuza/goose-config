# Which command or file owns which fact

This skill states procedure. Every fact the code can print is read from
the code at the moment it is needed, so nothing here can go stale
(ENS-GSP-SKILL-001 FR-003). Nothing in this directory carries a
`GSP_*` default value, a flag list, a rung order, a provider's model
list, a PR number's state or a round count — the env profiles are the
one bounded exception, because their content *is* assignments.

| Fact | Read it from |
|---|---|
| flags and env variables | `gsp help` |
| the open-PR list | `gsp status` |
| what each rung has left | `gsp quota` |
| a PR loop's decisions | `gsp case <pr>` |
| the open owner findings | `gsp decide <pr>` |
| which PRs are waiting on you | `gsp waiting` |
| how a PR's Skeptic verdict was resolved | `gsp decide <pr>` |
| whether the owner has answered the ask | `gsp decide --ask <ask-id>` |
| a document in plain language | `gsp paraphrase <pr\|spec>` |
| what has drifted since the last sweep | `gsp asbuilt`'s newest report |
| whether a guardrail moved this week | `gsp metrics diff` |
| which guardrail limit breached | `gsp metrics check` |
| the queue | the Pulls page; `gsp state live` offline |
| the decisions register | `gsp decision index` |
| the house rules | `specs/constitution.md` |

Two headings of `docs/REFERENCE.md` carry the rest, and are read
there rather than summarised here:

- "The fallback ladder (automatic, 2026-09-02)" — how a rung failure
  becomes the next rung.
- "Running reviews in parallel" — what may and may not run at once.

Where the procedure needs a number that belongs to the code, it names
the owning variable or requirement and says where to read the current
value:

- the per-PR round cap — `bin/gsp`'s `CASE_ROUND_CAP_DEFAULT`, owned by
  ENS-GSP-CONT-001, overridden by `GSP_CASE_ROUND_CAP` or the
  `--round-cap <n>` / `--round-cap-reason "<why>"` pair; current value
  from `gsp help`.
- the quota ceiling — `GSP_QUOTA_MAX_PCT`, owned by
  ENS-GSP-QUOTA-001; see `quota.md`.
- the sweep's cost bound — `GSP_ASBUILT_MAX`, owned by
  ENS-GSP-ASBUILT-001, overridden by `--max N`; the sweep writes its
  report under `$GSP_CACHE/asbuilt/`, one file per date. Current value
  from `gsp help`.
- the guardrail limits — `libexec/metrics-thresholds.yaml`, owned by
  ENS-GSP-METRICS-001, and deliberately NOT overridable by any
  `GSP_*` name: changing a limit is a reviewed PR, which is the whole
  mechanism. The weekly snapshot's cadence is
  `GSP_METRICS_EVERY_DAYS` and its off switch is `GSP_METRICS_AUTO`;
  both current values from `gsp help`. Snapshots land under
  `$GSP_CACHE/metrics/`, one file per ISO week.

- a lane that stopped at exit 6 - one of the two spec-freeze stops,
  owned by ENS-GSP-FREEZE-001. Guard 1 says the implementation PR's own
  commits amend a specification; guard 2 says the document is not
  agreed on the base branch. Neither is a coding problem and neither is
  retried: route the amendment with `gsp specpr`, or take
  ENS-WORKFLOW-001 section 4.3 where the code disagrees with a clause
  the document already carries. The refusal names the class, the
  commits and the paths; `gsp incidents` keeps the row. The two
  recorded overrides are GSP_SPEC_FREEZE_OVERRIDE (an operator
  direction carrying a date, spent on one head sha) and
  GSP_SPEC_AGREED_OVERRIDE (the id of a merged, owner-accepted decision
  record whose scope names the specification); neither has a default
  and gsp sets neither.

Resolve any document by id rather than by remembered path:
`gsp spec path <id>`. Check the corpus with `gsp index check`.
Render the queue and the register with `gsp state write`, which writes
both under `$GSP_CACHE/state/` and prints that directory; neither is
committed in this repository (ENS-GSP-CFREE-001 FR-001), and the gate run
on a push to main carries the register and the document map in its job
summary.
