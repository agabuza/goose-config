| 1.2.0 | 2026-12-02 | Three defects found running the built |
| | | cockpit (PR #245) against the live lanes root: FR-002 and |
| | | new FR-043 read a directory as a stream only if it holds |
| | | one of launch's four files, so a data-only directory is |
| | | neither listed nor a stale reason, and a renamed |
| | | `<tag>.old.<digits>` directory is an attempt of `<tag>`, |
| | | not its own stream (OD-GSP-COCKPIT-001-016); FR-015 now |
| | | stales the whole snapshot only when the lanes root itself |
| | | is unreadable, and new FR-044 stales only the one stream |
| | | whose own source is unreadable, per §5.7, the header's |
| | | stale count and §11's two split scenarios. |
