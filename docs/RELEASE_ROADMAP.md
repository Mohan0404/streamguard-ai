# Release roadmap

Phase 0.3 planning draft. No implementation, performance result or release approval is implied.

## Releases and development phases

A release describes a usable product increment. A development phase describes work toward it. Phase 0.1 established the domain, 0.2 drafted requirements and 0.3 proposes scope. Phase 0.4 is reserved for high-level system architecture. The repository defines no later numbered implementation phases. Keep the PRD labels **Slice**, **Release** and **Later** until the owner approves a detailed implementation plan. Release work spans multiple product releases. Slice controls continue to apply throughout.

## Feature distribution and technology sequence

| Release | Objective | New features | Proposed development stage | Prerequisite | Rough effort |
| --- | --- | --- | --- | --- | --- |
| 1 · MVP | Complete non-AI monitoring | FEAT-001–013 (13) | Slice then Release | Approved foundation and scope | 10–16 person-weeks |
| 2 · V1 | Evidence-grounded investigation | FEAT-014–019 (6) | Release | MVP gate and safe messaging before AI workloads | 7–12 person-weeks |
| 3 · V2 | Reliable distributed operation | FEAT-020–025 (6) | Release | V1 gate and repeatable workload fixtures | 7–12 person-weeks |
| 4 · V3 | Production-style cloud operations | FEAT-026–028 (3) | Release | V2 gate, approved cloud budget and access | 5–9 person-weeks |

Estimates are planning hypotheses for one developer familiarizing themselves with the stack, including testing, documentation and review. Exclude external approval delays. Re-estimate after the first complete slice and each fault rehearsal. They are not delivery dates.

## Architecture evolution and delivery order

Use a modular monolith with cohesive business modules. Keep domain checks independent of HTTP so workers can reuse them. A slice is a user outcome spanning layers. Avoid a separate framework or service per slice.

For each slice define backend semantics and authorization first. Deliver required frontend interaction, API behavior, business rules, persistence, failure handling, automated tests and documentation together. For machine-only actions provide observable status through the relevant operator workflow. Record any inapplicable layer in review.

### MVP — observe and resolve

1. Set up only shared configuration, test execution, persistence access, scoped identity and error handling needed by the first journey. Use the [MVP stack](MVP_SCOPE.md).
2. Deliver the [ten-order slice](MVP_SCOPE.md) through FEAT-001–004 and FEAT-006–010. Add audit as soon as protected actions exist. Verify the original pipeline during monitoring outage.
3. Complete membership, credential and publication lifecycle cases and sample preview (FEAT-005). Prove safe rejection, replay, expiry and recovery.
4. Add scheduled and windowed checks (FEAT-011–012), dashboard trends and response timeline (FEAT-013).

**Gate** — Demonstrate one failing copy among ten, stable replay counts, interrupted-work reconciliation, silent-stream detection and authorized resolution. Pass all MVP acceptance checks with bounded synchronous processing.

### V1 — investigate with evidence

1. Introduce RabbitMQ first (FEAT-014). Persist pending work and transactional outbox atomically. Require publisher confirms, safe retry of uncertain publishes, manual acknowledgments after durable effects, idempotent consumers and bounded retries with visible exhausted work from day one. Validate broker loss and crash redelivery before adding AI.
2. Configure manual lineage and downstream traversal (FEAT-015). Prepare and delete PDF, TXT and Markdown knowledge using extraction, chunking, embeddings and ChromaDB (FEAT-016).
3. Introduce the separate Python FastAPI service with LangChain retrieval and orchestration (FEAT-017–018). Assemble scoped evidence, record investigation status and history, and qualify probable causes, uncertainty and recommended actions. Track token usage and evaluate grounding (FEAT-019).

**Gate** — Demonstrate at-least-once delivery with idempotent effects. Require no foreign or removed evidence in prompts or reports, explicit abstention on insufficient evidence, safe provider failure, recorded usage and a reviewed evaluation set. No autonomous remediation or exactly-once delivery claim.

### V2 — harden and measure

1. Scale validation, investigation and knowledge indexing workers independently (FEAT-020). Exercise concurrent outbox relays, duplicate delivery, crash recovery, prefetch, backpressure, bounded retry, dead-letter queues and graceful shutdown.
2. Introduce Redis cache-aside with invalidation, distributed limits and tenant quotas (FEAT-021). Add statistical baselines (FEAT-022, proposed placement) and authorized live dashboard updates via SSE (FEAT-023).
3. Analyze MySQL execution plans, indexes and connection pooling. Run comprehensive concurrency, fault injection and reproducible load tests (FEAT-024). Expand AI regression evaluation (FEAT-025).

**Gate** — Reconcile all accepted work after fault drills. Verify isolation under concurrency, safe quota enforcement, stream revocation and independent worker scaling. Review benchmark results against approved targets. Record deviations and require explicit disposition before promotion.

### V3 — operate in the cloud

1. Build production Docker images with GitHub Actions CI/CD, promote through Amazon ECR and rehearse rollback (FEAT-026).
2. Deploy Amazon ECS behind an Application Load Balancer with HTTPS. Use Amazon RDS MySQL, Amazon MQ RabbitMQ, Amazon ElastiCache Redis, Amazon S3, CloudFront frontend delivery, private persistent ChromaDB and AWS Secrets Manager (FEAT-027).
3. Add CloudWatch monitoring and OpenTelemetry instrumentation. Verify backups, recovery, deployment rollback and production smoke tests. Publish runbooks, measured benchmark conditions and results, limitations and portfolio documentation (FEAT-028).

A lower-cost EC2 demo may precede the managed environment. Identify single-instance failure risks and missing managed components. It cannot satisfy the full V3 gate.

**Gate** — Verify restricted network and secret access, HTTPS, smoke tests, observable failures, restore reconciliation and rollback on the target environment. Review sanitized operational evidence and deployment-specific benchmarks.

## Performance milestones

MVP records bounded fixture behavior. V1 separates durable acknowledgment from processing and measures investigation latency independently. V2 runs the distributed benchmark. V3 repeats it on documented cloud topology.

Carry forward [PRD section 5](PRODUCT_REQUIREMENTS.md) as proposed targets only. Sustain 100 concurrent virtual clients for 30 minutes at 20 ingestion requests per second with 20 events each (400 incoming events per second). Target p95 acknowledgment ≤ 200 ms, standard reads ≤ 300 ms, processing ≤ 5 seconds and AI investigation ≤ 30 seconds. Unexpected HTTP errors must stay below 1% under the proposal.

Record hardware, payload sizes, workload mix, topology, test conditions, warm-up, quota overrides, sample counts, failure rates, provider mode, achieved throughput and backlog drain. Publish deviations. No capacity, SLA or measured result is asserted.

## Scope controls

**Definition of Ready.** Require a business objective, traceable requirements, approved release scope, identified dependencies, authorization and tenant rules, failure scenarios and testable acceptance criteria. Resolve missing PRD coverage or record approved clarification before implementation.

**Definition of Done.** Require successful execution of relevant tests, passing type checks and lint where applicable, verified security and tenant isolation, updated documentation, recorded limitations and completed implementation review. Attach verification evidence. A written feature card alone remains Planned.

## Deferred work

Deployment-aware incident correlation through GitHub webhooks is the preferred optional advanced feature, subject to approval. Keep optional notifications (FR-036), automatic lineage discovery and project-specific RBAC in Later. Exclude inline enforcement, autonomous remediation, Kafka, Kubernetes, Elasticsearch, additional databases, unnecessary microservices and general-purpose observability. No backlog item has a committed release.
