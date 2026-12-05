# Development governance

[Back to portfolio](../README.md)

The goal is to keep software changes reviewable, reproducible and accountable, including when AI assists with implementation.

## Typical lifecycle

1. Define the objective, scope and acceptance criteria.
2. Inspect authoritative project artifacts and identify risk.
3. Implement bounded changes in an isolated candidate branch or worktree where appropriate.
4. Run applicable validation and compare against baseline behavior.
5. Obtain independent review when warranted.
6. Integrate an accepted revision only after authorization.
7. Verify the remote revision and retain relevant evidence.
8. Clean temporary branches and worktrees only after checking retention and safety requirements.

## Design principles

Repository contracts and executable tests outrank generated summaries. Implementation, validation, promotion and deployment are separate decisions. Missing or ambiguous evidence must not silently turn into a success claim.

Privacy and data governance are separate from model selection and cost optimization. External services should receive only information appropriate for the task.

This document is a public summary of engineering practices, not the normative policy of any private repository.
