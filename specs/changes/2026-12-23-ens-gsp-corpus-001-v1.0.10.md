| 1.0.10 | 2026-12-23 | OD-GSP-CORPUS-001-004 and -005 answered: a |
| | | direct main commit from one push-triggered workflow, write-scoped |
| | | to the two state files; the mandatory gate asserts nothing about |
| | | staleness before it lands. Both records stay `proposed`, accepted |
| | | on merge. Weekly drift job fails its own run; no issue, no write |
| | | permission. §0.5 and Status updated: neither call still gates |
| | | FR-007's implementing PR. |
