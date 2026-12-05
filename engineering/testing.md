# Testing and evidence

[Back to portfolio](../README.md)

A passing test is evidence about a defined behavior under defined conditions, not a universal claim of correctness.

| Evidence type | Purpose |
| --- | --- |
| Unit and contract tests | Verify local behavior and interface invariants |
| Integration tests | Check subsystem interactions |
| Synthetic workloads | Exercise scale and edge cases under controlled inputs |
| Offline replay | Check reproducibility without live dependencies |
| Controlled live experiments | Measure actual availability and operational behavior |
| Independent review | Challenge assumptions and identify gaps |

## Acceptance practices

Compare candidate results with a known baseline, record failures rather than hide them, preserve reproducible evidence, and distinguish verified behavior from untested behavior.

A baseline failure does not automatically excuse a candidate failure. The relationship must be investigated. Likewise, a successful synthetic workload does not prove equivalent production throughput.

Public project summaries provide selected historical results; full private test artifacts are not published. No tests were rerun specifically for this portfolio.
