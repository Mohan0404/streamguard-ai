# ADR 009 — Node.js and strict TypeScript

**Status** — Proposed · Phase 0.5 owner review pending.

## Context

API and worker paths need the same deterministic evaluation.

## Decision

Propose Node 24 LTS, ESM and strict TypeScript.

## Alternatives considered

JavaScript alone, Python, Java or Go.

## Rationale

One compiled domain model can serve both runtimes.

## Trade-offs

Build steps and CPU isolation are required.

## Consequences

Run shared fixtures and test compiled entry points.

## Compatibility concerns

Verify Fastify support, compiler and plugin ESM exports.

## Reconsideration criteria

Support expires or isolated execution cannot meet the workload.

See the [technology stack](../TECH_STACK.md) and [compatibility register](../architecture/DEPENDENCY_STRATEGY.md).
