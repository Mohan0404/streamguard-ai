# ADR 011 — Separate envelope and contract validation

**Status** — Proposed · Phase 0.5 owner review pending.

## Context

An invalid business field must be recorded without rejecting a valid envelope.

## Decision

Use Zod 4 for application input and isolated AJV 8 for restricted Draft 7 contracts.

## Alternatives considered

Single route schema or custom validation language.

## Rationale

Preserve observed values and separate trust levels.

## Trade-offs

Two diagnostic formats and execution overhead.

## Consequences

Reject unsafe schemas, disable mutation and terminate over-budget compilation or execution.

## Compatibility concerns

Verify dialect, Zod adapter and worker controls on deployment OS.

## Reconsideration criteria

A reviewed customer requirement needs another keyword or dialect.

See the [technology stack](../TECH_STACK.md) and [compatibility register](../architecture/DEPENDENCY_STRATEGY.md).
