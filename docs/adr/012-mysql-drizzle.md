# ADR 012 — MySQL and Drizzle access

**Status** — Proposed · Phase 0.5 owner review pending.

## Context

Concurrent retries must preserve tenant and version invariants.

## Decision

Use MySQL 8.4 LTS InnoDB with Drizzle ORM, mysql2 and reviewed Kit migrations.

## Alternatives considered

Prisma or direct SQL throughout.

## Rationale

Typed query composition preserves access to SQL transactions.

## Trade-offs

ORM support can lag advanced operations.

## Consequences

Use parameterized SQL for gaps and verify transaction participation.

## Compatibility concerns

Check stable ORM and Kit pair, TLS and driver precision.

## Reconsideration criteria

Contention or migration risk persists after tuning.

See the [technology stack](../TECH_STACK.md) and [compatibility register](../architecture/DEPENDENCY_STRATEGY.md).
