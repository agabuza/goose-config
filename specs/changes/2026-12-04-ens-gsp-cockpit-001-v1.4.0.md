| 1.4.0 | 2026-12-04 | The owner's 2026-12-04 polish instruction, after |
| | | implementation groups 4 and 5 (PRs #252, #254) ran against the |
| | | live lanes root: project identity keys on (repo, canonical |
| | | cache), with a recordless stream backfilling its repo from any |
| | | recorded stream sharing that cache (FR-005, FR-045, OD-022); a |
| | | cache is inferred only from a `gsp: `-prefixed line, never from |
| | | `launch: args=` or captured tool output, compared canonically |
| | | (FR-045, OD-023); a reconstructed run id joins the residue to |
| | | `incidents.log`/`retro/ledger.tsv`, with an honest unattributed |
| | | floor (FR-057, OD-024); a spec path resolves through the |
| | | corpus's own declared-id lookup, not a slugified path (FR-006, |
| | | FR-058, OD-025); the cockpit composes a deterministic TL;DR |
| | | fallback and `sync` persists it, still no model call (FR-046, |
| | | FR-059, OD-026); a synced terminal PR state or a later step |
| | | outranks an earlier stream failure for a group's own class |
| | | (FR-060, OD-027); a step reads `done` on its own recorded |
| | | evidence, not its group's liveness (FR-061, OD-028); a PR |
| | | group's row leads with its title and a project row reads |
| | | `owner/repo` (FR-023, FR-062, OD-029); the step strip opens |
| | | Overview as well as Plan (FR-063, OD-030); one age format holds |
| | | without being sliced (FR-064, OD-031); an ended call's prompt |
| | | view reads its recorded `version` from `fallback.log` and infers |
| | | its `recipe_file` except for a review-clone role (FR-049, |
| | | OD-032); and the implementing group records a live check against |
| | | this amendment's own measurement (FR-065). One implementation |
| | | group, 6, onto `feat/gsp-cockpit-v2`. |
