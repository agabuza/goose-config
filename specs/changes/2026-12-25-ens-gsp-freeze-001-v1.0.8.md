| 1.0.8 | 2026-12-25 | FR-028 added: `agreed()`'s one scratch directory |
| | | (`Records.__init__`) is a `tempfile.TemporaryDirectory()` context |
| | | manager, not a bare `mkdtemp()` (issue #334). Takes the Skeptic's |
| | | SLIMMER (ask a4f7c20e1afa): the requirement names the one call site |
| | | rather than an open-ended "every". Its acceptance case covers the |
| | | two ways the clean-up path is reached — a normal return exercising |
| | | either verdict, and an unhandled exception — not three separate |
| | | fixture runs, since the agreed and not-agreed runs both leave |
| | | through the same normal-return path. |
