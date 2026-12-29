# ADR 002 — Modular monolith

**Status** — Proposed · records requested direction for review.

## Context

API and workers need the same rules.

## Decision

Share one TypeScript codebase with modular ownership and separate runtime profiles.

## Alternatives considered

Undivided process or microservices.

## Rationale

Reuse domain checks and local transactions.

## Benefits

Scale worker capacity separately.

## Trade-offs

Shared releases can couple modules.

## Consequences

Test both entry points against common fixtures.

## Reconsideration criteria

Measured contention or ownership requires separation.

See [system architecture](../SYSTEM_ARCHITECTURE.md) and [failure handling](../architecture/FAILURE_HANDLING.md).
