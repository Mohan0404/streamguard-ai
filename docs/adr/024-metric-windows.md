# ADR 024 — Receipt-time aggregation

**Status** — Proposed · Phase 0.6 review pending.

## Context

Late processing and replay distort ratios.
## Decision

Use revision-scoped receipt windows and integer contributions inside the unique completion transaction.
## Alternatives considered

Event-time aggregation or averaging percentages.
## Rationale

Reproducible ratios without a separate contribution ledger.
## Trade-offs

Backlog requires explicit partial coverage.
## Consequences

Recheck last receipt on scheduled freshness checks and test duplicate contributions.
## Reconsideration criteria

Late-event correction or independent reaggregation becomes mandatory.

See [database design](../DATABASE_DESIGN.md), [transactions](../database/TRANSACTION_DESIGN.md) and [retention](../database/RETENTION_STRATEGY.md).
