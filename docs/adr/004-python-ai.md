# ADR 004 — Separate Python AI service

**Status** — Proposed · records requested direction for review.

## Context

Provider latency and AI dependencies differ from validation.

## Decision

Use private FastAPI for V1 analysis and indexing with TypeScript committing business state.

## Alternatives considered

In-process AI or service per step.

## Rationale

Isolate external failures.

## Benefits

Independent resource limits.

## Trade-offs

Network and trust boundary.

## Consequences

Authenticate calls and verify citations.

## Compatibility concerns

Propose Python 3.12, FastAPI, Uvicorn and Pydantic v2. Verify stable Python wheels, HTTPX behavior and bounded service calls before V1. Compare Flask or Django if integration constraints change. See [dependency strategy](../architecture/DEPENDENCY_STRATEGY.md).

## Reconsideration criteria

Provider latency or operating cost changes materially.

See [system architecture](../SYSTEM_ARCHITECTURE.md) and [failure handling](../architecture/FAILURE_HANDLING.md).
