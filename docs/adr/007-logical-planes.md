# ADR 007 — Logical control and data planes

**Status** — Proposed · records requested direction for review.

## Context

Configuration and ingestion have distinct authority.

## Decision

Separate operations inside one application.

## Alternatives considered

Separate deployments or undifferentiated commands.

## Rationale

Scope checks require no network hop.

## Benefits

Clearer access review.

## Trade-offs

Shared resource contention.

## Consequences

Protect administrative capacity in load tests.

## Reconsideration criteria

Starvation persists despite resource limits.

See [system architecture](../SYSTEM_ARCHITECTURE.md) and [failure handling](../architecture/FAILURE_HANDLING.md).
