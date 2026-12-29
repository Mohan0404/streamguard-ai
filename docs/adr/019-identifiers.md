# ADR 019 — Internal and public identifiers

**Status** — Proposed · Phase 0.6 review pending.

## Context

Large internal counters cross JavaScript boundaries.
## Decision

Use unsigned BIGINT locally, UUIDs for exposed resources and the membership pair for tenant membership.
## Alternatives considered

UUID clustering or public sequential IDs.
## Rationale

Compact child keys and opaque resource URLs.
## Trade-offs

Secondary UUID indexes and serialization discipline.
## Consequences

Round-trip large IDs as decimal strings and verify canonical UUIDs.
## Reconsideration criteria

Multi-writer allocation or storage measurements change the balance.

See [database design](../DATABASE_DESIGN.md), [transactions](../database/TRANSACTION_DESIGN.md) and [retention](../database/RETENTION_STRATEGY.md).
