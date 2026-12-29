# ADR 017 — Dependency version policy

**Status** — Proposed · Phase 0.5 owner review pending.

## Context

Multiple ecosystems and images can drift.

## Decision

Adopt maintained stable versions, separate pnpm and uv locks and pinned image digests.

## Alternatives considered

Floating ranges or manual machine setup.

## Rationale

Reviewable inputs support repeatable builds.

## Trade-offs

Regular maintenance is necessary.

## Consequences

Review vulnerabilities, licenses, lifecycle and clean builds.

## Compatibility concerns

Check peer ranges and real integrations before promotion.

## Reconsideration criteria

Rebuild evidence or support timelines expose gaps.

See the [technology stack](../TECH_STACK.md) and [compatibility register](../architecture/DEPENDENCY_STRATEGY.md).
