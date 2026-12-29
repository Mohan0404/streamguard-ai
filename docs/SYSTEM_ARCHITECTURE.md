# StreamGuard AI system architecture

Phase 0.4 · Design for review · No deployed capabilities

Use the [C4 views](architecture/C4_MODEL.md) for boundaries, [data flows](architecture/DATA_FLOWS.md) for sequencing and [failure guide](architecture/FAILURE_HANDLING.md) for recovery drills.

## 1. Overview

StreamGuard observes copies from external producers. [ADR 001](adr/001-out-of-band-monitoring.md) keeps monitoring off the customer critical path. A checkout can succeed even if an order amount violates its contract or monitoring is down. StreamGuard must distinguish those two cases. It cannot reject original sales, infer complete coverage from copies or autonomously repair production.

[Requirements](PRODUCT_REQUIREMENTS.md) drive separate access paths (FR-001–009), reproducible evaluation and recovery (FR-010–025), evidence-grounded investigation (FR-026–032) and authorized operations (FR-033–036). Isolation, privacy, diagnosability, maintainability and repeatable tests apply from the first slice (NFR-007–011). Recovery and resource controls (NFR-012–013) constrain acceptance. NFR-001–006 remain distributed benchmark proposals, with no measured results.

Assume bounded JSON, one applicable publication per event type per batch and independent copy delivery. The approved stack limits technology choices. Concrete settings, defaults, migration design and interfaces remain open. No general-purpose telemetry platform or per-module services.

## 2. Architecture style evaluation

| Style | Benefits and consistency | Scaling and deployment | Operational cost and limitations |
| --- | --- | --- | --- |
| Traditional monolith | Simple local calls and transactions | Deploy and scale entire application | Low initial burden, weak boundaries can couple changes and failures |
| Modular monolith | Explicit owners and local transactions across coordinated operations | Shared code with separately started API and worker roles | Moderate burden, requires dependency discipline and database capacity planning |
| Microservices | Independent ownership and release cadence | Scale individual services with independent pipelines | Network failures, distributed coordination and reconciliation increase operational cost |

Choose the modular approach. Moving orchestration from synchronous intake to asynchronous delivery changes scheduling without changing validation semantics. Python warrants isolation because AI dependencies, memory demand and external provider stalls require different resource limits. No other split is justified by current evidence.

## 3. Evolution

| Release | Added architecture |
| --- | --- |
| MVP | React workspace, Fastify modules, MySQL, bounded synchronous validation, durable recovery scan, scheduled freshness and basic polling dashboard |
| V1 | RabbitMQ, transactional outbox, confirms, routing checks, idempotent workers and delayed bounded retries. Manual lineage, Python FastAPI, LangChain, ChromaDB, knowledge indexing and investigations |
| V2 | Multiple API replicas, independently scaled workers, shared payloads, Redis cache and distributed limits, backpressure, dead-letter tooling, concurrency and load testing, SSE |
| V3 | AWS, GitHub Actions CI/CD, CloudWatch, OpenTelemetry, secrets management, restore and rollback drills and documented benchmarks |

These are [release milestones](RELEASE_ROADMAP.md). Phase 0.4 documents them. See [Phase 0.5 stack recommendations](TECH_STACK.md).

## 4. Logical layers

- **Presentation.** React, TypeScript, Tailwind CSS and TanStack Query display authorized state. Fastify and Zod adapt HTTP requests. Broker consumers and timers translate triggers to use cases.
- **Application.** Check credentials and authority, coordinate module operations and transactions, select pinned inputs and control retries. Never hold a database transaction across a model call.
- **Domain.** Evaluate contracts through a deterministic AJV adapter, compute rule results and enforce incident transitions. Accept explicit times and inputs. No HTTP request, queue delivery or AI dependency enters these rules.
- **Infrastructure.** Drizzle and MySQL provide persistence. Messaging, storage, model calls and clocks sit behind adapters where substitution or fault testing matters. Avoid wrapper layers around every pure function.

Entry points call application operations, which invoke domain rules. Infrastructure supplies external capabilities. The same operation must give the same business result for the same pinned input in either runtime. The proposed MVP waits on a terminable local isolation process for customer schema compilation and execution. This safety boundary requires no broker. See [ADR 011](adr/011-validation.md).

## 5. Control and data planes

Human control operations manage identity, tenants, projects, source configuration, credentials, contracts, rules, incident administration and knowledge. Data operations accept copies, validate, aggregate, detect anomalies, generate incidents and run background work. Both start inside one application. A source key cannot change a rule. An operator resolving an incident cannot rewrite its original evidence. Protect administrative access under intake pressure.

## 6. Business module boundaries

Each owner alone changes its authoritative records. Other modules use the listed conceptual operations. Every row inherits tenant scoping, current authorization, redacted diagnostics, correlation and audit of sensitive changes. Deny foreign references before performing effects. The dependency column lists permitted business collaborators beyond shared access and audit checks. No direct writes to another owner's records.

| Module and start | Purpose and public operations | Authoritative records | May consult | Prohibited coupling | Failure response |
| --- | --- | --- | --- | --- | --- |
| Identity · MVP | Register, authenticate, renew and revoke | Accounts and sessions | Own credentials | Producer keys as sessions | Deny generically |
| Tenancy · MVP | Create organization and authorize membership | Organizations, roles and membership | Identity | Request-supplied tenant authority | Deny stale membership |
| Projects · MVP | Create and list workspaces | Project scope and status | Tenancy | Reading foreign projects | Reject invalid scope or quota |
| Data sources · MVP | Register and resolve origin | Source configuration | Projects | Issuing credentials directly | Reject disabled origin |
| API keys · MVP | Issue, rotate, revoke and verify | Key verifier, binding and status | Sources | Human session reuse | Deny revoked key |
| Contracts · MVP | Check, publish, activate and resolve | Definitions, history and active selection | Sources | Mutating published versions | Keep prior selection |
| Ingestion · MVP | Accept, deduplicate and recover copies | Metadata, payload reference, pin and retry identity | Keys, sources, contracts | Waiting for AI or broker on acceptance | Withhold uncertain success |
| Validation · MVP | Evaluate pinned input and expose evidence | Per-event outcomes | Ingestion and contracts | Latest-version substitution or AI | Mark processing fault separately |
| Monitoring and metrics · MVP | Configure rules, aggregate and check silence | Rules, measurements and evaluations | Sources, ingestion, validation | Depending on live traffic for timers | Show unknown or incomplete |
| Incidents · MVP | Group evidence, transition and retrieve | Fingerprints, occurrences and timeline | Validation and monitoring | AI-controlled transitions | Reject stale updates |
| Dependency mapping · V1 | Edit links and traverse impact | Directed project links | Projects and sources | Unverified cross-tenant links | Stop cycles and qualify gaps |
| Knowledge · V1 | Ingest, retrieve and delete documents | Revisions, content references and visibility | Projects and indexing adapter | Trusting index hits alone | Hide incomplete or removed content |
| AI investigations · V1 | Request, verify and read reports | Jobs, usage, citations and report history | Incidents, mapping, knowledge and Python adapter | Production commands or core writes by Python | Record unavailable or insufficient evidence |
| Audit logging · MVP | Record and query accountable actions | Action history | Supplied authorized context | Logging secrets or recursive audit calls | Abort mutation if mandatory record fails |

Application coordination passes committed evidence or same-transaction findings to incident operations. Validation never needs to call back into ingestion transport.

## 7. Runtime boundaries

The browser is an untrusted React client. Fastify hosts REST, authentication and later SSE. API, worker, scheduler and relay share TypeScript domain, application and persistence code. The MVP process hosts scheduled checks and recovery. V1 can combine worker roles in one process. The relay claims committed intents and publishes them. The scheduler claims due work independent of requests. Scale validation, indexing and investigation profiles separately in V2 with bounded concurrency and guarded claims. The private Python service can scale independently and returns untrusted drafts and derived index results.

## 8. Data ownership

MySQL is the authoritative business database for the module records above, including batch status, session revocation, document eligibility and report history. The originating application operation records pending outbox intent there. Relay status describes publication only. Consumers own processing markers committed with effects. RabbitMQ transports references. Redis holds disposable cache entries and operational counters, never sole evidence of entitlement or business usage.

Ingestion and Knowledge own durable bytes or exact version references. Knowledge governs derived embeddings in rebuildable ChromaDB. Reindex only retained, authorized revisions. Python may write derived vectors but has no permission to modify core business records.

## 9. Payload storage decision pending

| Option | Acceptance and recovery | Trade-off |
| --- | --- | --- |
| Bounded MySQL bytes · proposed MVP | Commit bytes with batch, retry identity, pin and pending status | Simple atomic recovery, higher DB and backup growth |
| Local filesystem adapter · alternative | Persist file before DB reference and reconcile missing or orphan files | Simple local experimentation, separate failure windows and host affinity |
| Shared S3 objects · distributed target | Persist versioned bytes before DB acceptance and read from any replica | Supports independent scaling, requires cleanup and access controls |

The brief mentions an earlier filesystem approach. No accepted storage ADR was found. [ADR 008](adr/008-payload-storage.md) requires owner approval. Keep the MVP free of cloud dependencies. V1 can retain bounded shared database bytes pending migration. Document originals also require durable accessible storage before indexing.

For shared objects, authorize first, write a unique tenant-scoped object, verify durability and integrity and retain its exact immutable reference. Then commit metadata, content comparison, contract pin and outbox together in MySQL. Acknowledge only after commit. **MySQL and S3 have no shared transaction.** Reconcile uncertain commits by key. Collect unreferenced versions only after a grace period and a guarded check excluding live uploads, pending transactions and retained references. Protect bytes in transit and at rest, restrict service access, avoid payload logs and expire versions according to approved policy. Escalate conflicts between pending work and deletion deadlines instead of silently extending retention.

## 10. Communication patterns

| Interaction | Authority and protocol | Timeout, retry owner and failure |
| --- | --- | --- |
| REST controls and copies | HTTPS human session or separate machine key | Bound request time. Sender retries uncertain submission with same key, readers reload state |
| Python analysis | Private authenticated HTTPS with scoped task | Worker sets deadline and retry budget. Record partial or failed analysis |
| Background jobs | RabbitMQ AMQP over protected connections with role credentials | Relay handles confirm deadlines. Consumer handles delayed retries and quarantine |
| Scheduled operations | Internal service authority and SQL claims | Scheduler reclaims expired work and detects missed ticks |
| Dashboard updates | Authorized HTTPS SSE stream | Client backs off, reauthorizes and refreshes snapshot after loss |
| Optional deployment webhooks | Future HTTPS authenticated sender and mapped source | Verify origin and replay identity before acceptance. Sender retries under agreed limits. Failure cannot gate monitoring |

## 11. Consistency model

- Scope request keys to tenant and source. Compare content before applying a new default. A matching replay returns original status, changed content conflicts. Concurrent attempts must serialize acceptance. Retention and canonicalization remain open.
- Resolve an immutable publication in the acceptance transaction. Store receipt time and durable pending status. Processing can finish out of order. Guard transitions by current ownership and generation. Never let a late completion revert newer state.
- Commit logical job markers with their effects. Distinguish delivery attempts from event positions and distinct incident occurrences. Dashboard projections and indexing converge eventually. A repeated transport ID alone cannot identify all retries.
- Propose server receipt-time windows for initial volume and freshness. Use latest durable receipt even if processing finishes later. Surface incomplete validation coverage separately. Preserve event occurrence time where permitted. Event-time windows, corrections and late-arrival policy remain future work.

## 12. Stateless replicas

Use shared session and revocation records, shared payloads and DB work claims. A replica may retain transient computations, connections and current SSE clients only. Reconnect to any replica and refresh. Budget connection pools across API, relay, scheduler and worker replicas against MySQL capacity. V2 distributes rate checks through Redis. If a required limit cannot be checked safely, restrict affected intake while allowing independent reads.

## 13. Deployment

```mermaid
flowchart LR
    B[Local React] -->|REST| A[Fastify with timer]
    A -->|MVP| D[(MySQL)]
    D -->|V1 intents| R[Relay]
    R --> Q[RabbitMQ]
    Q --> W[Workers]
    W --> D
    W --> P[Python service]
    P --> C[(ChromaDB)]
    A -.->|V2| K[(Redis)]
```

Start Docker Compose with MySQL and local application processes. Add messaging and AI dependencies for V1, then replicas, shared objects and Redis for V2. A single EC2 demonstration has a shared failure domain and cannot qualify as the managed platform.

The [target deployment diagram](architecture/C4_MODEL.md) places public HTTPS at CloudFront and the load balancer. GitHub Actions publishes images to ECR. Scale private ECS API tasks by request pressure and workers by backlog age within DB and provider budgets. Restrict RDS, Amazon MQ, ElastiCache, private persistent ChromaDB and S3 data access to required roles. Allow controlled outbound model access from Python. Use Secrets Manager and export sanitized OpenTelemetry signals to CloudWatch. Rehearse restore, vector rebuild and rollback before release.

## 14. Risks and verification

| Risk | Impact | Mitigation | Planned evidence |
| --- | --- | --- | --- |
| Shared DB | Pool exhaustion | Bound pools and inspect hot queries | Concurrent load and execution plans |
| Payload growth | Slow restore and higher costs | Size caps, expiry and object migration | Growth model and restore drill |
| Duplicate jobs | Inflated counts | Atomic effect markers | Crash after commit |
| Races | Lost updates | Guard claims and versions | Parallel publication and resolution |
| Backpressure | Resource exhaustion | Admission limits and bounded prefetch | Burst with two tenants |
| Backlog | Delayed detection | Track oldest work and drain capacity | Broker outage recovery |
| Model throttling | Slow reports | Isolate budgets and bound retries | Rate-limit simulation during validation |
| Tenant leakage | Unauthorized evidence | Scope every read, cache key and prompt | Foreign identifier and retrieval probes |
| Stale cache | Revoked access remains | Authoritative rechecks and invalidation | Revoke under load |
| Vector persistence | Lost or obsolete context | Persistent private storage and revision filters | Rebuild after deletion |
| Infrastructure cost | Unsustainable demo | Stage services and review budgets | Compare demo and managed estimates |
| Operational complexity | Slow recovery | Shared code, runbooks and drills | Timed restore and rollback exercises |

## Technical references consulted

[RabbitMQ acknowledgments and confirms](https://www.rabbitmq.com/docs/confirms) and [publisher routing](https://www.rabbitmq.com/docs/publishers) inform the dispatch rules. [AWS transactional outbox guidance](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) describes duplicate risk. [S3 versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html) informs exact references. Version identity alone does not guarantee retention.
