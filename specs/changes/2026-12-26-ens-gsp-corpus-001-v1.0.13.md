| 1.0.13 | 2026-12-26 | FR-012: the synopsis no longer restates
| | | `gsp build-pr`'s usage line and so no longer drops its round-cap
| | | flags; it states only the new `--spec <id>` flag's own contract.
| | | `<id>` is matched as an exact Specification ID or an exact file
| | | basename among the PR's changed specifications; nothing is
| | | resolved from disk, unlike `gsp build`'s own argument. The
| | | acceptance case drops to one multi-specification fixture: the
| | | shared no-id and wrong-id refusals, and a right id handing the
| | | chosen path to `gsp build`, the last observable point before
| | | hand-over; the receipt path stays covered by the unchanged
| | | single-specification case. Skeptic SLIMMER round on #363.
