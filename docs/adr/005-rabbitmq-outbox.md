# ADR 005 — RabbitMQ and transactional outbox

**Status** — Proposed · records requested direction for review.

## Context

Commit and publication can fail independently.

## Decision

Commit intent with state from V1 and relay with confirms and mandatory routing checks.

## Alternatives considered

Send before commit or best-effort afterward.

## Rationale

Durable intent survives a crash.

## Benefits

Recoverable at-least-once dispatch.

## Trade-offs

Possible duplicates and relay lag.

## Consequences

Acknowledge only committed consumption and monitor returns.

## Compatibility concerns

Propose supported RabbitMQ 4.x with amqplib over AMQP 0-9-1. Verify mandatory returns, confirms, manual acknowledgments, prefetch and bounded failure handling against a real broker. Recheck Amazon MQ availability and policies before V3. See [dependency strategy](../architecture/DEPENDENCY_STRATEGY.md).

## Reconsideration criteria

Relay backlog defeats approved objectives.

See [system architecture](../SYSTEM_ARCHITECTURE.md) and [failure handling](../architecture/FAILURE_HANDLING.md).
