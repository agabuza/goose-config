| 1.0.15 | 2026-12-01 | FR-010's landed check now compares a merged |
| | | PR's commit against the run's own integration branch |
| | | (`origin/${GSP_SPEC_BASE:-dev}`), never a literal `origin/main`, so |
| | | profiles that integrate into a branch other than `main` stop |
| | | reporting every normally merged PR as MERGED BUT NOT LANDED |
| | | (issue #229). Accepted on merge (H-07). |
