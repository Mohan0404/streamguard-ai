# ADR 008 — Payload storage evolution

**Status** — Proposed · project-owner approval required.

## Context

The brief references local files without an accepted storage ADR.

## Decision

Propose bounded MySQL bytes for MVP and shared immutable object references for distributed workers.

## Alternatives considered

Local adapter or object storage from day one.

## Rationale

Atomic MVP acceptance simplifies recovery.

## Benefits

No local disk affinity.

## Trade-offs

Database growth then orphan cleanup.

## Consequences

Obtain owner approval and test upload failures before migration.

## Reconsideration criteria

Growth, privacy or recovery costs exceed approved limits.

See [system architecture](../SYSTEM_ARCHITECTURE.md) and [failure handling](../architecture/FAILURE_HANDLING.md).
