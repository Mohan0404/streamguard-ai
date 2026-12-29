# Durable acceptance and asynchronous processing

[Transaction definitions](../database/TRANSACTION_DESIGN.md) and the [failure guide](../architecture/FAILURE_HANDLING.md) govern persistence. Monitoring copy submission must run independently of the customer's original workflow.

| Situation | HTTP result | Meaning |
| --- | --- | --- |
| New MVP batch completes within budget | 201 and Location | One created batch with final status. Invalid business events count as completed checks |
| New MVP batch committed but processing unfinished | 202, Location and Retry-After | Recovery is durable. No broker required |
| New V1 batch or investigation | 202, Location and Retry-After | Durable work and outbox intent exist, even if dispatch has not started |
| Matching request replay or GET poll | 200 and current representation | Read authoritative status. Replays include original Location |
| New document or version | 201 and Location | Resource exists. V1 indexing can still be pending |
| Uncertain or impossible durable acceptance | 503 and Retry-After | Reconcile with same request identity after recovery |

For producer acceptance Location is the source-scoped pollBatch URI. Human readers use getBatch. Investigation Location is getInvestigation under the same tenant, project and incident. Resolve relative URIs against the same HTTPS origin. Never forward credentials to redirects on a different host. Use bounded polling with jitter and stop on terminal status, loss of permission or client deadline.

## Batch lifecycle

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> processing
    processing --> pending : transient failure
    processing --> processing : expired claim replaced
    processing --> completed : committed effects
    processing --> failed : exhausted or permanent
    pending --> failed : unrecoverable work
```

MVP commits durable bytes, pending status, request identity and pins under T4 before bounded AJV evaluation in a terminable local process. A timeout does not undo acceptance. Startup and scheduled T5 scans claim recoverable work with a fresh token. T6 checks current unexpired ownership before committing summary, redacted samples, metric contributions, incident effects and final state. A lost final response is safe to replay. No raw event in a queue or error response.

## V1 delivery boundary

Commit the outbox with acceptance. Publish outside SQL using a stable message identity, mandatory routing checks and publisher confirms. A return defeats a positive confirm. A confirm alone does not establish consumer completion. Uncertain publication may repeat after an expired lease. Consumers recheck references, commit processed_messages with effects and manually acknowledge only after commit. Already completed business jobs cannot contribute twice under a different delivery identity. A crash before commit permits redelivery. A crash afterward requires marker reconciliation. This is at-least-once delivery with idempotent effects.

Use finite attempts and elapsed time budgets, delayed backoff, bounded prefetch and visible terminal quarantine. Persist retry intent or final disposition before settling failed deliveries. Stop consumption on lost storage. Never loop immediate requeues. V2 adds dead-letter tooling, independently scaled workers and shared Redis limits. Stored object mode requires verified shared bytes before the SQL commit. Restrict intake with 503 at backlog limits.

## Investigation and document state

Investigations progress pending → running → succeeded or failed. Transient work may return to pending with a scheduled retry and new claim. T14 revalidates citations, scope and token at completion. A model timeout never changes the incident. A supported abstention is a succeeded report with insufficient_evidence true. An unavailable provider can lead to failed with a safe failure_code. Never auto-execute recommendations.

Document versions move pending → indexing → ready or failed. Only eligible ready versions can be activated. Deletion denies access immediately and later cleanup marks purged. A portal sees neither deleted versions nor stale content. Index failure leaves any prior eligible active version intact.

## Dashboard updates

MVP and V1 use authenticated reads. V2 streamProject is an authorized HTTPS GET with Accept text/event-stream. Send only refresh hints. Use a bearer-capable streaming client rather than putting tokens in URLs. Drop revoked subscriptions, reconnect with jitter and reload the scoped dashboard after disconnect. Hints can be lost or repeated. No replay log or durable notification delivery is promised. V3 verifies proxy buffering, timeouts and revocation across replicas. See the [HTML event-stream standard](https://html.spec.whatwg.org/multipage/server-sent-events.html).

## Health probes

getLiveness returns 200 with status live when the process can respond. It must not wait for downstream systems. getReadiness returns 200 with status ready only when the replica can safely serve its core role, including bounded MySQL access and acceptance capacity. Return 503 while draining or when a required dependency is unavailable. Keep optional AI failure independent of ingestion readiness. A broker outage can be tolerated only while durable intent storage has capacity. Probe bodies reveal no topology or exception details. Verify the managed load balancer can use the chosen restricted probe mechanism before deployment.
