| 1.0.8 | 2026-12-25 | FR-028 added: `agreed()`'s one scratch directory |
| | | (`Records.__init__`) is a `tempfile.TemporaryDirectory()` context |
| | | manager, not a bare `mkdtemp()` (issue #334). Takes the Skeptic's |
| | | SLIMMER (ask a4f7c20e1afa): the requirement names the one call site |
| | | rather than an open-ended "every", and its acceptance case adds an |
| | | unhandled-exception path beside the passing and refusing ones. |
