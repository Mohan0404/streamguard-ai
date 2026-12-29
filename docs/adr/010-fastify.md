# ADR 010 — Fastify application framework

**Status** — Proposed · Phase 0.5 owner review pending.

## Context

Both producer and human routes require authorization and validation.

## Decision

Use Fastify 5 with scoped plugins, Pino and reviewed OpenAPI output.

## Alternatives considered

Express or NestJS.

## Rationale

Injection testing and bounded plugin registration fit the modular API.

## Trade-offs

Plugin generations constrain upgrades.

## Consequences

Test boot, redaction and role checks together.

## Compatibility concerns

Confirm Node 24 support and JWT, cookie and Swagger peers.

## Reconsideration criteria

Supported plugin combinations block security updates.

See the [technology stack](../TECH_STACK.md) and [compatibility register](../architecture/DEPENDENCY_STRATEGY.md).
