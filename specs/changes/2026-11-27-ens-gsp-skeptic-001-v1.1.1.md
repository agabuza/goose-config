| 1.1.1 | 2026-11-27 | Owner adopted the document. Round 1 F1 fix: |
| | | the Status line's leading token read `Proposed` while the |
| | | same line named `ENS-GSP-SKEPTIC-001-ADOPT` `accepted` and |
| | | the body said implementation may begin unconditionally — |
| | | changed to `Accepted`, matching the ASBUILT-001/SPECQ-001/ |
| | | FREEZE-001/METRICS-001/INDEP-001 precedent. The Status word |
| | | flip moves `gsp-freeze agreed`'s class for this document |
| | | from `authorised` to `adopted` (STATUS_WORDS), so |
| | | `tests/freeze`'s frozen corpus row for `ENS-GSP-SKEPTIC-001` |
| | | is corrected to match, keeping `bash tests/run` green. |
