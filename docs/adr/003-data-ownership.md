# ADR 003 — Authoritative data ownership

**Status** — Proposed · records requested direction for review.

## Context

Derived stores may disagree after outages.

## Decision

Keep business facts and intent in MySQL with module-owned writes.

## Alternatives considered

Broker ledger or cache authority.

## Rationale

Recovery needs a reconciliation source.

## Benefits

Rebuildable projections.

## Trade-offs

Database contention.

## Consequences

Restore derived data from authorized originals.

## Reconsideration criteria

Restore drills or throughput targets fail.

See [system architecture](../SYSTEM_ARCHITECTURE.md) and [failure handling](../architecture/FAILURE_HANDLING.md).
