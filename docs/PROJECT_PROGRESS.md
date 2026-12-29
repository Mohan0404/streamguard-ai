# Project progress

## Current phase

**Phase 0.7 — REST API Engineering and API Specification.** Documentation drafted for review. All operations and runtime tests remain planned.

### Phase 0.7 changes

- Created the [API design index](api/API_DESIGN.md), [operation catalogue](api/ENDPOINT_CATALOGUE.md), nine supporting guides and [public](api/openapi.public.yaml) and [private](api/openapi.internal.yaml) OpenAPI 3.1.1 contracts. Updated README, this tracker and agent phase boundaries.
- Proposed 51 MVP operations, 15 additional public and four private V1 operations, and one V2 SSE operation. V3 hardens the same interfaces. FR-036 remains optional. No API implementation or schema changes.
- Approval pending for protected source-key handoff in place of earlier one-time display, activation revision for strong conditional writes, key-list indexing, citation identity, membership enrollment, budgets and authentication details. See [concurrency review](api/IDEMPOTENCY_AND_CONCURRENCY.md). No previous architecture decision was replaced.
- Before implementation review wire compatibility, failed authentication privacy, tenant checks, replay and real dependency tests. The [API test plan](api/API_TEST_PLAN.md) distinguishes static review from runtime evidence.

### Phase 0.6 changes

- Created [database design](DATABASE_DESIGN.md), [ER diagrams](database/ERD.md), [dictionary](database/DATA_DICTIONARY.md), [indexes](database/INDEXING_STRATEGY.md), [transactions](database/TRANSACTION_DESIGN.md) and [retention](database/RETENTION_STRATEGY.md). Added proposed ADRs 018–025 and extended ADR 006. Updated traceability, tracker, README and agent scope.
- Revised the earlier one-version-per-batch assumption in the PRD, MVP scope and architecture to one pin per distinct event type under one source. Proposed HTTP 422 for unregistered types before acceptance. Contract-invalid events still produce evidence. Existing IDs and approved decisions remain intact.
- Proposed 19 MVP tables, eight V1 tables, V2 usage accounting and one optional notification table. The inventory is not a single migration. ADR 008 still requires approval.
- Review cardinalities, payload ceilings, publication selection, freshness timing, claim budgets, email normalization, replay policy, evidence minimization and restoration. Render diagrams, test exact DDL and query plans in a future authorized MySQL environment and exercise concurrency drills. No SQL was executed.

### Phase 0.5 changes

- Created the [stack guide](TECH_STACK.md), [trade-offs](architecture/TECHNOLOGY_TRADEOFFS.md) and [dependency strategy and dated evidence](architecture/DEPENDENCY_STRATEGY.md). Updated traceability, architecture, data flows, README, AGENTS.md and this tracker.
- Extended proposed ADRs 004 and 005. Added proposed ADRs 009–017 covering runtime, framework, validation, SQL, cache, retrieval, investigation, AWS and dependency policy. ADR 001 remains accepted and ADR 008 still requires approval.
- Keep the MVP synchronous and non-AI. The proposed local validation sandbox protects the API event loop without introducing a V1 queue. Retain scalar const for the domain example. V1 adds delivery and AI, V2 adds distributed controls and V3 adds managed deployment.
- Review runtime compatibility, execution budgets, credential policy in Phase 0.8, object retention, managed broker support, Redis licensing and Valkey parity. Evaluate models and vector rebuild behavior before selection. No exact package set, integration tests or benchmarks exist.

### Phase 0.4 changes and review

- Created the [architecture](SYSTEM_ARCHITECTURE.md), [C4 views](architecture/C4_MODEL.md), [17 flows](architecture/DATA_FLOWS.md) and [failure guide](architecture/FAILURE_HANDLING.md). Updated traceability, tracker, README and agent phase references.
- Preserved ADR 001. Proposed [002 modular monolith](adr/002-modular-monolith.md), [003 ownership](adr/003-data-ownership.md), [004 Python isolation](adr/004-python-ai.md), [005 outbox](adr/005-rabbitmq-outbox.md), [006 idempotency](adr/006-idempotency.md), [007 logical planes](adr/007-logical-planes.md) and [008 storage](adr/008-payload-storage.md).
- The V1 outbox direction clarifies the PRD's open dispatch question. V1 includes safe delivery and bounded failure handling before V2 adds scaling and dead-letter tooling. Earlier references to manual lineage follow the V1 roadmap.
- No approved filesystem choice was located. Obtain owner approval for bounded MySQL payloads and later shared objects. Review receipt-time windows, retry horizons, reclaim ownership, document storage, object cleanup, provider privacy and network limits.
- Render diagrams, compare flows with failure drills, approve ADRs and revisit outstanding Phase 0.3 review items. No runtime, cloud validation or benchmark results exist.

### Phase 0.3 changes

- Created [MVP scope](MVP_SCOPE.md), [feature specifications](FEATURE_SPECIFICATION.md) and [release roadmap](RELEASE_ROADMAP.md). Updated the [traceability matrix](REQUIREMENTS_TRACEABILITY.md), this tracker, README, AGENTS.md and domain guide.
- Proposed 13 MVP features for synchronous non-AI monitoring, 6 V1 features for safe asynchronous processing and AI, 6 V2 features for distributed reliability and 3 V3 features for cloud operations. All 28 remain Planned.
- Start with minimal shared infrastructure and the ten-order vertical slice. Deliver authorized interactions, API behavior, persistence, errors, tests and documentation together. Preserve the original checkout path throughout.
- The current brief moves manual lineage and AI to V1 and supersedes the earlier MVP wording. ADR 001 still governs customer independence. The PRD Release label spans multiple increments. No new numbered implementation phases are assumed.
- Defer optional notifications, automatic discovery and project-specific roles. GitHub webhook correlation is the preferred optional extension.

### Phase 0.3 review remaining

Review all feature assignments and acceptance references, render diagrams, walk through replay and interruption cases and approve release gates. Confirm the proposed placement of statistical baselines in V2, synchronous recovery ownership, retry limits, activation policy, cost estimates and cloud budget. Reconcile PRD gaps listed in the feature guide and the earlier open dispatch mechanism with the V1 transactional outbox direction. No architecture phase or implementation has begun.

### Phase 0.2 changes

- Created the [product requirements](PRODUCT_REQUIREMENTS.md) and [traceability matrix](REQUIREMENTS_TRACEABILITY.md). All 36 functional requirements, 13 non-functional requirements and 16 business rules are Planned.
- Updated this tracker and the phase references in the README and agent instructions. All five Phase 0.1 deliverables were present.
- The earlier proposal to define ingestion and tenancy alone is superseded by the owner's broader Phase 0.2 brief. Those topics remain in the requirements. The prior stop at Phase 0.1 has been lifted only for requirements documentation.
- The synchronous slice waits for validation only on the independent copy path. This preserves ADR 001. The distributed release targets at-least-once delivery with idempotent effects.

### Review remaining

Review the role matrix, slice boundary, lifecycle, evidence policy, failure scenarios and test mappings with the owner. Validate provisional limits and benchmark assumptions before adoption. No benchmarks or runtime tests have been run.

## Completed documentation

- [x] [README](../README.md) covers the audience, problem, planned capabilities and target stack.
- [x] [Agent instructions](../AGENTS.md) define working and verification practices.
- [x] [Product domain guide](PRODUCT_DOMAIN.md) explains the event and incident workflow.
- [x] [ADR 001](adr/001-out-of-band-monitoring.md) records the monitoring decision.
- [x] This tracker separates accepted direction from open design work.

## Confirmed decisions

- Build a multi-tenant developer infrastructure SaaS product. Use the target stack listed in the README as planning guidance.
- Monitor out of band through REST submissions of JSON event batches. Customer processing must remain independent of StreamGuard availability.
- Use deterministic validation against versioned contracts and statistical rules for detection. Group related failures into incidents.
- Configure lineage manually in V1. Defer automatic discovery.
- Use AI for evidence interpretation, investigation and recommendations only. Prohibit autonomous changes to customer production systems.
- Exclude Kafka, Kubernetes and unnecessary microservices from the initial scope.
- Separate human access from source-scoped producer credentials. Persist accepted batches durably, pin immutable contract versions and prevent duplicate effects. Reject malformed envelopes and retain business violations as evidence.
- Include tenant-scoped knowledge retrieval, evidence-linked investigations, operational dashboards and audit history in release requirements.

## Pending decisions

Organization-wide roles, one version per event type per batch, incident fingerprints, rule windows, resource defaults and performance targets are proposals. See [requirements sections 10–12](PRODUCT_REQUIREMENTS.md) for assumptions and approval questions. The questions below concern implementation details within the confirmed constraints.

| Area | Questions to resolve |
| --- | --- |
| Tenant security | How will producers authenticate, users obtain access and tenant isolation be verified across storage and AI retrieval? |
| Ingestion | What identifies an event and its contract version? What batch limits, acknowledgment semantics and partial rejection behavior apply? |
| Delivery | How should customers isolate copy submission, bound retries and handle duplicates, late arrivals and missing copies? |
| Contracts | Who owns versions, approves compatibility changes and handles unknown versions? |
| Detection | Which clocks, windows, baselines, minimum sample sizes and thresholds should rules use? |
| Incidents | How should grouping, severity, ownership, state transitions and recovery criteria work? |
| Evidence | Which fields may be retained or sent to AI, for how long, and how should evidence references be verified? |
| Lineage | Who maintains dependencies and verifies that the map remains current? |

## Known limitations

There is no runnable service or verified runtime behavior. The planned monitor cannot block invalid originals or prove delivery from copies alone. Manual lineage may be incomplete. AI hypotheses require human verification.

## Recommended next phase

**Phase 0.8 — Authentication and security design.** Working title only. Wait for explicit owner approval before proceeding.
