| 1.3.11 | 2026-12-26 | FR-034 (issue #350): the automatic `fix` round's |
| | | brief now carries every surviving point of a code-mode `SLIMMER` |
| | | verdict, one finding per point, instead of only the first; |
| | | `answered: auto-slimmer` is reported only when the round was |
| | | briefed on, and took, all of them. The acceptance-criterion |
| | | exception is all-or-nothing per round — one point's conflict blocks |
| | | taking every point, naming the first conflicting criterion — rather |
| | | than per-finding exception tracking. Acceptance text now asserts a |
| | | two-point fixture yields a brief with two findings, and that the |
| | | exception firing on one of two points takes neither.
