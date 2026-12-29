# Failure handling

Planned behavior and verification for the [flows](DATA_FLOWS.md). No drills have run. Customer checkout never waits on these recovery paths.

## Recovery policy

- **MVP.** Commit acceptance before processing. At startup and on a timer claim pending or abandoned batches from MySQL. Use expiring ownership with a generation check on writes. Evaluate the pinned bytes again safely. Record attempts, next eligible time and a sanitized reason. No broker required.
- **V1 onward.** Use at-least-once delivery with idempotent business effects. Publish persistent jobs to durable routes. Register a mandatory return handler and correlate returns, confirms and job IDs. A returned publish can still receive a positive confirm. Require routing success and positive confirmation before recording dispatch. A confirm cannot establish consumer completion. See [RabbitMQ acknowledgments](https://www.rabbitmq.com/docs/confirms) and [routing failures](https://www.rabbitmq.com/docs/publishers).
- **Retry ownership.** Sender retries uncertain acceptance with the original key. Relay owns publish retries. Consumers own processing retries. Use persisted attempt and elapsed-time ceilings, increasing delay with jitter and bounded concurrency. Respect provider retry guidance within budget. Exact limits await approval. Never immediately requeue indefinitely.
- **Terminal outcomes.** Invalid business fields are completed observations. Invalid job format or unsupported operations are permanent failures. Persist terminal disposition and quarantine intent before settling failed work. For transient failures commit durable delayed retry intent before settling the original delivery. If persistence fails, stop consumption and allow later redelivery. Acknowledge success only after committing required effects. Keep failed work visible in V1, add managed dead-letter queues and replay tooling in V2. Authorized replay after correction retains business identity and audit history.
- **Operations.** Correlate by opaque scoped identifiers. Exclude secrets and payloads. Alert thresholds and replay permissions remain open. Each row names a planned drill, not a result.

| Failure point | Visible behavior | Persistent state | Recovery | Consistency safeguard | Metric | Planned test |
| --- | --- | --- | --- | --- | --- | --- |
| Invalid envelope before acceptance | Request rejected | No batch | Correct submission | Distinguish invalid event evidence | Rejections by reason | Omit envelope field then send mixed valid envelope |
| API crash during acceptance or processing | Timeout or pending | No commit or recoverable batch | Reconcile key and resume | No second acceptance | Oldest pending age | Kill before and after commit |
| Producer retry after lost reply | Existing status or conflict | Original scoped key and digest | Compare content before new pin | Changed body cannot replace work | Replay and conflict counts | Race identical and changed requests |
| MySQL outage at commit | Unavailable or uncertain | Last committed state | Pause writes and recheck on recovery | Never infer rollback from timeout | Commit errors and pool wait | Interrupt connection during commit |
| Payload upload or read outage | No new acceptance or existing work pending | Possible orphan or pinned reference | Verify exact bytes and retry | Never substitute latest content | Upload failures and missing references | Deny writes then reads |
| RabbitMQ outage | Pending while capacity permits | DB outbox backlog | Resume relay, throttle admissions | Accepted work remains discoverable | Oldest intent and depth | Disconnect broker then drain |
| Relay crash after publish | Delayed processing | Unmarked claim | Reclaim and republish | Stable job identity | Expired claims | Crash before dispatch mark |
| Missing broker binding | Dispatch delayed | Returned intent retained | Repair route then republish | Return overrides confirm | Returned publishes | Remove binding and inspect status |
| Worker crash before commit | Incomplete work | No final marker | Redeliver after connection loss | Roll back partial transaction | Unacknowledged deliveries | Kill mid-write |
| Worker crash after commit before acknowledgment | Result may already appear | Committed marker and effects | Acknowledge redelivery after verification | No repeated counters | Dedup hits | Kill after commit |
| Duplicate delivery on two consumers | One result | Scoped operation marker | Reload winning commit | Serialize effects | Contention and duplicates | Deliver simultaneous copies |
| Poison job at decode | Visible failed work | Quarantine record | Inspect, correct and authorize replay | Never treat as schema evidence | Quarantine count and age | Send unsupported revision |
| Redis unavailable | Slower reads or restricted writes | DB unchanged | Bypass optional cache, deny unverifiable quotas | No stale authorization fallback | Cache failures and DB pressure | Disable cache under quota load |
| Provider timeout or throttling | Investigation delayed or failed | Attempt and usage if known | Bounded delay or terminal status | One report, possible extra provider cost | Timeout rate and tokens | Simulate timeout and rate limit |
| ChromaDB unavailable | Partial context or insufficient evidence | DB document revisions intact | Rebuild from authorized originals | Exclude stale hits | Index lag and query errors | Restore and compare deleted-document exclusion |
| Optional notification outage | Incident visible, delivery failed | Incident and attempt retained | Retry independently if enabled | No incident rollback | Delivery failures | Simulate provider outage |
| Concurrent batch processing | Pending then one result | Claim generation and effects | Reject stale worker | No double aggregation | Stale writes rejected | Expire claim during execution |
| Concurrent publication | Conflict or distinct versions | Immutable history | Reload and resubmit | No overwritten publication | Version conflicts | Race same version |
| Duplicate scheduler tick | Single evaluation | Scoped rule and window identity | Recheck current receipt | No repeated breach | Duplicate ticks | Run two schedulers |
| Overload and backlog | Explicit throttling or pending | Accepted work retained | Bound intake, prefetch and concurrency, drain fairly | Protect existing work and other tenants | Queue age, rejection rate and drain time | Burst one tenant while sampling another |
