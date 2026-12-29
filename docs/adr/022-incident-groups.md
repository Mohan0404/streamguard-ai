# ADR 022 — Active incident uniqueness

**Status** — Proposed · Phase 0.6 review pending.

## Context

Concurrent findings may create redundant incidents.
## Decision

Use nullable generated active_fingerprint and a source-scoped unique index plus independent occurrence identities.
## Alternatives considered

Application lookup alone or one permanent incident.
## Rationale

Preserve resolved history and prevent simultaneous active duplicates.
## Trade-offs

Hot group counters and normalization policy.
## Consequences

New distinct recurrence creates a new incident and old evidence cannot increment it.
## Reconsideration criteria

Approved reopen rules or fingerprint revision needs migration.

See [database design](../DATABASE_DESIGN.md), [transactions](../database/TRANSACTION_DESIGN.md) and [retention](../database/RETENTION_STRATEGY.md).
