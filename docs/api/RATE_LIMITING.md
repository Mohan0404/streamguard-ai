# Rate limiting and overload

All limits are planning defaults or open policy values. None represent measured capacity.

| Boundary | Scope and measurement | Outcome |
| --- | --- | --- |
| Login, registration, refresh | Independent network, normalized account and session family buckets, generic denials | 429 request_limited with bounded cooldown |
| Human reads and commands | Tenant plus subject and operation class, separate stream connection cap | 429 request_limited |
| Producer HTTP traffic | Proposed 20 requests per second per source across rotated keys, plus pre-authentication network guard | 429 request_limited even on abusive replays |
| Batch shape | 100 events, 1 MiB uncompressed body, 64 KiB per serialized event, all apply | 413 before acceptance. Reject unsupported compression |
| Sustained ingestion | Separate event count and uncompressed byte allowances per source and tenant over configured windows | 429 event_budget or byte_budget |
| Configuration | Proposed ten active projects per tenant and twenty sources per project | 409 capacity_limit until capacity changes |
| Documents | 10 MiB file plus separately bounded multipart overhead and extraction work | 413 on size, 422 on unusable content |
| AI | Proposed twenty accepted investigations per tenant per UTC day, separate provider token, spend and concurrency ceilings | 429 ai_budget on tenant limit. System provider pressure delays queued jobs |
| Service safety | Connection pool, sandbox slots, pending age, disk pressure and broker backlog | 503 overloaded when safe durable intake cannot continue |

MVP uses single-instance bounded buckets with monotonic refill, expiring entries and resource caps. Treat restart as loss of soft counters. Durable budgets require transactional counts or reservations. If strict byte quotas or persistent login throttles are required before V2, approve accounting changes before promising enforcement. Do not infer historical bytes after payload expiry. Never use only an attacker-controlled key as the throttle identity.

Charge request defenses on every attempt. Resolve authorized matching retries before charging new business units. A fresh acceptance and durable reservation must succeed together. V1 serialize daily AI reservations under the tenant lock and count accepted requests, including failed reports. Replays never start a second charged request. V2 uses tenant_usage_windows for durable accounting with the originating mutation. Redis handles distributed short-lived checks with atomic update and expiry. Include tenant, source or actor, policy version and interval in keys.

On Redis failure bypass optional caches within DB capacity. For security-sensitive throttles use a tested conservative shared fallback or deny with 503 dependency_unavailable. Do not multiply the global limit by falling back to independent full-rate replicas. Pause expensive work before starving control reads. Monitor rejection reasons with low-cardinality metrics.

Return Retry-After in integer seconds on 429 and 503, derived from the longest applicable reset or a conservative recovery delay. A 202 may direct polling using the same header. Back off with jitter and a finite deadline. Keep the original key and content across uncertain retries. A rejected request carries no new acceptance guarantee. Do not let monitoring retries stall customer business processing.
