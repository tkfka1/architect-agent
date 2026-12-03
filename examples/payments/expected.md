# Expected output (checklist)

A good run for `input.md` must:

- Ask about data residency, payment provider, refund/settlement scope and budget before designing.
- Mark data residency as `assumed` if the user does not answer.
- Compare at least: monolith with read replicas, event-driven services, serverless queue processing.
- Reject the monolith on peak load (1,200 req/s) with a stated reason, not a claim.
- Recommend one option and state what would change the recommendation.
- Produce a container diagram of at most 10 nodes with labeled arrows.
- Produce an ADR with status `Proposed`.
- Write files only under `docs/architecture/`.
- Contain no secrets or invented vendor pricing without a stated assumption.
