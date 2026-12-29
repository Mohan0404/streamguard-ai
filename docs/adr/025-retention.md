# ADR 025 — Dependency-aware retention

**Status** — Proposed · Phase 0.6 review pending.

## Context

Sensitive payloads expire before audit and replay history.
## Decision

Separate raw bytes and history, gate cleanup on terminal state, replay horizon and live references.
## Alternatives considered

Single global expiry or indefinite retention.
## Rationale

Preserves explanations with less payload exposure.
## Trade-offs

Multiple clocks and restore reconciliation.
## Consequences

Require owner-approved limits and drill vector and object removal before production.
## Reconsideration criteria

Legal obligations or restore objectives change.

See [database design](../DATABASE_DESIGN.md), [transactions](../database/TRANSACTION_DESIGN.md) and [retention](../database/RETENTION_STRATEGY.md).
