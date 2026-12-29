# ADR 018 — Shared-table tenancy

**Status** — Proposed · Phase 0.6 review pending.

## Context

One user can operate in several organizations.
## Decision

Require explicit tenant_id on owned rows and composite FKs for scoped parent links.
## Alternatives considered

Database per tenant or application-only checks.
## Rationale

Shared infrastructure with declarative mismatch protection.
## Trade-offs

More index width and no automatic read isolation.
## Consequences

Reject cross-scope fixtures and review every read for authorization.
## Reconsideration criteria

Regulatory separation or noisy neighbors require stronger boundaries.

See [database design](../DATABASE_DESIGN.md), [transactions](../database/TRANSACTION_DESIGN.md) and [retention](../database/RETENTION_STRATEGY.md).
