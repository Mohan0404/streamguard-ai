# Requirements traceability

## Phase 0.6 database integration assignments

All checks are **Planned**. Each TEST-FR identifier expands the existing scenario with real MySQL integration cases. T numbers refer to the [transaction designs](database/TRANSACTION_DESIGN.md). See the [dictionary](database/DATA_DICTIONARY.md) for exact columns and [indexes](database/INDEXING_STRATEGY.md) for plan checks. Ranges are inclusive.

| Obligations | Features and release | Database responsibility | Planned integration check |
| --- | --- | --- | --- |
| FR-001–006, BR-001, BR-003, NFR-007 | FEAT-001–002 · MVP | users, tenants, tenant_memberships, refresh_sessions, projects | TEST-FR-005 and TEST-FR-002 · T1–2 race owner removal and token reuse |
| FR-007–009, BR-002 | FEAT-003 · MVP | data_sources, api_keys | TEST-FR-008 · T4 reject revoked keys and swapped sources |
| FR-010–011, FR-013, BR-004–005 | FEAT-004–005 · MVP | data_contracts, contract_versions, batch_contract_pins | TEST-FR-013 · T3–4 mixed types, missing coverage, activation race and mismatched version |
| FR-012, FR-014–015, BR-006, BR-008–010, NFR-012 | FEAT-006–007 · MVP onward | ingestion_batches, batch_payloads | TEST-FR-014 · T4–6 race retries, verify receipt stability, reject stale completion |
| FR-017–018, BR-007, NFR-010–011 | FEAT-007 · MVP | batch_validation_summaries, validation_failures | TEST-FR-018 · T6 one invalid position with multiple errors, reject bad pin |
| FR-019–023, FR-034 | FEAT-011–012, FEAT-022 · MVP through V2 | quality_rules, metric_windows | TEST-FR-020 and TEST-FR-022 · T7 and T9 duplicate ticks, partial coverage and ratio reconciliation |
| FR-024–025, FR-033, FR-035, BR-011–012, NFR-009 | FEAT-008–010, FEAT-013 · MVP | incidents, incident_events, audit_logs | TEST-FR-024 · T8 and T10 simultaneous creation, stale resolution and distinct recurrence |
| FR-016, NFR-006 | FEAT-014, FEAT-020 · V1–V2 | outbox_events, processed_messages | TEST-FR-016 · T6 and T11–12 crash after confirm and before acknowledgment |
| FR-026–027 | FEAT-015 · V1 | source_dependencies | TEST-FR-027 · reject self and cross-project edges, terminate cycles |
| FR-028–029, NFR-008 | FEAT-016–017 · V1 | knowledge_documents, document_versions, knowledge_chunks | TEST-FR-029 · T13 and T15 delete during indexing and verify purge |
| FR-030–032, BR-013–016 | FEAT-018–019 · V1 | ai_investigations, investigation_evidence | TEST-FR-031 · T14 reject stale citations and duplicate requests |
| NFR-013, FR-036 | FEAT-021 · V2 quotas, optional notifications unassigned | tenant_usage_windows, notification_deliveries | TEST-NFR-013 and TEST-FR-036 · quota contention and ambiguous provider delivery |
| NFR-001–005 | FEAT-024, FEAT-028 · V2–V3 | Index plans, pools and recovery backlog | TEST-NFR-005 · compare examined rows, lock waits and achieved rates under documented load |

## Phase 0.5 technology cross-reference

Inclusive ranges supplement the original IDs and tests. All entries remain Planned. See [technology rationale](TECH_STACK.md) and [compatibility gates](architecture/DEPENDENCY_STRATEGY.md).

| Requirements and rules | Introduction | Technology responsibility | Related ADRs |
| --- | --- | --- | --- |
| FR-001–009, BR-001–003, NFR-007 | MVP | Node, Fastify, Argon2id, JWT, persistent sessions, scoped keys and SQL authorization | 009, 010, 012 |
| FR-010–015, FR-017–018, BR-004–010, NFR-010–011 | MVP | Zod envelopes, isolated AJV Draft 7, MySQL pins and Drizzle transactions | 006, 008, 011, 012 |
| FR-016, NFR-006, NFR-012 | V1, hardening V2 and restore V3 | amqplib, RabbitMQ outbox and durable markers | 005, 006, 016 |
| FR-019–025, BR-011–012 | MVP, statistical baselines proposed V2 | Shared TypeScript rules, MySQL metrics and incident history | 002, 009, 012 |
| FR-026–032, BR-013–016, NFR-008 | Privacy from MVP, investigation V1 | SQL lineage, Python, FastAPI, ChromaDB and bounded LangChain retrieval | 003, 004, 014, 015 |
| FR-033–035, NFR-009 | MVP, SSE V2, telemetry V3 | React, Vite, TanStack Query, Pino, OpenTelemetry and CloudWatch | 010, 016 |
| FR-036 | Optional backlog | No notification provider selected | 001 |
| NFR-001–005, NFR-013 | MVP bounds, V2 distributed trials, V3 repeat | Redis-compatible quotas, k6 and ECS capacity verification | 013, 016 |

ADR 017 applies across releases. No vendor or library version is an implemented requirement.

## Phase 0.4 architecture cross-reference

Ranges are inclusive. These planned responsibilities supplement the individual register below. Flow numbers refer to [data flows](architecture/DATA_FLOWS.md). Review [module boundaries](SYSTEM_ARCHITECTURE.md) and [failure drills](architecture/FAILURE_HANDLING.md) together. ADR 001 is accepted. ADRs 002–008 are proposed.

| Existing obligations | Responsible area | Flows | ADRs |
| --- | --- | --- | --- |
| FR-001–009, BR-001–003, NFR-007 | Identity, tenant, project and source authority | 1–2 | 003, 007 |
| FR-010–011, BR-004 | Contracts and activation | 3–4 | 003, 007 |
| FR-012–018, BR-005–010, NFR-010–012 | Ingestion, durable recovery, relay and validation | 4–10 | 001, 002, 005, 006, 008 |
| FR-019–025, BR-011–012 | Scheduler, metrics and incident coordination | 11–13, 16 | 003, 006, 007 |
| FR-026–032, BR-013–016, NFR-008 | Mapping, knowledge and isolated AI | 14–15 | 003, 004, 008 |
| FR-033–035, NFR-009 | Dashboard, audit and diagnostics | 3, 16–17 | 002, 003 |
| FR-036 | Optional notification failure isolation | Deferred | 001 |
| NFR-001–006, NFR-013 | Replica budgets, throttling and distributed benchmarks | 7–11, 15, 17 | 002, 004, 005 |

## Original register

All entries refer to the [product requirements](PRODUCT_REQUIREMENTS.md). Modules are conceptual responsibilities. Test IDs reserve future checks. Planned means no implementation or verification result exists. Rules inherit the earliest applicable stage. Release includes Slice obligations.

| ID | Requirement | Priority | Proposed phase | Planned module | Planned test ID | Verification method | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FR-001 | Authenticate human users | Must | Slice | Identity | TEST-FR-001 | Scenario test — Valid credentials start a session and invalid credentials disclose no account details | Planned |
| FR-002 | Expire and revoke sessions | Must | Slice | Sessions | TEST-FR-002 | Scenario test — Expired access fails, valid refresh restores access and logout prevents further refresh | Planned |
| FR-003 | Enforce membership and role checks per action | Must | Slice | Authorization | TEST-FR-003 | Scenario test — Viewer writes and foreign tenant reads fail even with known resource identifiers | Planned |
| FR-004 | Create an organization with an owner | Must | Slice | Organizations | TEST-FR-004 | Scenario test — Creation gives the creator sole initial ownership and an empty tenant workspace | Planned |
| FR-005 | Manage membership and roles | Must | Release | Membership | TEST-FR-005 | Scenario test — Removal blocks subsequent access and attempts to remove the last owner fail | Planned |
| FR-006 | Create and list projects within a tenant | Must | Slice | Projects | TEST-FR-006 | Scenario test — A new project appears only in its organization and excess active projects are refused | Planned |
| FR-007 | Register a producer source under a project | Must | Slice | Sources | TEST-FR-007 | Scenario test — A registered source belongs to one authorized project and foreign project references fail | Planned |
| FR-008 | Issue and revoke source keys | Must | Slice | Credentials | TEST-FR-008 | Scenario test — A key submits only for its own source and fails after revocation | Planned |
| FR-009 | Rotate producer keys | Must | Release | Credentials | TEST-FR-009 | Scenario test — Replacement works for the same source and the retired key fails without losing batch history | Planned |
| FR-010 | Define and check source contracts | Must | Slice | Contracts | TEST-FR-010 | Scenario test — A malformed schema cannot be published and errors identify the invalid location | Planned |
| FR-011 | Publish immutable numbered versions | Must | Slice | Contracts | TEST-FR-011 | Scenario test — Publishing v2 preserves v1 and overwriting either published definition fails | Planned |
| FR-012 | Accept bounded JSON batches of copies | Must | Slice | Ingestion | TEST-FR-012 | Scenario test — Valid envelopes proceed independently of checkout and malformed or oversized requests create no batch | Planned |
| FR-013 | Pin the applicable contract at acceptance | Must | Slice | Ingestion | TEST-FR-013 | Scenario test — A known published version remains attached after a newer publication and unknown versions fail explicitly | Planned |
| FR-014 | Deduplicate requests by source and key | Must | Slice | Idempotency | TEST-FR-014 | Scenario test — Concurrent identical retries produce one batch and changed content under the same key conflicts | Planned |
| FR-015 | Persist accepted work before success | Must | Slice | Persistence | TEST-FR-015 | Scenario test — Restart preserves acknowledged work and failed persistence yields no success | Planned |
| FR-016 | Process accepted work asynchronously with retry | Must | Release | Dispatch | TEST-FR-016 | Scenario test — After a crash pending work resumes and repeat delivery produces one set of effects | Planned |
| FR-017 | Validate each event deterministically against the pinned schema | Must | Slice | Validation | TEST-FR-017 | Scenario test — A mixed batch returns one outcome per event and a repeated evaluation agrees | Planned |
| FR-018 | Retain scoped validation evidence | Must | Slice | Evidence | TEST-FR-018 | Scenario test — Failure identifies batch, event position, version, field path and violated constraint without exposing secrets | Planned |
| FR-019 | Configure source rules with windows and thresholds | Must | Release | Rules | TEST-FR-019 | Scenario test — Invalid windows fail and a saved rule applies only within its configured scope | Planned |
| FR-020 | Evaluate freshness on a schedule | Must | Release | Metrics | TEST-FR-020 | Scenario test — A previously active source breaches after its configured gap with no arrivals and a never-seen source shows unknown | Planned |
| FR-021 | Count events per window | Must | Release | Metrics | TEST-FR-021 | Scenario test — A completed window below its configured minimum records a breach and retries add no counts | Planned |
| FR-022 | Compute field null percentage | Must | Release | Metrics | TEST-FR-022 | Scenario test — Two explicit nulls in ten present values yield 20% and an empty denominator yields unknown | Planned |
| FR-023 | Apply statistical comparisons to quality metrics | Must | Release | Detection | TEST-FR-023 | Scenario test — A fixed baseline fixture flags an outlier, accepts an in-range value and reports insufficient history separately | Planned |
| FR-024 | Open and deduplicate incidents by fingerprint | Must | Slice | Incidents | TEST-FR-024 | Scenario test — Two distinct matching violations share one active incident and a replay adds no occurrence | Planned |
| FR-025 | Control incident transitions and resolution | Must | Release | Incidents | TEST-FR-025 | Scenario test — Authorized transitions retain actor, time and reason and invalid transitions leave state unchanged | Planned |
| FR-026 | Maintain manual dependency links | Must | Release | Lineage | TEST-FR-026 | Scenario test — Authorized users can add and remove links and cross-tenant edges fail | Planned |
| FR-027 | Traverse downstream dependencies | Must | Release | Lineage | TEST-FR-027 | Scenario test — A cyclic graph terminates with each reachable downstream node shown once as potentially affected | Planned |
| FR-028 | Upload and prepare knowledge documents | Must | Release | Documents | TEST-FR-028 | Scenario test — Valid uploads become searchable after preparation and oversized or failed uploads stay unavailable | Planned |
| FR-029 | Restrict retrieval to authorized current documents | Must | Release | Retrieval | TEST-FR-029 | Scenario test — Removed, unauthorized and other-tenant documents never appear in results or prompts | Planned |
| FR-030 | Request a structured incident report | Must | Release | Investigation | TEST-FR-030 | Scenario test — Report separates observations, hypotheses, potential impact and recommended checks without executing actions | Planned |
| FR-031 | Reference evidence and flag gaps | Must | Release | Grounding | TEST-FR-031 | Scenario test — Each observation resolves to authorized evidence and missing support yields an explicit insufficient-evidence finding | Planned |
| FR-032 | Isolate investigation failures | Must | Release | Investigation | TEST-FR-032 | Scenario test — An investigation timeout shows unavailable while a new schema violation still opens an incident | Planned |
| FR-033 | Expose batch results and incident detail to authorized readers | Must | Slice | Operations | TEST-FR-033 | Scenario test — A reader can follow a violation to its incident and pinned contract within the tenant | Planned |
| FR-034 | Display quality trends and incident states | Must | Release | Dashboard | TEST-FR-034 | Scenario test — Project and time filters match fixture counts and distinguish missing observations from healthy values | Planned |
| FR-035 | Record sensitive actions and outcomes | Must | Slice | Audit | TEST-FR-035 | Scenario test — Membership, key, contract, incident, document and investigation changes as available record actor, scope, action, time and outcome without secrets | Planned |
| FR-036 | Send optional incident notifications | Could | Later | Notifications | TEST-FR-036 | Scenario test — A provider failure is visible and leaves the incident accessible | Planned |
| NFR-001 | Meet proposed ingestion response target | Must | Release | Ingestion | TEST-NFR-001 | Distributed load test — Ingestion acknowledgment p95 ≤ 200 ms in the distributed benchmark | Planned |
| NFR-002 | Meet proposed standard read target | Must | Release | Reads | TEST-NFR-002 | Distributed load test — Standard read p95 ≤ 300 ms in the distributed benchmark | Planned |
| NFR-003 | Bound time to deterministic results | Must | Release | Processing | TEST-NFR-003 | Distributed load test — Batch processing p95 ≤ 5 seconds in the distributed benchmark | Planned |
| NFR-004 | Bound investigation wait | Must | Release | Investigation | TEST-NFR-004 | Distributed load test — AI investigation p95 ≤ 30 seconds in the distributed benchmark | Planned |
| NFR-005 | Sustain the proposed distributed load | Must | Release | Capacity | TEST-NFR-005 | Distributed load test — 100 concurrent virtual clients sustain 20 ingestion requests per second with 20 events each for 30 minutes and backlog drains after load | Planned |
| NFR-006 | Limit unexpected failures | Must | Release | Reliability | TEST-NFR-006 | Distributed load test — Unexpected HTTP errors stay below 1% of benchmark requests and acknowledged batches reconcile after drain | Planned |
| NFR-007 | Isolate all tenant operations and secrets | Must | Slice | Isolation | TEST-NFR-007 | Isolation probes | Planned |
| NFR-008 | Minimize sensitive data and enforce expiry | Must | Slice | Privacy | TEST-NFR-008 | Redaction and expiry tests | Planned |
| NFR-009 | Correlate processing outcomes | Must | Slice | Telemetry | TEST-NFR-009 | Trace inspection | Planned |
| NFR-010 | Separate domain checks from integrations | Must | Slice | Boundaries | TEST-NFR-010 | Dependency review | Planned |
| NFR-011 | Support repeatable deterministic tests | Must | Slice | Fixtures | TEST-NFR-011 | Fixture replay | Planned |
| NFR-012 | Recover durable state after disruption | Must | Release | Recovery | TEST-NFR-012 | Restore drill | Planned |
| NFR-013 | Bound per-tenant and per-source consumption | Must | Release | Limits | TEST-NFR-013 | Quota boundary tests | Planned |
| BR-001 | Derive tenant scope from authenticated credentials and verified membership or source binding. Ignore untrusted identity claims. | Must | Slice | Authorization | TEST-BR-001 | Attempt tenant substitution | Planned |
| BR-002 | Restrict each producer API key to its source. | Must | Slice | Credentials | TEST-BR-002 | Submit for another source | Planned |
| BR-003 | Separate human sessions and machine authentication. | Must | Slice | Identity | TEST-BR-003 | Swap credential types | Planned |
| BR-004 | Published versions are immutable. | Must | Slice | Contracts | TEST-BR-004 | Attempt replacement | Planned |
| BR-005 | Retain applicable contract version references on accepted batches. | Must | Slice | Persistence | TEST-BR-005 | Publish during processing | Planned |
| BR-006 | Reject malformed envelopes before acceptance. | Must | Slice | Ingestion | TEST-BR-006 | Omit required envelope data | Planned |
| BR-007 | Record contract-invalid business events as monitoring evidence. | Must | Slice | Evidence | TEST-BR-007 | Submit mixed validity | Planned |
| BR-008 | Duplicate requests within the supported retry window create no duplicate batch. | Must | Slice | Idempotency | TEST-BR-008 | Race identical submissions | Planned |
| BR-009 | Reusing a scoped idempotency key with different content returns a conflict. | Must | Slice | Idempotency | TEST-BR-009 | Alter one event on retry | Planned |
| BR-010 | Persist accepted work durably before acknowledgment. | Must | Slice | Persistence | TEST-BR-010 | Interrupt storage during acceptance | Planned |
| BR-011 | Deduplicate incident creation for matching active failures. | Must | Slice | Incidents | TEST-BR-011 | Race matching violations | Planned |
| BR-012 | Allow only authorized lifecycle transitions. | Must | Release | Incidents | TEST-BR-012 | Attempt an invalid transition | Planned |
| BR-013 | Separate observations from hypotheses in AI reports. | Must | Release | Grounding | TEST-BR-013 | Compare report sections with facts | Planned |
| BR-014 | Explicitly report insufficient evidence for unsupported conclusions. | Must | Release | Grounding | TEST-BR-014 | Remove supporting records | Planned |
| BR-015 | Never execute automatic production remediation. | Must | Release | Investigation | TEST-BR-015 | Inject an instruction to change checkout and verify no action | Planned |
| BR-016 | AI failures must leave deterministic monitoring operational. | Must | Release | Investigation | TEST-BR-016 | Disable AI during validation | Planned |

## Release assignments

Join this table to the original register above by ID. The first feature is the primary assignment. Other features extend or verify the obligation. Target is the first planned acceptance milestone. Original PRD stages are preserved in the register. The proposed phase here reflects actual sequencing, including early reliability controls before later benchmark verification. Dependencies, criteria and verification follow feature order. See [feature cards](FEATURE_SPECIFICATION.md) for full criteria and the [roadmap](RELEASE_ROADMAP.md) for gates. All work remains Planned.

| ID | Feature IDs | Target | Phase | Direct dependencies of mapped features | Acceptance references | Verification | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FR-001 | FEAT-001 | MVP | Slice | Foundation | AC-001 | Session expiry and logout tests | Planned |
| FR-002 | FEAT-001 | MVP | Slice | Foundation | AC-001 | Session expiry and logout tests | Planned |
| FR-003 | FEAT-002 | MVP | Slice | FEAT-001 | AC-002 | Two-tenant role matrix | Planned |
| FR-004 | FEAT-002 | MVP | Slice | FEAT-001 | AC-002 | Two-tenant role matrix | Planned |
| FR-005 | FEAT-002 | MVP | Slice | FEAT-001 | AC-002 | Two-tenant role matrix | Planned |
| FR-006 | FEAT-002 | MVP | Slice | FEAT-001 | AC-002 | Two-tenant role matrix | Planned |
| FR-007 | FEAT-003 | MVP | Slice | FEAT-002 | AC-003 | Credential rotation and misuse tests | Planned |
| FR-008 | FEAT-003 | MVP | Slice | FEAT-002 | AC-003 | Credential rotation and misuse tests | Planned |
| FR-009 | FEAT-003 | MVP | Slice | FEAT-002 | AC-003 | Credential rotation and misuse tests | Planned |
| FR-010 | FEAT-004, FEAT-005 | MVP | Slice | FEAT-003 / FEAT-004 | AC-004, AC-005 | Version history and race tests, Side-effect comparison | Planned |
| FR-011 | FEAT-004 | MVP | Slice | FEAT-003 | AC-004 | Version history and race tests | Planned |
| FR-012 | FEAT-006, FEAT-021, FEAT-024, FEAT-027 | MVP | Slice | FEAT-003 + FEAT-004 / FEAT-020 / FEAT-020 + FEAT-021 + FEAT-022 + FEAT-023 / FEAT-026 | AC-006, AC-021, AC-024, AC-027 | Boundary, concurrency and storage interruption tests, Multi-instance quota and cache outage tests, Load runs and fault injection, Deployment and isolation smoke checks | Planned |
| FR-013 | FEAT-004, FEAT-006 | MVP | Slice | FEAT-003 / FEAT-003 + FEAT-004 | AC-004, AC-006 | Version history and race tests, Boundary, concurrency and storage interruption tests | Planned |
| FR-014 | FEAT-006 | MVP | Slice | FEAT-003 + FEAT-004 | AC-006 | Boundary, concurrency and storage interruption tests | Planned |
| FR-015 | FEAT-006, FEAT-028 | MVP | Slice | FEAT-003 + FEAT-004 / FEAT-027 | AC-006, AC-028 | Boundary, concurrency and storage interruption tests, Restore, rollback and smoke drills | Planned |
| FR-016 | FEAT-014, FEAT-020, FEAT-024, FEAT-026, FEAT-027 | V1 | Release | FEAT-006 + FEAT-007 + FEAT-008 + FEAT-010 / FEAT-014 + FEAT-016 + FEAT-018 / FEAT-020 + FEAT-021 + FEAT-022 + FEAT-023 / FEAT-024 + FEAT-025 / FEAT-026 | AC-014, AC-020, AC-024, AC-026, AC-027 | Broker and consumer fault tests, Concurrency, crash and shutdown drills, Load runs and fault injection, Pipeline rehearsal, Deployment and isolation smoke checks | Planned |
| FR-017 | FEAT-005, FEAT-007 | MVP | Release | FEAT-004 / FEAT-006 | AC-005, AC-007 | Side-effect comparison, Fixed fixture and crash replay | Planned |
| FR-018 | FEAT-007 | MVP | Slice | FEAT-006 | AC-007 | Fixed fixture and crash replay | Planned |
| FR-019 | FEAT-011, FEAT-012 | MVP | Release | FEAT-007 + FEAT-008 / FEAT-011 + FEAT-009 | AC-011, AC-012 | Controlled-clock schedule tests, Window fixture and replay tests | Planned |
| FR-020 | FEAT-011 | MVP | Release | FEAT-007 + FEAT-008 | AC-011 | Controlled-clock schedule tests | Planned |
| FR-021 | FEAT-012 | MVP | Release | FEAT-011 + FEAT-009 | AC-012 | Window fixture and replay tests | Planned |
| FR-022 | FEAT-012 | MVP | Release | FEAT-011 + FEAT-009 | AC-012 | Window fixture and replay tests | Planned |
| FR-023 | FEAT-022 | V2 | Release | FEAT-012 + FEAT-020 | AC-022 | Deterministic baseline replay | Planned |
| FR-024 | FEAT-008 | MVP | Slice | FEAT-007 | AC-008 | Parallel grouping test | Planned |
| FR-025 | FEAT-013 | MVP | Release | FEAT-008 + FEAT-009 + FEAT-010 | AC-013 | State transition and permission tests | Planned |
| FR-026 | FEAT-015 | V1 | Release | FEAT-014 + FEAT-013 | AC-015 | Cyclic and cross-tenant graph tests | Planned |
| FR-027 | FEAT-015 | V1 | Release | FEAT-014 + FEAT-013 | AC-015 | Cyclic and cross-tenant graph tests | Planned |
| FR-028 | FEAT-016, FEAT-020 | V1 | Release | FEAT-014 / FEAT-014 + FEAT-016 + FEAT-018 | AC-016, AC-020 | Format fixtures and delete race, Concurrency, crash and shutdown drills | Planned |
| FR-029 | FEAT-016, FEAT-017, FEAT-021, FEAT-027 | V1 | Release | FEAT-014 / FEAT-016 + FEAT-015 / FEAT-020 / FEAT-026 | AC-016, AC-017, AC-021, AC-027 | Format fixtures and delete race, Seeded two-tenant retrieval tests, Multi-instance quota and cache outage tests, Deployment and isolation smoke checks | Planned |
| FR-030 | FEAT-018, FEAT-019, FEAT-020, FEAT-024, FEAT-025, FEAT-027 | V1 | Release | FEAT-017 / FEAT-018 / FEAT-014 + FEAT-016 + FEAT-018 / FEAT-020 + FEAT-021 + FEAT-022 + FEAT-023 / FEAT-019 + FEAT-020 / FEAT-026 | AC-018, AC-019, AC-020, AC-024, AC-025, AC-027 | Provider failure and report validation tests, Usage reconciliation and grounding rubric, Concurrency, crash and shutdown drills, Load runs and fault injection, Paired AI evaluation, Deployment and isolation smoke checks | Planned |
| FR-031 | FEAT-017, FEAT-018, FEAT-019, FEAT-025 | V1 | Release | FEAT-016 + FEAT-015 / FEAT-017 / FEAT-018 / FEAT-019 + FEAT-020 | AC-017, AC-018, AC-019, AC-025 | Seeded two-tenant retrieval tests, Provider failure and report validation tests, Usage reconciliation and grounding rubric, Paired AI evaluation | Planned |
| FR-032 | FEAT-018, FEAT-025, FEAT-028 | V1 | Release | FEAT-017 / FEAT-019 + FEAT-020 / FEAT-027 | AC-018, AC-025, AC-028 | Provider failure and report validation tests, Paired AI evaluation, Restore, rollback and smoke drills | Planned |
| FR-033 | FEAT-009, FEAT-024, FEAT-026, FEAT-028 | MVP | Slice | FEAT-008 / FEAT-020 + FEAT-021 + FEAT-022 + FEAT-023 / FEAT-024 + FEAT-025 / FEAT-027 | AC-009, AC-024, AC-026, AC-028 | Dashboard journey test, Load runs and fault injection, Pipeline rehearsal, Restore, rollback and smoke drills | Planned |
| FR-034 | FEAT-012, FEAT-009, FEAT-023, FEAT-027 | MVP | Release | FEAT-011 + FEAT-009 / FEAT-008 / FEAT-009 + FEAT-020 / FEAT-026 | AC-012, AC-009, AC-023, AC-027 | Window fixture and replay tests, Dashboard journey test, Reconnect and revocation tests, Deployment and isolation smoke checks | Planned |
| FR-035 | FEAT-010, FEAT-013 | MVP | Slice | FEAT-002 / FEAT-008 + FEAT-009 + FEAT-010 | AC-010, AC-013 | Redaction, failure and clock tests, State transition and permission tests | Planned |
| FR-036 | Unassigned | Optional backlog | Later | Incident delivery policy | PRD FR-036 | Provider failure simulation | Planned |
| NFR-001 | FEAT-024 | V2 | Release | FEAT-020 + FEAT-021 + FEAT-022 + FEAT-023 | AC-024 | Load runs and fault injection | Planned |
| NFR-002 | FEAT-024 | V2 | Release | FEAT-020 + FEAT-021 + FEAT-022 + FEAT-023 | AC-024 | Load runs and fault injection | Planned |
| NFR-003 | FEAT-024 | V2 | Release | FEAT-020 + FEAT-021 + FEAT-022 + FEAT-023 | AC-024 | Load runs and fault injection | Planned |
| NFR-004 | FEAT-024 | V2 | Release | FEAT-020 + FEAT-021 + FEAT-022 + FEAT-023 | AC-024 | Load runs and fault injection | Planned |
| NFR-005 | FEAT-024 | V2 | Release | FEAT-020 + FEAT-021 + FEAT-022 + FEAT-023 | AC-024 | Load runs and fault injection | Planned |
| NFR-006 | FEAT-024, FEAT-014, FEAT-020, FEAT-028 | V2 | Release | FEAT-020 + FEAT-021 + FEAT-022 + FEAT-023 / FEAT-006 + FEAT-007 + FEAT-008 + FEAT-010 / FEAT-014 + FEAT-016 + FEAT-018 / FEAT-027 | AC-024, AC-014, AC-020, AC-028 | Load runs and fault injection, Broker and consumer fault tests, Concurrency, crash and shutdown drills, Restore, rollback and smoke drills | Planned |
| NFR-007 | FEAT-001, FEAT-002, FEAT-003, FEAT-006, FEAT-009, FEAT-010, FEAT-013, FEAT-015, FEAT-017, FEAT-018, FEAT-021, FEAT-023, FEAT-027 | MVP | Slice | Foundation / FEAT-001 / FEAT-002 / FEAT-003 + FEAT-004 / FEAT-008 / FEAT-002 / FEAT-008 + FEAT-009 + FEAT-010 / FEAT-014 + FEAT-013 / FEAT-016 + FEAT-015 / FEAT-017 / FEAT-020 / FEAT-009 + FEAT-020 / FEAT-026 | AC-001, AC-002, AC-003, AC-006, AC-009, AC-010, AC-013, AC-015, AC-017, AC-018, AC-021, AC-023, AC-027 | Session expiry and logout tests, Two-tenant role matrix, Credential rotation and misuse tests, Boundary, concurrency and storage interruption tests, Dashboard journey test, Redaction, failure and clock tests, State transition and permission tests, Cyclic and cross-tenant graph tests, Seeded two-tenant retrieval tests, Provider failure and report validation tests, Multi-instance quota and cache outage tests, Reconnect and revocation tests, Deployment and isolation smoke checks | Planned |
| NFR-008 | FEAT-010, FEAT-016, FEAT-017, FEAT-027 | MVP | Slice | FEAT-002 / FEAT-014 / FEAT-016 + FEAT-015 / FEAT-026 | AC-010, AC-016, AC-017, AC-027 | Redaction, failure and clock tests, Format fixtures and delete race, Seeded two-tenant retrieval tests, Deployment and isolation smoke checks | Planned |
| NFR-009 | FEAT-007, FEAT-010, FEAT-014, FEAT-018, FEAT-020, FEAT-023, FEAT-028 | MVP | Slice | FEAT-006 / FEAT-002 / FEAT-006 + FEAT-007 + FEAT-008 + FEAT-010 / FEAT-017 / FEAT-014 + FEAT-016 + FEAT-018 / FEAT-009 + FEAT-020 / FEAT-027 | AC-007, AC-010, AC-014, AC-018, AC-020, AC-023, AC-028 | Fixed fixture and crash replay, Redaction, failure and clock tests, Broker and consumer fault tests, Provider failure and report validation tests, Concurrency, crash and shutdown drills, Reconnect and revocation tests, Restore, rollback and smoke drills | Planned |
| NFR-010 | FEAT-004, FEAT-007, FEAT-026 | MVP | Slice | FEAT-003 / FEAT-006 / FEAT-024 + FEAT-025 | AC-004, AC-007, AC-026 | Version history and race tests, Fixed fixture and crash replay, Pipeline rehearsal | Planned |
| NFR-011 | FEAT-005, FEAT-007, FEAT-008, FEAT-011, FEAT-012, FEAT-019, FEAT-022, FEAT-025, FEAT-026 | MVP | Release | FEAT-004 / FEAT-006 / FEAT-007 / FEAT-007 + FEAT-008 / FEAT-011 + FEAT-009 / FEAT-018 / FEAT-012 + FEAT-020 / FEAT-019 + FEAT-020 / FEAT-024 + FEAT-025 | AC-005, AC-007, AC-008, AC-011, AC-012, AC-019, AC-022, AC-025, AC-026 | Side-effect comparison, Fixed fixture and crash replay, Parallel grouping test, Controlled-clock schedule tests, Window fixture and replay tests, Usage reconciliation and grounding rubric, Deterministic baseline replay, Paired AI evaluation, Pipeline rehearsal | Planned |
| NFR-012 | FEAT-028 | V3 | Release | FEAT-027 | AC-028 | Restore, rollback and smoke drills | Planned |
| NFR-013 | FEAT-021, FEAT-006, FEAT-019 | V2 | Release | FEAT-020 / FEAT-003 + FEAT-004 / FEAT-018 | AC-021, AC-006, AC-019 | Multi-instance quota and cache outage tests, Boundary, concurrency and storage interruption tests, Usage reconciliation and grounding rubric | Planned |
| BR-001 | FEAT-002 | MVP | Slice | FEAT-001 | AC-002 | Two-tenant role matrix | Planned |
| BR-002 | FEAT-003 | MVP | Slice | FEAT-002 | AC-003 | Credential rotation and misuse tests | Planned |
| BR-003 | FEAT-001 | MVP | Slice | Foundation | AC-001 | Session expiry and logout tests | Planned |
| BR-004 | FEAT-004 | MVP | Slice | FEAT-003 | AC-004 | Version history and race tests | Planned |
| BR-005 | FEAT-006 | MVP | Slice | FEAT-003 + FEAT-004 | AC-006 | Boundary, concurrency and storage interruption tests | Planned |
| BR-006 | FEAT-006 | MVP | Slice | FEAT-003 + FEAT-004 | AC-006 | Boundary, concurrency and storage interruption tests | Planned |
| BR-007 | FEAT-007 | MVP | Slice | FEAT-006 | AC-007 | Fixed fixture and crash replay | Planned |
| BR-008 | FEAT-006 | MVP | Slice | FEAT-003 + FEAT-004 | AC-006 | Boundary, concurrency and storage interruption tests | Planned |
| BR-009 | FEAT-006 | MVP | Slice | FEAT-003 + FEAT-004 | AC-006 | Boundary, concurrency and storage interruption tests | Planned |
| BR-010 | FEAT-006, FEAT-014 | MVP | Slice | FEAT-003 + FEAT-004 / FEAT-006 + FEAT-007 + FEAT-008 + FEAT-010 | AC-006, AC-014 | Boundary, concurrency and storage interruption tests, Broker and consumer fault tests | Planned |
| BR-011 | FEAT-008 | MVP | Slice | FEAT-007 | AC-008 | Parallel grouping test | Planned |
| BR-012 | FEAT-013 | MVP | Release | FEAT-008 + FEAT-009 + FEAT-010 | AC-013 | State transition and permission tests | Planned |
| BR-013 | FEAT-018 | V1 | Release | FEAT-017 | AC-018 | Provider failure and report validation tests | Planned |
| BR-014 | FEAT-018 | V1 | Release | FEAT-017 | AC-018 | Provider failure and report validation tests | Planned |
| BR-015 | FEAT-018 | V1 | Release | FEAT-017 | AC-018 | Provider failure and report validation tests | Planned |
| BR-016 | FEAT-018 | V1 | Release | FEAT-017 | AC-018 | Provider failure and report validation tests | Planned |
