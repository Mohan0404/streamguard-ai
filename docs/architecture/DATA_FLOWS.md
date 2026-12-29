# Data flows

Design walkthroughs only. Each heading names the operation. Lifelines identify participants. API, Worker, Scheduler and Relay share TypeScript application logic. DB means MySQL. Every lookup and write is tenant-scoped, including retries. Internal callers use service credentials and revalidate referenced work. Arrows describe ordered actions, not a distributed transaction. See [failure policy](FAILURE_HANDLING.md).

## 1. User authentication (MVP)

User signs in with an existing account.

```mermaid
sequenceDiagram
    Browser->>API: Submit credentials
    API->>DB: Verify account and establish session
    API->>Browser: Return access and refresh capability
    Browser->>API: Select organization
    API->>DB: Check current membership
```

**State and transaction.** Commit session before issuance. DB owns session and membership.

**Failure and recovery.** Reject invalid credentials generically. On response loss repeat sign-in under session policy. Recheck membership on refresh and revoke renewal on logout.

**Expected outcome.** Access limited to authorized scope.

## 2. Producer API-key authentication (MVP)

Copy sender presents an issued key.

```mermaid
sequenceDiagram
    Producer->>API: Send credential and envelope
    API->>DB: Resolve active key and source
    DB->>API: Return bound scope
    API->>API: Compare requested scope
```

**State and transaction.** Read authoritative key binding and recheck eligibility at acceptance.

**Failure and recovery.** Deny revoked keys and foreign sources. If DB unavailable fail closed and retry later without logging secrets.

**Expected outcome.** Machine authorized only for bound source.

## 3. Contract publication (MVP)

Engineer submits a draft for an accessible source.

```mermaid
sequenceDiagram
    Engineer->>API: Publish draft
    API->>API: Check role and schema
    API->>DB: Commit immutable version and audit
    API->>Engineer: Return publication identity
```

**State and transaction.** DB serializes version allocation per contract and stores publication with audit.

**Failure and recovery.** Reject invalid schema. Concurrent conflicting publication must refresh history before retry.

**Expected outcome.** New version exists without changing prior versions.

## 4. Activation and version pinning (MVP)

Authorized editor selects a publication and a new copy arrives.

```mermaid
sequenceDiagram
    Editor->>API: Activate version
    API->>DB: Commit active selection and audit
    Producer->>API: Submit new batch
    API->>DB: Resolve publication and save pin with acceptance
```

**State and transaction.** Activation and acceptance are separate DB transactions. Serialize selection against activation. Proposed explicit published selection overrides default.

**Failure and recovery.** Reject unknown versions. Racing requests see one consistent version. Replays use existing pin even after reactivation.

**Expected outcome.** Immutable reference available for recovery.

## 5. Synchronous processing (MVP)

Authenticated source submits bounded JSON copies.

```mermaid
sequenceDiagram
    Producer->>API: Send copies and retry key
    API->>API: Check envelope and limits
    API->>DB: Commit payload pin key and pending work
    API->>Sandbox: Submit pinned input under hard limits
    Sandbox->>API: Return bounded AJV diagnostics
    API->>DB: Commit results and incident effects
    API->>Producer: Return batch and current status
```

**State and transaction.** Proposed MySQL payload acceptance is one transaction. Final effects and completion use a second guarded transaction.

**Failure and recovery.** Malformed envelope creates no batch. Deadline or crash after acceptance leaves recoverable status. Retry same key.

**Expected outcome.** Illustrative ten orders yield nine valid outcomes and one amount violation.

## 6. Incomplete batch recovery (MVP)

Startup or timer finds unfinished durable work.

```mermaid
sequenceDiagram
    Scheduler->>DB: Claim eligible batch with ownership token
    DB->>Scheduler: Return original payload and pin
    Scheduler->>Scheduler: Reevaluate missing outcomes
    Scheduler->>DB: Commit guarded effects and completion
```

**State and transaction.** DB claim expires separately. Verify current ownership in final transaction and reuse existing effects.

**Failure and recovery.** After another crash reclaim expired claim. Reject stale writer. Exhausted work stays visible for review.

**Expected outcome.** One effective outcome per event without broker or producer retry.

## 7. Asynchronous acceptance (V1 onward)

Authorized new request passes deduplication and bounds.

```mermaid
sequenceDiagram
    Producer->>API: Submit batch
    API->>Storage: Ensure durable payload
    API->>DB: Commit key batch payload reference pin and outbox
    DB->>API: Confirm commit
    API->>Producer: Return accepted and pending
```

**State and transaction.** For DB bytes combine storage with acceptance. For shared objects verify immutable upload first. DB owns acceptance and dispatch intent.

**Failure and recovery.** Failed upload prevents acceptance. Uncertain commit requires same-key reconciliation before cleanup. Unreferenced uploads await safe collection.

**Expected outcome.** Acknowledgment means recoverable work, not validation success.

## 8. Transactional outbox publication (V1)

Committed dispatch intent becomes due.

```mermaid
sequenceDiagram
    Relay->>DB: Claim due intent
    Relay->>Broker: Publish persistent job with mandatory routing
    Broker->>Relay: Report return if unroutable and confirm outcome
    Relay->>DB: Mark dispatched only on routed positive confirm
```

**State and transaction.** Claim and status are separate guarded DB transactions. RabbitMQ owns delivery only.

**Failure and recovery.** Handle returns even with a positive confirm. Lost confirm or crash before status update permits bounded delayed republish with stable identity.

**Expected outcome.** Dispatched or visible pending or failed intent.

## 9. Validation worker (V1)

RabbitMQ delivers a scoped job reference.

```mermaid
sequenceDiagram
    Broker->>Worker: Deliver without automatic acknowledgment
    Worker->>DB: Verify job and load pinned metadata
    Worker->>Storage: Read exact payload
    Worker->>Sandbox: Submit pinned input under hard limits
    Sandbox->>Worker: Return bounded AJV diagnostics
    Worker->>DB: Commit effects completion and processing marker
    Worker->>Broker: Acknowledge committed work
```

**State and transaction.** DB guards job identity and stores outcomes, metric contributions and incident links atomically with completion.

**Failure and recovery.** Transient read faults use delayed retry. After commit a lost acknowledgment leads to duplicate handling.

**Expected outcome.** Durable results independent of AI.

## 10. Duplicate delivery (V1)

A processed logical job is delivered again.

```mermaid
sequenceDiagram
    Broker->>Worker: Redeliver job
    Worker->>DB: Check scoped operation marker
    DB->>Worker: Confirm committed effects
    Worker->>Broker: Acknowledge duplicate
```

**State and transaction.** DB marker and effects share the original transaction. Concurrent attempts serialize on logical operation.

**Failure and recovery.** If prior attempt is unfinished wait or reschedule. Never acknowledge solely because another worker started.

**Expected outcome.** Counts and incident history remain unchanged.

## 11. Quality aggregation (MVP)

Window is due with accepted copies.

```mermaid
sequenceDiagram
    Scheduler->>DB: Load receipt window and completion coverage
    Scheduler->>Scheduler: Compute counts and null ratios
    Scheduler->>DB: Persist scoped evaluation and breach effects
```

**State and transaction.** DB snapshot identifies distinct event positions. Guard window and rule revision on commit.

**Failure and recovery.** Incomplete inputs mark provisional coverage. Recompute after recovery and reconcile differences without adding duplicate breaches.

**Expected outcome.** Two explicit nulls among ten present values yield 20 percent.

## 12. Freshness scheduler (MVP)

A configured source reaches its next check.

```mermaid
sequenceDiagram
    Scheduler->>DB: Read last durable receipt and rule
    Scheduler->>Scheduler: Compare gap to limit
    Scheduler->>DB: Recheck receipt and save evaluation
```

**State and transaction.** DB owns latest receipt and unique scheduled evaluation. Commit breach only if snapshot remains valid.

**Failure and recovery.** On missed tick resume due checks. Concurrent receipt forces reevaluation. Never observed means unknown.

**Expected outcome.** Silent previously active source can breach without new traffic.

## 13. Incident creation and deduplication (MVP)

Validator or monitor records a breach.

```mermaid
sequenceDiagram
    Processor->>Processor: Compute scoped failure fingerprint
    Processor->>DB: Find or create active group
    Processor->>DB: Link distinct evidence and update timeline
```

**State and transaction.** One DB transaction with originating effects guards active group and occurrence identity.

**Failure and recovery.** Concurrent insert conflicts reload winner. Repeat evidence leaves count unchanged.

**Expected outcome.** One active group per matching fingerprint.

## 14. Knowledge indexing (V1)

Engineer uploads permitted document.

```mermaid
sequenceDiagram
    Engineer->>API: Submit authorized document
    API->>DB: Commit durable content reference revision and outbox
    Broker->>Worker: Deliver after relay publication
    Worker->>Python: Extract chunk and embed authorized revision
    Python->>Chroma: Upsert scoped chunks
    Worker->>DB: Confirm current revision and mark ready
    Worker->>Broker: Acknowledge
```

**State and transaction.** DB owns lifecycle. Content must be durable before publication. Vector writes are external. Require successful Python response before readiness.

**Failure and recovery.** Partial index stays hidden. Retry stable chunk identities. Deletion revokes visibility immediately and schedules cleanup even if indexing races.

**Expected outcome.** Only current ready documents qualify.

## 15. AI investigation (V1)

Engineer requests analysis of a visible incident.

```mermaid
sequenceDiagram
    Engineer->>API: Request report
    API->>DB: Reserve quota and save job with outbox
    Broker->>Worker: Deliver after relay publication
    Worker->>Python: Send scoped evidence and allowed revisions
    Python->>Chroma: Retrieve permitted context
    Python->>Provider: Request minimized analysis
    Python->>Worker: Return draft references and usage
    Worker->>DB: Verify access citations and commit report status
    Worker->>Broker: Acknowledge
```

**State and transaction.** DB owns report and history. External calls occur outside transactions. Revalidate document permissions before model submission and display.

**Failure and recovery.** Missing evidence requires explicit uncertainty. Timeout records attempt and bounded retry or failure. Provider costs may recur. No monitoring dependency.

**Expected outcome.** Cited observations, hypotheses and suggested checks only.

## 16. Incident resolution (MVP)

Engineer verifies recovery for an investigating incident.

```mermaid
sequenceDiagram
    Engineer->>API: Submit reason and observed state
    API->>DB: Check role and expected state
    API->>DB: Commit resolution timeline and audit
    API->>Engineer: Return current incident
```

**State and transaction.** DB state transition, reason and audit are atomic.

**Failure and recovery.** Deny Viewer and stale updates. On lost response reload prior transition before retry.

**Expected outcome.** Resolved state attributable to actor and time.

## 17. Dashboard polling and SSE (MVP then V2)

Authorized reader opens a project dashboard.

```mermaid
sequenceDiagram
    Browser->>API: Request scoped snapshot
    API->>DB: Read incident and metric state
    API->>Browser: Return coverage and results
    Browser->>API: Poll or subscribe in V2
    API->>Browser: Send authorized change hint
    Browser->>API: Refresh current snapshot
```

**State and transaction.** DB owns snapshot. SSE is a hint outside write transactions.

**Failure and recovery.** On disconnect back off and reload. Reauthorize subscriptions, close revoked streams and keep polling fallback.

**Expected outcome.** View converges despite missed or reordered hints.
