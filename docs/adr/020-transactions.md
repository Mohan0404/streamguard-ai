# ADR 020 — Local transaction boundaries

**Status** — Proposed · Phase 0.6 review pending.

## Context

Accepted work must survive lost replies.
## Decision

Use short MySQL commits for acceptance and guarded completion with external work between.
## Alternatives considered

Hold locks during processing or issue independent writes.
## Rationale

Crash recovery remains possible without prolonged external waits.
## Trade-offs

Visible pending states and reconciliation work.
## Consequences

Propose READ COMMITTED with parent locks and mandatory rollback on errors.
## Reconsideration criteria

Contention or isolation tests expose unsafe assumptions.

See [database design](../DATABASE_DESIGN.md), [transactions](../database/TRANSACTION_DESIGN.md) and [retention](../database/RETENTION_STRATEGY.md).
