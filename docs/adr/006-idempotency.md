# ADR 006 — Request and message idempotency

**Status** — Proposed · records requested direction for review.

## Context

Replies can be lost and jobs repeated.

## Decision

Compare scoped request content and separately guard logical job effects.

## Alternatives considered

Trust transport IDs or client discipline.

## Rationale

Republishing can change delivery identity.

## Benefits

Stable outcome counts.

## Trade-offs

Retention and claim coordination.

## Consequences

Commit markers with effects and conflict on changed retries.

## Phase 0.6 proposed refinement

Keep request identity unique on (tenant_id, source_id, idempotency_key) in ingestion_batches. Compare request_hash before selecting current publications. Same key and content returns existing work without advancing last_received_at. Changed content conflicts. The batch ID, unique summary and live claim token protect job effects even if republished under another message_id.

Use (tenant_id, consumer_name, message_id) in processed_messages for delivery identity. Insert markers in the transaction that commits required effects. Keep the originating outbox parent until all replay and marker obligations clear. See [transactions](../database/TRANSACTION_DESIGN.md) and [retention](../database/RETENTION_STRATEGY.md).

## Reconsideration criteria

Source semantics or replay horizons change.

See [system architecture](../SYSTEM_ARCHITECTURE.md) and [failure handling](../architecture/FAILURE_HANDLING.md).
