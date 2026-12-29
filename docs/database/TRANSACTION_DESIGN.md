# Transaction design

Proposed protocol for [MySQL records](DATA_DICTIONARY.md). Each sequence is an integration-test plan, not a trace. DB denotes InnoDB. Tx denotes the TypeScript application role. The following rules apply to **every** transaction below.

## Shared contract

Atomicity groups effects or rolls them all back. Consistency combines constraints with checked domain transitions. Isolation limits interference, while guarded writes resolve races. Durability requires a committed, recoverable configuration and tested backups. A lost response does not establish rollback.

InnoDB MVCC serves consistent reads from row versions. READ UNCOMMITTED permits dirty reads. READ COMMITTED takes fresh consistent snapshots per read. REPEATABLE READ normally reuses a transaction snapshot for nonlocking reads. SERIALIZABLE imposes stronger coordination and can increase contention. Propose READ COMMITTED for these short writes, explicitly configured per connection. Use locking current reads for decisions. FOR SHARE protects a parent against modification, FOR UPDATE reserves rows for change. A missing row is not a mutex. Lock an existing parent or rely on a unique constraint and reconcile the loser. Use FOR UPDATE SKIP LOCKED only for queue-like claims. Skipping busy rows gives an incomplete view, so scan repeatedly and monitor starvation.

Every flow assumes authenticated authority, current tenant eligibility and bounded validated inputs. Lock the listed records in arrow order, ascending primary IDs within a set. Where a human acts, lock current membership before protected resources, after the tenant root if needed. Coordinate user disablement with owner checks across affected tenants in sorted order. On a guard failure roll back all writes unless the diagram explicitly commits a security response. On deadlock or lock timeout explicitly roll back the whole unit, jitter and retry from fresh reads within a finite budget. On unknown commit outcome first reconcile the stated identity. Never retry external effects blindly.

Keep HTTP, large file operations, schema compilation, broker publication, vector calls and LLM inference outside every DB transaction. Inline payload copying is size bounded. A diagram's middle steps describe writes inside one transaction unless split into separately labeled units. Run each test with simultaneous independent connections, injected rollback and lost commit response. Record actual results only after implementation.

## T1. Tenant ownership

**Precondition.** Creator exists or authorized owner requests change.

**Authoritative records and lock order.** tenants then tenant_memberships and affected users.

```mermaid
sequenceDiagram
    participant Tx as Tenant ownership
    participant DB as MySQL
    Tx->>DB: Begin and lock tenants
    Tx->>DB: Create tenant and initial active owner together or lock existing root and load all active owners
    DB-->>Tx: Current state and guard result
    alt Allowed
        Tx->>DB: Apply role change or removal only if an active enabled owner survives, append audit_logs
        DB-->>Tx: Commit guarded changes
    else Failed guard
        Tx->>DB: Abort unit and reconcile identity
    end
```

**Boundary and transition.** Create tenant and initial active owner together or lock existing root and load all active owners. Apply role change or removal only if an active enabled owner survives, append audit_logs.

**Failure and replay.** Creation uses stable public_id. For change reload membership before retry.

**Planned test.** Race two demotions and disabling the last owner.

## T2. Refresh-token rotation

**Precondition.** Digest lookup identifies candidate user outside transaction.

**Authoritative records and lock order.** users then refresh_sessions for family_id.

```mermaid
sequenceDiagram
    participant Tx as Refresh-token rotation
    participant DB as MySQL
    Tx->>DB: Begin and lock users
    Tx->>DB: Lock account, recheck digest, expiry, consumed_at and revoked_at
    DB-->>Tx: Current state and guard result
    alt Allowed
        Tx->>DB: Fresh token consumes predecessor and inserts successor
        DB-->>Tx: Commit guarded changes
    else Failed guard
        Tx->>DB: Commit family revocation on reuse or roll back
    end
```

**Boundary and transition.** Lock account, recheck digest, expiry, consumed_at and revoked_at. Fresh token consumes predecessor and inserts successor. Reuse revokes entire family and commits denial.

**Failure and replay.** Never return raw persisted tokens. Lost response can require sign-in. No second successor.

**Planned test.** Present same token simultaneously and verify family revocation.

## T3. Contract publication

**Precondition.** Approved bounded schema checked in isolation.

**Authoritative records and lock order.** data_sources then data_contracts then contract_versions.

```mermaid
sequenceDiagram
    participant Tx as Contract publication
    participant DB as MySQL
    Tx->>DB: Begin and lock data_sources
    Tx->>DB: Lock source, ensure identity, lock contract and allocate next version_no under parent
    DB-->>Tx: Current state and guard result
    alt Allowed
        Tx->>DB: Insert immutable schema and policy revision, optionally activate by guarded pointer and audit
        DB-->>Tx: Commit guarded changes
    else Failed guard
        Tx->>DB: Abort unit and reconcile identity
    end
```

**Boundary and transition.** Lock source, ensure identity, lock contract and allocate next version_no under parent. Insert immutable schema and policy revision, optionally activate by guarded pointer and audit.

**Failure and replay.** Reconcile stable publication public_id and hash before retry. Never overwrite previous version.

**Planned test.** Race same number and attempt foreign activation.

## T4. Batch acceptance

**Precondition.** Key and envelope valid, optional object already durable.

**Authoritative records and lock order.** data_sources then api_keys then ingestion_batches then data_contracts sorted by ID.

```mermaid
sequenceDiagram
    participant Tx as Batch acceptance
    participant DB as MySQL
    Tx->>DB: Begin and lock data_sources
    Tx->>DB: Recheck credential and source, compare scoped key and hash before resolving all requested event types
    DB-->>Tx: Current state and guard result
    alt Allowed
        Tx->>DB: Create pending batch, payload, exact pins, last_received_at and V1 outbox_events together
        DB-->>Tx: Commit guarded changes
    else Failed guard
        Tx->>DB: Abort unit and reconcile identity
    end
```

**Boundary and transition.** Recheck credential and source, compare scoped key and hash before resolving all requested event types. Create pending batch, payload, exact pins, last_received_at and V1 outbox_events together.

**Failure and replay.** Same hash returns original status without touching receipt. Changed hash conflicts. Missing type or publication rolls back all with proposed 422.

**Planned test.** Race identical and changed submissions across activation and crash before reply.

## T5. Batch claims and recovery

**Precondition.** Due pending work or expired processing lease below attempts cap.

**Authoritative records and lock order.** ingestion_batches selected in bounded claim order.

```mermaid
sequenceDiagram
    participant Tx as Batch claims and recovery
    participant DB as MySQL
    Tx->>DB: Begin and lock ingestion_batches selected in bounded claim order
    Tx->>DB: Lock due IDs with SKIP LOCKED then recheck due time and attempt_count
    DB-->>Tx: Current state and guard result
    alt Allowed
        Tx->>DB: Set processing, increment attempts, issue fresh claim_token and database-clock lease_until
        DB-->>Tx: Commit guarded changes
    else Failed guard
        Tx->>DB: Abort unit and reconcile identity
    end
```

**Boundary and transition.** Lock due IDs with SKIP LOCKED then recheck due time and attempt_count. Set processing, increment attempts, issue fresh claim_token and database-clock lease_until.

**Failure and replay.** Commit before loading payload. Expiry permits takeover. Exhausted row becomes failed with claim cleared.

**Planned test.** Pause worker past expiry, reclaim and reject old token.

## T6. Batch completion

**Precondition.** Isolated validation finished outside transaction with original pins.

**Authoritative records and lock order.** data_sources then ingestion_batches then processed_messages in V1 then summary and evidence then windows then incidents.

```mermaid
sequenceDiagram
    participant Tx as Batch completion
    participant DB as MySQL
    Tx->>DB: Begin and lock data_sources
    Tx->>DB: Require processing, matching token and unexpired lease
    DB-->>Tx: Current state and guard result
    alt Allowed
        Tx->>DB: Apply T7 and T8 effects, mark completed and completed_at, clear lease and token under final guarded update
        DB-->>Tx: Commit guarded changes
    else Failed guard
        Tx->>DB: Abort unit and reconcile identity
    end
```

**Boundary and transition.** Require processing, matching token and unexpired lease. In V1 insert consumer marker. Insert batch_validation_summaries and validation_failures. Apply T7 and T8 effects, mark completed and completed_at, clear lease and token under final guarded update.

**Failure and replay.** Zero guarded writes roll back everything. Completed job skips effects even for a new message ID. Commit missing marker for confirmed duplicate then acknowledge.

**Planned test.** Kill before commit and after commit before acknowledgment, replay with different message ID.

## T7. Metric aggregation

**Precondition.** T6 supplies distinct batch contributions or a scheduled reconciliation is due.

**Authoritative records and lock order.** data_sources then quality_rules then metric_windows in stable key order.

```mermaid
sequenceDiagram
    participant Tx as Metric aggregation
    participant DB as MySQL
    Tx->>DB: Begin and lock data_sources
    Tx->>DB: Resolve historical revision effective at received_at, derive fixed intervals and lock contribution scope
    DB-->>Tx: Current state and guard result
    alt Allowed
        Tx->>DB: Atomically upsert numerator and denominator deltas inside T6
        DB-->>Tx: Return to caller for enclosing commit
    else Failed guard
        Tx->>DB: Abort unit and reconcile identity
    end
```

**Boundary and transition.** Resolve historical revision effective at received_at, derive fixed intervals and lock contribution scope. Atomically upsert numerator and denominator deltas inside T6. Scheduled recomputation replaces totals under source lock.

**Failure and replay.** No independent delta retry. Reconcile from completed summaries and retained inputs before expiry. Mark incomplete coverage partial.

**Planned test.** Replay a mixed batch and combine unequal denominators.

## T8. Incident deduplication

**Precondition.** Unique event or evaluation evidence is ready.

**Authoritative records and lock order.** data_sources then incidents then incident_events.

```mermaid
sequenceDiagram
    participant Tx as Incident deduplication
    participant DB as MySQL
    Tx->>DB: Begin and lock data_sources
    Tx->>DB: Lock source, derive normalized fingerprint and locate active group by active_fingerprint
    DB-->>Tx: Current state and guard result
    alt Allowed
        Tx->>DB: Insert open group or increment occurrence_count atomically with row_version and append distinct effect_key
        DB-->>Tx: Return to caller for enclosing commit
    else Failed guard
        Tx->>DB: Abort unit and reconcile identity
    end
```

**Boundary and transition.** Lock source, derive normalized fingerprint and locate active group by active_fingerprint. Insert open group or increment occurrence_count atomically with row_version and append distinct effect_key.

**Failure and replay.** On duplicate occurrence roll back increment and reconcile existing effect. Concurrent active-key conflict reloads winner.

**Planned test.** Race first failures, then replay after resolution and verify no phantom recurrence.

## T9. Freshness evaluation

**Precondition.** Clock reaches a scheduled receipt window.

**Authoritative records and lock order.** data_sources then quality_rules then metric_windows then incidents.

```mermaid
sequenceDiagram
    participant Tx as Freshness evaluation
    participant DB as MySQL
    Tx->>DB: Begin and lock data_sources
    Tx->>DB: Lock source, reread last_received_at and current rule and check tick identity
    DB-->>Tx: Current state and guard result
    alt Allowed
        Tx->>DB: Record unknown for never seen, otherwise ready or breached
        DB-->>Tx: Commit guarded changes
    else Failed guard
        Tx->>DB: Abort unit and reconcile identity
    end
```

**Boundary and transition.** Lock source, reread last_received_at and current rule and check tick identity. Record unknown for never seen, otherwise ready or breached. Invoke T8 on breach before commit.

**Failure and replay.** Tick identity includes rule revision and window. Re-read after lock waits. Do not derive silence from queue lag.

**Planned test.** Race new receipt against two scheduler instances.

## T10. Incident lifecycle

**Precondition.** Authorized responder submits expected row_version and transition reason.

**Authoritative records and lock order.** incidents then incident_events then audit_logs.

```mermaid
sequenceDiagram
    participant Tx as Incident lifecycle
    participant DB as MySQL
    Tx->>DB: Begin and lock incidents
    Tx->>DB: Check current state and expected version under lock
    DB-->>Tx: Current state and guard result
    alt Allowed
        Tx->>DB: Allow open to investigating then investigating to resolved, set resolved_at on resolution, increment row_version and record actor
        DB-->>Tx: Commit guarded changes
    else Failed guard
        Tx->>DB: Abort unit and reconcile identity
    end
```

**Boundary and transition.** Check current state and expected version under lock. Allow open to investigating then investigating to resolved, set resolved_at on resolution, increment row_version and record actor.

**Failure and replay.** Match stable effect_key on replay. Reject stale version. New distinct recurrence after resolution opens a new row.

**Planned test.** Race two resolutions and reject Viewer changes.

## T11. Outbox claims

**Precondition.** New dispatch intent committed with business operation or retry due.

**Authoritative records and lock order.** outbox_events in due order.

```mermaid
sequenceDiagram
    participant Tx as Outbox claims
    participant DB as MySQL
    Tx->>DB: Begin and lock outbox_events in due order
    Tx->>DB: Lock eligible pending or expired publishing rows with SKIP LOCKED
    DB-->>Tx: Current state and guard result
    alt Allowed
        Tx->>DB: Set publishing with fresh claim_token, finite lease and incremented attempts
        DB-->>Tx: Commit guarded changes
    else Failed guard
        Tx->>DB: Abort unit and reconcile identity
    end
```

**Boundary and transition.** Lock eligible pending or expired publishing rows with SKIP LOCKED. Set publishing with fresh claim_token, finite lease and incremented attempts.

**Failure and replay.** Commit and release before publishing persistent message_id. Expired claims reuse message identity.

**Planned test.** Crash after claim and race two relays.

## T12. Outbox publication completion

**Precondition.** External mandatory return and publisher confirm outcomes correlated.

**Authoritative records and lock order.** outbox_events by message_id.

```mermaid
sequenceDiagram
    participant Tx as Outbox publication completion
    participant DB as MySQL
    Tx->>DB: Begin and lock outbox_events by message_id
    Tx->>DB: Check publishing status, current token and unexpired lease
    DB-->>Tx: Current state and guard result
    alt Allowed
        Tx->>DB: Only routed positive confirm becomes confirmed with confirmed_at
        DB-->>Tx: Commit guarded changes
    else Failed guard
        Tx->>DB: Abort unit and reconcile identity
    end
```

**Boundary and transition.** Check publishing status, current token and unexpired lease. Only routed positive confirm becomes confirmed with confirmed_at. Otherwise set pending with delay or failed and clear claims on every exit.

**Failure and replay.** Lost confirm or stale completion permits republish. Confirmation says nothing about consumer completion.

**Planned test.** Remove routing binding and simulate positive confirm after return.

## T13. Document indexing activation

**Precondition.** Immutable document revision uploaded and indexed outside transaction.

**Authoritative records and lock order.** knowledge_documents then document_versions then knowledge_chunks then processed_messages.

```mermaid
sequenceDiagram
    participant Tx as Document indexing activation
    participant DB as MySQL
    Tx->>DB: Begin and lock knowledge_documents
    Tx->>DB: Verify authorization, parent active, intended newest revision, matching content_hash and all expected vector IDs present
    DB-->>Tx: Current state and guard result
    alt Allowed
        Tx->>DB: Change indexing to ready and switch active_version_id with marker after complete manifest verification
        DB-->>Tx: Commit guarded changes
    else Failed guard
        Tx->>DB: Abort unit and reconcile identity
    end
```

**Boundary and transition.** Verify authorization, parent active, intended newest revision, matching content_hash and all expected vector IDs present. Change indexing to ready and switch active_version_id with marker after complete manifest verification.

**Failure and replay.** Retry stable vector IDs. Reject deleted or superseded revision and reconcile stray external writes.

**Planned test.** Race final chunk, deletion and late older completion.

## T14. AI investigation request and completion

**Precondition.** Incident visible and quota available.

**Authoritative records and lock order.** Request locks tenants, tenant_memberships, incidents, ai_investigations and applicable tenant_usage_windows before outbox_events. Claim locks only ai_investigations. Completion locks tenant_memberships, incidents, ai_investigations, cited knowledge_documents in ascending order, investigation_evidence and processed_messages.

```mermaid
sequenceDiagram
    participant Tx as AI investigation request and completion
    participant DB as MySQL
    participant W as Investigation worker
    participant AI as Private Python service
    Tx->>DB: Begin request and check scope and key
    alt Existing key
        DB-->>Tx: End request with prior identity or conflict
    else New authorized request within quota
        Tx->>DB: Reserve quota and insert pending request and intent
        DB-->>Tx: Commit request
        W->>DB: After dispatch claim running job in short transaction
        DB-->>W: Commit claim and return token
        W->>AI: Request bounded analysis outside SQL
        AI-->>W: Draft and usage or failure
        W->>DB: Begin completion and recheck scope, citations and live token
        alt Current authorized result
            W->>DB: Save evidence, outcome, usage and marker then commit
        else Expired claim or revoked context
            W->>DB: Roll back and discard inaccessible draft
        end
    else Unauthorized or quota exhausted
        Tx->>DB: Roll back without new work
    end
```

**Boundary and transition.** Request transaction checks scoped key and hash then commits pending request and outbox. Separate short claim sets running with token and lease. After external analysis a new transaction rechecks authority, documents and token then commits report, evidence, usage and marker as succeeded or failed.

**Failure and replay.** Replay original request identity. Fence late reports, record unavailable usage as NULL and bound retries. Incident state remains independent.

**Planned test.** Race duplicate requests and revoke a cited revision during inference.

## T15. Document deletion

**Precondition.** Authorized deletion of existing document.

**Authoritative records and lock order.** knowledge_documents then document_versions then outbox_events then audit_logs.

```mermaid
sequenceDiagram
    participant Tx as Document deletion
    participant DB as MySQL
    Tx->>DB: Begin and lock knowledge_documents
    Tx->>DB: Lock document and invalidate active pointer and retrieval eligibility immediately at commit
    DB-->>Tx: Current state and guard result
    alt Allowed
        Tx->>DB: Set deleted and deleted_at with purge intent and audit
        DB-->>Tx: Commit guarded changes
    else Failed guard
        Tx->>DB: Abort unit and reconcile identity
    end
```

**Boundary and transition.** Lock document and invalidate active pointer and retrieval eligibility immediately at commit. Set deleted and deleted_at with purge intent and audit. Later verified cleanup marks versions purged in a separate transaction.

**Failure and replay.** Stable document and revision identify cleanup. Repeated deletion reuses intent. Reconcile late vector writes and retry external purge.

**Planned test.** Crash between visibility change and vector removal then restore stale index.

## Composition and operational limits

T7 and T8 join the caller transaction without nested commits or acquiring an earlier lock twice. Their standalone scheduled variants start with the source. T6 takes rule locks before windows. T9 only emits one effect per scheduled tick. Use a unique summary insert as the batch contribution gate. On a guard miss during finalization roll back all derived rows. A retained completed state and summary prove job completion when a different transport ID arrives. A marker alone never establishes that a different business job succeeded.

Use server UTC time for claims. Renew only with current unexpired token. Reclaim in small pages using separate due and expired scans. Persist finite attempt limits by policy, bounded increasing delays with jitter and terminal reasons. On exhaustion retain inspectable failed work and schedule quarantine. After durable disposition, settle the delivery. If MySQL fails, pause consumption and allow redelivery. V1 requires a durable retry path before acknowledging transient failures. V2 adds controlled dead-letter replay. A publisher never waits inside a row lock. See [failure handling](../architecture/FAILURE_HANDLING.md).

T14 comprises request, claim and terminal transactions. Serialize initial quota reservations on the tenant root before membership and incident locks. For V1 count durable accepted requests within the quota interval. For V2 update tenant_usage_windows in the same transaction. Recheck cited document parents in ascending order before inserting evidence. Refuse stale references even if a report was already computed. Recheck on every read. Missing or unauthorized support yields explicit uncertainty.

All delivery paths assume at-least-once transport. A notification provider or model may complete before the application can record its response. Prefer provider-supported idempotency keys and reconcile provider references before retrying. Do not promise single external delivery or billing.
