# ADR 021 — One immutable pin per event type

**Status** — Proposed · Phase 0.6 review pending.

## Context

Earlier drafts assumed one publication per batch.
## Decision

Resolve all distinct types within one source and freeze one publication per type at acceptance.
## Alternatives considered

Split batches by type or select active definitions at execution.
## Rationale

Support mixed copies without version drift.
## Trade-offs

Additional joins and complete-set validation.
## Consequences

Propose pre-acceptance 422 for unregistered types while retaining invalid events under known schemas.
## Reconsideration criteria

A future producer needs mixed revisions of the same event type.

See [database design](../DATABASE_DESIGN.md), [transactions](../database/TRANSACTION_DESIGN.md) and [retention](../database/RETENTION_STRATEGY.md).
