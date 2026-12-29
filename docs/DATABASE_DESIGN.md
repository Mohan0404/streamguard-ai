# StreamGuard AI database design

Phase 0.6 · Proposed physical design for review · Documentation only

Start with the [ER diagrams](database/ERD.md). Use the [physical dictionary and illustrative DDL](database/DATA_DICTIONARY.md) for exact definitions, [indexes](database/INDEXING_STRATEGY.md) for access paths, [transactions](database/TRANSACTION_DESIGN.md) for concurrency and [retention](database/RETENTION_STRATEGY.md) for cleanup. No SQL has been executed.

## Objectives and authority

Keep monitoring out of band. Capture what a producer actually submitted, pin the right expectations at acceptance, recover interrupted work and explain failures without retaining raw events indefinitely. MySQL 8.4 LTS with InnoDB supports relational constraints, local transactions and row locking in a single application database. A shared relational store simplifies the MVP but requires careful tenant checks, connection budgets and bounded write sets.

The modular TypeScript application and worker roles use the same owner operations. MySQL owns business facts and work intent. RabbitMQ transports job references, Redis is disposable and ChromaDB holds derived vectors. Python receives authorized context and never updates core tables. A provider outage cannot prevent schema evaluation.

## Conceptual and logical model

Users join organizations through memberships. A tenant owns projects, a project owns producer sources and each source publishes typed contracts. One accepted batch from one source can carry multiple event types. Its durable header joins separately expiring bytes, frozen pins, a final summary and sampled evidence. Rule revisions produce receipt windows. Findings feed incidents with an append-oriented timeline. Later releases add same-project dependency traversal, durable dispatch, scoped knowledge and independent investigation history.

The Phase 0.2–0.4 single-version assumption was provisional. This phase refines it to **one version per distinct event type per batch**. For example, nine order.created copies and one refund.created copy need two pins. If refunds are unregistered, propose HTTP 422 before durable acceptance of any part. If both types are registered and one order amount is a string instead of a number, accept all ten, store nine valid and one invalid outcome and record the failed constraint. Two errors in that order still count as one invalid event.

## Table inventory and ownership

The table owner controls writes. The order below is a proposed dependency order, not a requirement to deploy an entire release at once. Slice foundation covers the first journey. Release covers remaining work in the relevant product increment.

| Order | Table | Logical owner | Release | Implementation stage | Primary trace |
| --- | --- | --- | --- | --- | --- |
| 1 | users | Identity | MVP | Slice foundation | FR-001 |
| 2 | tenants | Tenancy | MVP | Slice foundation | FR-004 |
| 3 | tenant_memberships | Tenancy | MVP | Slice foundation | FR-005 |
| 4 | refresh_sessions | Identity | MVP | Slice foundation | FR-002 |
| 5 | projects | Projects | MVP | Slice foundation | FR-006 |
| 6 | data_sources | Sources | MVP | Slice foundation | FR-007 |
| 7 | api_keys | Credentials | MVP | Slice foundation | FR-008 |
| 8 | data_contracts | Contracts | MVP | Slice foundation | FR-010 |
| 9 | contract_versions | Contracts | MVP | Slice foundation | FR-011 |
| 10 | ingestion_batches | Ingestion | MVP | Slice foundation | FR-014 |
| 11 | batch_payloads | Ingestion | MVP | Slice foundation | FR-015 |
| 12 | batch_contract_pins | Ingestion | MVP | Slice foundation | FR-013 |
| 13 | batch_validation_summaries | Validation | MVP | Slice foundation | FR-017 |
| 14 | validation_failures | Validation | MVP | Slice foundation | FR-018 |
| 15 | quality_rules | Monitoring | MVP | Release | FR-019 |
| 16 | metric_windows | Monitoring | MVP | Release | FR-021 |
| 17 | incidents | Incidents | MVP | Slice foundation | FR-024 |
| 18 | incident_events | Incidents | MVP | Slice foundation | FR-025 |
| 19 | audit_logs | Audit | MVP | Slice foundation | FR-035 |
| 20 | source_dependencies | Lineage | V1 | Release | FR-026 |
| 21 | outbox_events | Dispatch | V1 | Release | FR-016 |
| 22 | processed_messages | Dispatch | V1 | Release | FR-016 |
| 23 | knowledge_documents | Knowledge | V1 | Release | FR-028 |
| 24 | document_versions | Knowledge | V1 | Release | FR-028 |
| 25 | knowledge_chunks | Knowledge | V1 | Release | FR-029 |
| 26 | ai_investigations | Investigations | V1 | Release | FR-030 |
| 27 | investigation_evidence | Investigations | V1 | Release | FR-031 |
| 28 | notification_deliveries | Notifications | Later · optional | Later | FR-036 |
| 29 | tenant_usage_windows | Usage | V2 | Release | FR-030 |

## Physical conventions

- Use plural snake_case tables, utf8mb4 and explicit utf8mb4_0900_bin comparisons. Normalize and validate email consistently before unique lookup. Confirm normalization and international address policy before implementation. Event type and path semantics are case-sensitive.
- Use BIGINT UNSIGNED AUTO_INCREMENT internal IDs except the membership pair. Expose unique canonical lowercase UUIDs on independently addressed resources. Validate UUID syntax and length before writing ascii_bin text. Children use parent UUIDs plus scoped business coordinates. Never expose internal counters as authorization.
- Return large integer columns from mysql2 as exact decimal strings or native bigint through verified conversion. Never pass an arbitrary BIGINT through JavaScript number. Serialize bigint as decimal text at JSON, logging and broker boundaries and test round trips above 9007199254740991. Preserve DECIMAL cost precision.
- Use VARBINARY for byte-sensitive retry keys and lookup prefixes, BINARY(32) for fixed digests, and encoded password hashes in password_hash. Validate digest lengths before binding. Never store bearer tokens or raw source secrets. Normalize timestamps to UTC DATETIME(6), enforce UTC connections, preserve microsecond cursor precision and break ties by id. Use database time for leases.
- Required values use NOT NULL because a nullable CHECK can evaluate to unknown. CHECKs constrain states and row-local invariants. FK updates and deletes default to restrictive behavior. No cascading removal of evidence. Use a privileged archival path after dependency checks.
- Normalize identities, immutable versions and ownership. Repeat tenant_id, source_id, project_id and event_type deliberately where a composite FK must prove shared scope. Materialize only necessary summaries, counters, fingerprints and snapshots. Reconcile these projections under the same business guards that created them.

## Invariants and trust boundaries

### Identity and scope

All tenant-owned rows carry tenant_id. The global exceptions are users, user-bound refresh_sessions and tenants as roots. A membership is unique by tenant and user. Retain removed membership rows for actor history. Lock and recheck active owners on role changes, member removal and account disablement. Do not allow a global disable to strand a tenant. A normalized unique email is an identifier, never authorization.

Resolve tenant and project permissions from verified credentials for every read and mutation. Use scoped joins, including cache refreshes and queued work. Foreign keys prevent mismatched stored references but cannot stop an unscoped SELECT, authorize an actor or inspect JSON. Privileged global operations require separate credentials and audit. Never invent a tenant for a failed anonymous login. Restrict pre-tenant failures to redacted operational signals pending a global audit policy.

Lookup prefix selects one API key. Compare its secure digest and recheck revocation, expiry, source enabled state and project eligibility. Rotate by issuing a new row and retiring the prior one with audit. Only a newly committed batch advances last_received_at, monotonically. Claims and retries do not.

### Publications, acceptance and evidence

Serialize publication on the parent, enforce unique version numbers and grant normal publication paths insert-only access to immutable content. Sample checks and drafts stay transient. The active FK includes the owning contract ID. With no selected version resolve the active publication under lock. Reject missing or incompatible selections before acceptance. Require the set of pins to equal the distinct event types in the bounded payload. DB uniqueness enforces at most one, while complete coverage requires application checks.

Propose hashing the exact validated envelope bytes plus a versioned, unambiguous encoding of any external version selections. Exclude bearer credentials and mutable defaults. Byte differences may conflict until canonicalization is approved. A retry must compare stored request_hash before consulting changed defaults. payload_hash verifies the retained bytes separately.

[ADR 008](adr/008-payload-storage.md) remains proposed. Bounded MySQL storage permits one acceptance transaction. Keep the 100-event and 1 MiB database ceilings provisional. Lower configurable limits may be enforced before SQL. Raising hard ceilings requires review. Check the 64 KiB individual event bound in the application. Retain exactly one representation per payload row. Require one such row at acceptance. Shared object mode stores a private immutable locator including version, never a signed URL. Upload and verify first, then commit the reference with pins and work. There is no cross-system transaction.

On completion compare total_count with event_count. invalid_positions is a bounded sorted set of distinct zero-based indices, all below total_count and matching invalid_count. Other positions passed. Count all detected error occurrences separately from stored samples. Retain at most a proposed 20 redacted samples per batch, each up to 2 KiB. Derive evidence_hash from normalized path, keyword and diagnostic coordinates. Verify event position and type against payload before writing its pin-linked evidence. Do not infer valid events from absent samples. Preserve evaluator_revision, policy_revision and schema hashes. Exact replay also requires original bytes and evaluator availability.

### Monitoring and incidents

Validate rule JSON against a trusted schema for each rule_kind, including positive window length, valid field selector, threshold units, bounded ranges and minimum samples. Retire a prior revision and activate its successor in one transaction under the source lock. Require strictly increasing revision and effective_at, no backdating and changes aligned with window boundaries. Preserve prior definitions. Use stable rule_key and one generated active_key. Represent built-in schema counts as system rules.

Use half-open UTC intervals anchored on received_at. Persist occurred_at separately on sampled failures when available. Derive metric_key from normalized metric kind, field and grouping dimensions. Rule ID fixes the revision. Sum integer numerators and denominators before division. For example, 1/2 plus 1/8 yields 2/10, not the mean of percentages. Count explicit nulls over present fields. Volume uses event counts and a defined interval, with denominator one per base interval. Handle empty ratios as unknown. Distinguish partial processing backlog from silence by comparing durable receipts with completed outcomes. A scheduler must recheck current receipt under lock even with no new batches.

Use a versioned, length-delimited fingerprint of tenant, project, source, event type, pinned version, normalized field and constraint or rule revision as applicable. Exclude raw values, event positions and timestamps. Nullable generated active_fingerprint enforces one open or investigating group per source and fingerprint. Store one occurrence per chosen distinct finding. effect_key includes the stable batch and evidence coordinate or rule window and fingerprint, independent of transport or current incident ID. Human transitions use a separate action identity. A resolved group keeps its history. A genuinely new recurrence creates another group. No reopen transition initially.

### Delivery, documents and intelligence

Use message_id for dispatch, consumer_name plus tenant and message for deduplication and job_key as a versioned digest of operation and durable resource identity. Authorize message references against actual owner records. Keep outbox bodies bounded to routing and references. A different message cannot bypass completed batch or current token guards. Notification duplicates remain possible outside SQL. Use delivery_key for provider reconciliation. Usage counts are atomic scoped increments guarded by the originating operation.

Both lineage endpoints reference the same tenant and project. Reject self-edges and duplicates. Traverse with a scoped visited set and node budget, returning potential impact only. Cycles terminate without revisiting the origin.

Immutable document content and content_hash belong to a revision. Only indexing state and authorized lifecycle metadata change. Preserve canonical version references without storing secrets. chunk_config records encoder revision, segmentation, overlap and normalization. Reuse stable vector_id for each revision and chunk. Reconcile expected count and manifest before activation. Use a new revision for incompatible re-embedding. ChromaDB contains actual vectors. Purge by scoped manifest and reauthorize every referenced document, even after a cache hit.

Model name includes provider and revision. Prompt revision, tokens and estimated USD record provenance. NULL means unavailable. Investigations continue independently of incident resolution. Bound report and evidence JSON, verify origin_uuid against the allowed project and redact stale or deleted sources on read. Snapshot UUIDs in audit and evidence preserve historical labels without unsafe polymorphic FKs. Validate JSON shapes, permitted fields, maximum byte size and redaction before storage. No raw payment data, credentials or prompts in logs.

## Migration and scaling plan

1. Future Drizzle Kit migrations follow dictionary order. Introduce MVP tables 1–19 by feature, allowing audit immediately after memberships. First create data_contracts with a nullable pointer, then contract_versions, then the reverse FK. Insert parent with NULL, insert version, activate. Never disable FK checks to seed cycles.
2. V1 adds 20–27. Apply the same two-step FK sequence to knowledge_documents and document_versions. Introduce outbox and consumer markers before enabling asynchronous intake. Reconcile existing pending batches without duplicating completed work.
3. V2 adds tenant_usage_windows when distributed quotas need them. Existing batch_payloads can switch new writes to verified shared references after review. Backfill incrementally with digest checks. notification_deliveries waits for explicit FR-036 approval, even beyond V3.
4. V3 validates managed engine settings, restore and rollback. Review generated SQL against these definitions, rehearse fresh and incremental migrations, use additive changes and bounded backfills, check orphan and duplicate counts before constraints and retain compatible readers through rollback. No migrations were generated.

Watch payload and secondary index growth, hot source locks, contention on popular windows, connection budgets across worker replicas, oldest pending work and backup size. Limit claim pages, profile tenant skew and measure before widening indexes or partitioning. Keep authorization, pin selection and job fencing on authoritative reads. No additional database is proposed.

## Open decisions

Review per-type pin precedence, proposed 422 behavior, request hash format, email normalization, hard limits, claim timing and retry ceilings, privacy and replay windows, optional notifications and recovery objectives. If durable per-event details beyond the bounded summary or independently replayable metric contributions become mandatory, propose separate tables through review. Neither is included here.

## MySQL 8.4 references consulted

- [Foreign keys](https://dev.mysql.com/doc/refman/8.4/en/create-table-foreign-keys.html)
- [CHECK constraints](https://dev.mysql.com/doc/refman/8.4/en/create-table-check-constraints.html)
- [Generated columns](https://dev.mysql.com/doc/refman/8.4/en/create-table-generated-columns.html)
- [Locking reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-locking-reads.html)
- [Transaction isolation](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html)
- [Deadlock handling](https://dev.mysql.com/doc/refman/8.4/en/innodb-deadlocks-handling.html)
- [Clustered and secondary indexes](https://dev.mysql.com/doc/refman/8.4/en/innodb-index-types.html)
- [Multiple-column indexes](https://dev.mysql.com/doc/refman/8.4/en/multiple-column-indexes.html)
- [EXPLAIN](https://dev.mysql.com/doc/refman/8.4/en/explain.html)
- [Integer types](https://dev.mysql.com/doc/refman/8.4/en/integer-types.html)
- [Consistent reads](https://dev.mysql.com/doc/refman/8.4/en/innodb-consistent-read.html)
- [Duplicate-key updates](https://dev.mysql.com/doc/refman/8.4/en/insert-on-duplicate.html)

These sources inform the design. Engine acceptance, privilege enforcement, plans, lock behavior and restoration still require real MySQL integration tests.
