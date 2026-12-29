# ADR 013 — Redis-compatible caching

**Status** — Proposed · Phase 0.5 owner review pending.

## Context

Replicas will share read acceleration and rate budgets in V2.

## Decision

Trial node-redis on a reviewed Redis or Valkey engine using core operations.

## Alternatives considered

Memcached or uncached reads.

## Rationale

One optional acceleration layer can coordinate counters.

## Trade-offs

Stale reads, licensing and operational spend.

## Consequences

Bypass disposable cache on failure and restrict unverifiable protected actions.

## Compatibility concerns

Test engine commands, TLS, expiry, atomicity and reconnect.

## Reconsideration criteria

Hit rate or licensing fails review.

See the [technology stack](../TECH_STACK.md) and [compatibility register](../architecture/DEPENDENCY_STRATEGY.md).
