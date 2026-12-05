# Football Data Engine (FDE)

[Back to portfolio](../README.md)

## Problem

Historical sports datasets need reproducible acquisition, durable storage, reliable identity resolution and a clear account of missing or temporally unavailable observations.

FDE is an independent data acquisition and persistence engine supporting football intelligence research.

```mermaid
flowchart TD
 A[Fixture discovery] --> B[Bounded acquisition]
 B --> C[Durable evidence and provenance]
 C --> D[Canonical persistence]
 D --> E[Offline validation]
 E --> F[Qualified research inputs]
```

## Engineering focus

- Provider-neutral data boundaries and explicit transport outcomes.
- SQLite persistence, recovery and replay-safe processing.
- Point-in-time eligibility and prevention of look-ahead leakage.
- Offline validation isolated from live acquisition.
- Efficient historical discovery and reusable evidence.

## Development evidence

Historical project records document synthetic cardinality tests through 10,000 fixtures and bounded real-data validation stages of 15 members. An isolated offline validation run reproduced an earlier report byte-for-byte. These are distinct forms of evidence: synthetic scalability does not establish equivalent live data coverage.

## Roadmap

The research goal is to support discovery of up to 50,000 target matches, including cross-competition history, and evaluate availability of at least 12 prior matches per team where feasible. Discovery, acquisition, validation and training eligibility are separate gates. Neither a 50,000-match validated corpus nor production readiness is claimed.

The source repository and datasets remain private.
