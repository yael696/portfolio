# AI-assisted engineering workflow

[Back to portfolio](../README.md)

I use AI as an engineering assistant rather than as the authority on whether a system is correct. The workflow separates responsibilities and adapts review depth to the risk of a change.

```mermaid
flowchart TD
 A[Human objective and scope] --> B[Planner]
 B --> C[Implementation worker]
 C --> D[Tests and verification]
 D --> E[Independent review]
 E --> F{Acceptance gates satisfied?}
 F -->|No| C
 F -->|Yes| G[Human authorization and integration]
 G --> H[Remote readback and evidence]
```

## Principles

- Inspect repository contracts, tests and documentation before proposing changes.
- Prefer economical models for routine tasks; escalate complex reasoning or review when justified.
- Separate implementation from verification and independent review.
- Treat AI outputs as proposals until checked against executable evidence.
- Keep tool integrations replaceable and secrets out of model inputs.
- Use explicit human authorization for consequential changes.

Parts of this workflow are implemented in project-specific tooling; the diagram is a conceptual overview, not a claim that every integration runs autonomously.
