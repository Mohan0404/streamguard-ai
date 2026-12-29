# ADR 014 — ChromaDB retrieval index

**Status** — Proposed · Phase 0.5 owner review pending.

## Context

Runbooks require scoped similarity search.

## Decision

Use private ChromaDB as a rebuildable derived index from V1.

## Alternatives considered

pgvector, Qdrant or FAISS.

## Rationale

Keep business authorization independent of vector ranking.

## Trade-offs

Second store with deletion and rebuild obligations.

## Consequences

Recheck permissions and revision, verify purge after restore.

## Compatibility concerns

Pin server, client, model revision and dimensions together.

## Reconsideration criteria

Recovery cost or search relevance fails evaluation.

See the [technology stack](../TECH_STACK.md) and [compatibility register](../architecture/DEPENDENCY_STRATEGY.md).
