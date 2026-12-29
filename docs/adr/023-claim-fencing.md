# ADR 023 — Durable leases and fencing

**Status** — Proposed · Phase 0.6 review pending.

## Context

A paused process can resume after reassignment.
## Decision

Check current random claim_token and unexpired database lease on every guarded terminal write.
## Alternatives considered

In-memory ownership or broker delivery identity.
## Rationale

Works before messaging and across replicas.
## Trade-offs

Claims require renewal discipline and stale work can consume CPU.
## Consequences

Replace token on takeover and roll back stale effects. External effects require separate reconciliation.
## Reconsideration criteria

Long-running operations need stronger external fencing.

See [database design](../DATABASE_DESIGN.md), [transactions](../database/TRANSACTION_DESIGN.md) and [retention](../database/RETENTION_STRATEGY.md).
