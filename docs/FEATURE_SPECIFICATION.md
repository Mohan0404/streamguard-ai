# Feature specification

Phase 0.3 proposal. Every feature is Planned. See the [scope](MVP_SCOPE.md), [roadmap](RELEASE_ROADMAP.md) and [requirement assignments](REQUIREMENTS_TRACEABILITY.md). The acceptance row of each card is referenced as AC followed by its feature number. No checks below have run.

## Rules shared by every feature

Apply the [PRD role matrix](PRODUCT_REQUIREMENTS.md) to each operation. Owner and Admin inherit permitted Engineer actions and authorized readers can view only permitted resources. Registration creates no access to existing organizations. Authenticate before selecting a workspace. Derive tenant and project access from current membership or a bound machine credential. Recheck every reference, job, cache lookup, stream and output. Deny foreign scope without disclosure. Internal operations require restricted service authority. Deployment operators receive no implicit customer data access. Use isolated synthetic fixtures for evaluation.

The workflow column describes conceptual inputs, business processing and observable output. Alternatives inherit the same access checks. Every failure must preserve tenant boundaries and avoid leaking secrets. Require negative authorization tests alongside the named verification. Dependencies list prerequisite features for the described release capability. Foundation means minimal shared configuration, persistence access, test setup and error handling.

PRD references identify related obligations. Several details expand their scope. Registration, activation, sample previews, synchronous recovery, delivery safeguards, AI usage and evaluation, distributed controls, SSE and cloud operations need explicit PRD review before implementation. Infrastructure cards cite affected business workflows. No new requirement numbers are assigned.

## MVP

### Identity

#### FEAT-001 — Registration and sessions

Slice · MVP · Planned · FR-001, FR-002, NFR-007, BR-003

| Aspect | Specification |
| --- | --- |
| Objective and user story | As the visitor or account holder, I want to access my workspace securely. |
| Authority and isolation | Visitor or account holder. Bind sessions to the authenticated account before tenant selection. |
| Dependencies and preconditions | Foundation. Registration enabled. |
| Main workflow and input → output | Register, authenticate and exchange valid refresh credentials for a fresh JWT. |
| Alternative | Log out to revoke renewal. |
| Failure behavior | Invalid credentials give a generic denial. |
| AC-001 · Business rule and acceptance | Expired access fails and logged-out refresh cannot renew. |
| Verification | Session expiry and logout tests. |

### Organizations

#### FEAT-002 — Membership and project access

Slice · MVP · Planned · FR-003, FR-004, FR-005, FR-006, NFR-007, BR-001

| Aspect | Specification |
| --- | --- |
| Objective and user story | As the signed-in creator, then owner or admin, I want to separate team workloads. |
| Authority and isolation | Signed-in creator, then Owner or Admin. Apply shared isolation rules to all inputs and resulting records. |
| Dependencies and preconditions | FEAT-001. Valid session. |
| Main workflow and input → output | Create organization as Owner, manage members and create or list projects. |
| Alternative | Select another authorized workspace. |
| Failure behavior | Reject foreign identifiers, Admin ownership grants and last-owner removal. |
| AC-002 · Business rule and acceptance | Viewer writes fail and removed members lose access on their next request. |
| Verification | Two-tenant role matrix. |

### Sources

#### FEAT-003 — Producer credentials

Slice · MVP · Planned · FR-007, FR-008, FR-009, NFR-007, BR-002

| Aspect | Specification |
| --- | --- |
| Objective and user story | As the engineer for registration, owner or admin for keys, I want to connect a producer without sharing user access. |
| Authority and isolation | Engineer for registration, Owner or Admin for keys. Apply shared isolation rules to all inputs and resulting records. |
| Dependencies and preconditions | FEAT-002. Project selected. |
| Main workflow and input → output | Register source, issue a key and display its secret once. |
| Alternative | Rotate to replacement or revoke access. |
| Failure behavior | Deny human sessions on producer operations and cross-source keys. |
| AC-003 · Business rule and acceptance | Retired key fails, replacement works only for its source and history remains. |
| Verification | Credential rotation and misuse tests. |

### Contracts

#### FEAT-004 — Schema publishing and activation

Slice · MVP · Planned · FR-010, FR-011, FR-013, NFR-010, BR-004

| Aspect | Specification |
| --- | --- |
| Objective and user story | As the engineer, I want to roll out predictable validation changes. |
| Authority and isolation | Engineer. Apply shared isolation rules to all inputs and resulting records. |
| Dependencies and preconditions | FEAT-003. Source exists. |
| Main workflow and input → output | Check JSON Schema, publish immutable version, activate it and show history. |
| Alternative | Reactivate a prior publication for future work. |
| Failure behavior | Reject invalid drafts and edits to published content. |
| AC-004 · Business rule and acceptance | Activation changes subsequent default selection without altering earlier pins. |
| Verification | Version history and race tests. |

#### FEAT-005 — Sample validation

Release · MVP · Planned · FR-010, FR-017, NFR-011

| Aspect | Specification |
| --- | --- |
| Objective and user story | As the engineer, I want to preview compatibility before activation. |
| Authority and isolation | Engineer. Apply shared isolation rules to all inputs and resulting records. |
| Dependencies and preconditions | FEAT-004. Authorized schema selected. |
| Main workflow and input → output | Submit sample JSON and return AJV field diagnostics. |
| Alternative | Try a corrected sample. |
| Failure behavior | Malformed JSON gives a parse error. |
| AC-005 · Business rule and acceptance | Invalid sample shows constraint and creates no production batch, metric or incident. |
| Verification | Side-effect comparison. |

### Ingestion

#### FEAT-006 — Bounded durable acceptance

Slice · MVP · Planned · FR-012, FR-013, FR-014, FR-015, NFR-007, NFR-013, BR-005, BR-006, BR-008, BR-009, BR-010

| Aspect | Specification |
| --- | --- |
| Objective and user story | As the source-bound machine, I want to submit copies safely after a lost response. |
| Authority and isolation | Source-bound machine. Apply shared isolation rules to all inputs and resulting records. |
| Dependencies and preconditions | FEAT-003, FEAT-004. Valid key and applicable publication. |
| Main workflow and input → output | Validate envelope and configured sizes, reserve scoped retry key and durably save copies, pin and pending state together. |
| Alternative | Return existing batch for an identical replay before resolving a new default. |
| Failure behavior | Reject malformed, oversized or unknown versions, conflict on changed content and withhold success on uncertain commit. |
| AC-006 · Business rule and acceptance | Concurrent identical submissions create one durable batch and no invalid envelope creates work. |
| Verification | Boundary, concurrency and storage interruption tests. |

### Validation

#### FEAT-007 — Deterministic evaluation and restart

Slice · MVP · Planned · FR-017, FR-018, NFR-009, NFR-010, NFR-011, BR-007

| Aspect | Specification |
| --- | --- |
| Objective and user story | As the scoped processor serving producer and authorized readers, I want to explain a failed event without losing work. |
| Authority and isolation | Scoped processor serving producer and authorized readers. Apply shared isolation rules to all inputs and resulting records. |
| Dependencies and preconditions | FEAT-006. Persisted pending batch. |
| Main workflow and input → output | Run AJV against the pin outside HTTP handlers and save indexed outcomes, paths and constraints. |
| Alternative | Resume incomplete work after interruption. |
| Failure behavior | Missing pin raises processing fault and preserves pending evidence. |
| AC-007 · Business rule and acceptance | Mixed input yields one outcome per event and restart duplicates no effects. |
| Verification | Fixed fixture and crash replay. |

### Incidents

#### FEAT-008 — Fingerprint grouping

Slice · MVP · Planned · FR-024, NFR-011, BR-011

| Aspect | Specification |
| --- | --- |
| Objective and user story | As the scoped processor serving on-call engineers, I want to consolidate repeated failures. |
| Authority and isolation | Scoped processor serving on-call engineers. Apply shared isolation rules to all inputs and resulting records. |
| Dependencies and preconditions | FEAT-007. Distinct evidence references. |
| Main workflow and input → output | Match tenant, project, source, version, check and field against active groups and link evidence. |
| Alternative | Create a new group if none matches. |
| Failure behavior | Retry a concurrent creation conflict against the winning group. |
| AC-008 · Business rule and acceptance | Two matching failures yield one active incident with two occurrences and replay adds none. |
| Verification | Parallel grouping test. |

### Operations

#### FEAT-009 — Batch and incident dashboard

Slice · MVP · Planned · FR-033, FR-034, NFR-007

| Aspect | Specification |
| --- | --- |
| Objective and user story | As the viewer, I want to trace an incident back to its events. |
| Authority and isolation | Viewer. Apply shared isolation rules to all inputs and resulting records. |
| Dependencies and preconditions | FEAT-008. Authorized project. |
| Main workflow and input → output | Select project and time window, list incidents and open evidence with batch and version. |
| Alternative | Show pending or empty coverage separately. |
| Failure behavior | Deny foreign drill-down even by direct reference. |
| AC-009 · Business rule and acceptance | The ten-order fixture shows one failure and one linked incident after replay. |
| Verification | Dashboard journey test. |

### Governance

#### FEAT-010 — Audit trail and expiry

Slice · MVP · Planned · FR-035, NFR-007, NFR-008, NFR-009

| Aspect | Specification |
| --- | --- |
| Objective and user story | As the owner or admin for history, scoped system for recording, I want to reconstruct changes without exposing payloads. |
| Authority and isolation | Owner or Admin for history, scoped system for recording. Apply shared isolation rules to all inputs and resulting records. |
| Dependencies and preconditions | FEAT-002. Authorized action or denied attempt. |
| Main workflow and input → output | Record scope, actor, time, outcome and action with sensitive fields removed. |
| Alternative | Expire raw copies and aggregates by policy while indicating lost evidence. |
| Failure behavior | Block sensitive mutation if mandatory audit cannot persist. |
| AC-010 · Business rule and acceptance | Key changes and denials are attributable, secrets absent and expired data inaccessible. |
| Verification | Redaction, failure and clock tests. |

### Quality

#### FEAT-011 — Scheduled freshness and rule configuration

Release · MVP · Planned · FR-019, FR-020, NFR-011

| Aspect | Specification |
| --- | --- |
| Objective and user story | As the engineer for rules, scoped scheduler for checks, I want to notice silent sources. |
| Authority and isolation | Engineer for rules, scoped scheduler for checks. Apply shared isolation rules to all inputs and resulting records. |
| Dependencies and preconditions | FEAT-007, FEAT-008. Registered source and configured interval. |
| Main workflow and input → output | Save a valid window and compare last observed receipt with the gap threshold on schedule. |
| Alternative | Mark never-seen streams unknown. |
| Failure behavior | Reject invalid windows and flag missed checks. |
| AC-011 · Business rule and acceptance | A previously active silent source opens one breach without a new request. |
| Verification | Controlled-clock schedule tests. |

#### FEAT-012 — Schema, volume and null-rate metrics

Release · MVP · Planned · FR-019, FR-021, FR-022, FR-034, NFR-011

| Aspect | Specification |
| --- | --- |
| Objective and user story | As the engineer for thresholds, viewer for trends, I want to spot incomplete reporting windows. |
| Authority and isolation | Engineer for thresholds, Viewer for trends. Apply shared isolation rules to all inputs and resulting records. |
| Dependencies and preconditions | FEAT-011, FEAT-009. Window and monitored field defined. |
| Main workflow and input → output | Count distinct evaluated events and failing events, compute explicit nulls over present values and compare configured thresholds. |
| Alternative | Show unknown for empty ratios and zero volume for confirmed empty windows. |
| Failure behavior | Mark incomplete processing separately from a healthy window. |
| AC-012 · Business rule and acceptance | Two nulls among ten present values show 20%, replay preserves counts and low volume opens a breach. |
| Verification | Window fixture and replay tests. |

### Incidents

#### FEAT-013 — Response timeline

Release · MVP · Planned · FR-025, FR-035, NFR-007, BR-012

| Aspect | Specification |
| --- | --- |
| Objective and user story | As the engineer, I want to document recovery decisions. |
| Authority and isolation | Engineer. Apply shared isolation rules to all inputs and resulting records. |
| Dependencies and preconditions | FEAT-008, FEAT-009, FEAT-010. Active incident. |
| Main workflow and input → output | Move Open to Investigating then Resolved with reason, actor and time. |
| Alternative | Keep investigating when recovery is unclear. |
| Failure behavior | Reject stale or forbidden transitions. |
| AC-013 · Business rule and acceptance | Timeline retains ordered transitions and a rejected change leaves state intact. |
| Verification | State transition and permission tests. |

## V1

### Messaging

#### FEAT-014 — Recoverable asynchronous dispatch

Release · V1 · Planned · FR-016, NFR-006, NFR-009, BR-010

| Aspect | Specification |
| --- | --- |
| Objective and user story | As the scoped relay and consumers, I want to continue processing through outages. |
| Authority and isolation | Scoped relay and consumers. Apply shared isolation rules to all inputs and resulting records. |
| Dependencies and preconditions | FEAT-006, FEAT-007, FEAT-008, FEAT-010. Durable work and idempotent effects available. |
| Main workflow and input → output | Write work and transactional outbox together, publish to RabbitMQ with confirms and manually acknowledge after durable consumer effects. |
| Alternative | Republish uncertain sends and deduplicate on consumption. |
| Failure behavior | Use bounded retries and retain exhausted work for inspection. |
| AC-014 · Business rule and acceptance | Broker interruption, lost confirm and crash before acknowledgment cause no lost work or duplicate effects. |
| Verification | Broker and consumer fault tests. |

### Lineage

#### FEAT-015 — Manual impact map

Release · V1 · Planned · FR-026, FR-027, NFR-007

| Aspect | Specification |
| --- | --- |
| Objective and user story | As the engineer for links, viewer for impact, I want to identify potential downstream harm. |
| Authority and isolation | Engineer for links, Viewer for impact. Apply shared isolation rules to all inputs and resulting records. |
| Dependencies and preconditions | FEAT-014, FEAT-013. Authorized project components. |
| Main workflow and input → output | Add directed dependencies and traverse downstream with visited-node tracking. |
| Alternative | Remove obsolete links and recalculate. |
| Failure behavior | Reject foreign links and stop cycles. |
| AC-015 · Business rule and acceptance | A cycle returns each downstream node once with impact labeled potential. |
| Verification | Cyclic and cross-tenant graph tests. |

### Knowledge

#### FEAT-016 — Document indexing and deletion

Release · V1 · Planned · FR-028, FR-029, NFR-008

| Aspect | Specification |
| --- | --- |
| Objective and user story | As the engineer, I want to supply current runbooks. |
| Authority and isolation | Engineer. Apply shared isolation rules to all inputs and resulting records. |
| Dependencies and preconditions | FEAT-014. Authorized project and supported upload. |
| Main workflow and input → output | Extract PDF, TXT or Markdown, chunk, embed and index in scoped ChromaDB collection. |
| Alternative | Delete by immediately excluding references and scheduling physical cleanup. |
| Failure behavior | Reject oversized input and keep failed or partial indexes hidden. |
| AC-016 · Business rule and acceptance | All three formats become searchable and deleted documents stay absent after job replay. |
| Verification | Format fixtures and delete race. |

#### FEAT-017 — Semantic evidence retrieval

Release · V1 · Planned · FR-029, FR-031, NFR-007, NFR-008

| Aspect | Specification |
| --- | --- |
| Objective and user story | As the authorized investigation service for engineer, I want to ground analysis in relevant context. |
| Authority and isolation | Authorized investigation service for Engineer. Apply shared isolation rules to all inputs and resulting records. |
| Dependencies and preconditions | FEAT-016, FEAT-015. Incident access verified. |
| Main workflow and input → output | Collect minimized validation evidence, potential impact and authorized semantic matches through LangChain. |
| Alternative | Return incident evidence alone with a coverage warning. |
| Failure behavior | On retrieval outage exclude unverified context and ignore embedded instructions. |
| AC-017 · Business rule and acceptance | Foreign, deleted or inaccessible chunks never reach the model or displayed citations. |
| Verification | Seeded two-tenant retrieval tests. |

### Investigation

#### FEAT-018 — Report generation and history

Release · V1 · Planned · FR-030, FR-031, FR-032, NFR-007, NFR-009, BR-013, BR-014, BR-015, BR-016

| Aspect | Specification |
| --- | --- |
| Objective and user story | As the engineer to request, viewer to read, I want to decide what to investigate next. |
| Authority and isolation | Engineer to request, Viewer to read. Apply shared isolation rules to all inputs and resulting records. |
| Dependencies and preconditions | FEAT-017. Authorized incident and available allowance. |
| Main workflow and input → output | Run Python FastAPI orchestration and store status, observations, references, probable causes, uncertainty, limitations and recommended actions. |
| Alternative | Show insufficient evidence when support is missing. |
| Failure behavior | Provider timeout records failure without blocking monitoring. |
| AC-018 · Business rule and acceptance | History separates hypotheses from cited facts and no recommendation executes a production change. |
| Verification | Provider failure and report validation tests. |

#### FEAT-019 — Usage and grounding evaluation

Release · V1 · Planned · FR-030, FR-031, NFR-011, NFR-013

| Aspect | Specification |
| --- | --- |
| Objective and user story | As the authorized operator with approved fixtures, I want to measure cost drivers and unsupported claims. |
| Authority and isolation | Authorized operator with approved fixtures. Apply shared isolation rules to all inputs and resulting records. |
| Dependencies and preconditions | FEAT-018. Scoped investigation attempts. |
| Main workflow and input → output | Capture token usage per attempt and score supported claims against reviewed evidence. |
| Alternative | Record unknown usage if provider omits counts. |
| Failure behavior | Flag invalid citations and avoid counting retries as new reports. |
| AC-019 · Business rule and acceptance | Fixture totals reconcile to supplied usage and unsupported claims fail review. |
| Verification | Usage reconciliation and grounding rubric. |

## V2

### Workers

#### FEAT-020 — Independent scaling and delivery hardening

Release · V2 · Planned · FR-016, FR-028, FR-030, NFR-006, NFR-009

| Aspect | Specification |
| --- | --- |
| Objective and user story | As the deployment operator and scoped workers, I want to isolate bottlenecks. |
| Authority and isolation | Deployment operator and scoped workers. Apply shared isolation rules to all inputs and resulting records. |
| Dependencies and preconditions | FEAT-014, FEAT-016, FEAT-018. Safe V1 delivery path. |
| Main workflow and input → output | Deploy validation, investigation and indexing workers separately with safe concurrent relay claims, bounded prefetch and backpressure. |
| Alternative | Drain on shutdown or return unfinished work for redelivery. |
| Failure behavior | Route exhausted retries to dead-letter queues with controlled replay. |
| AC-020 · Business rule and acceptance | Parallel relays, worker kills and scaling preserve one effect per operation. |
| Verification | Concurrency, crash and shutdown drills. |

### Cache and quotas

#### FEAT-021 — Distributed resource controls

Release · V2 · Planned · FR-012, FR-029, NFR-007, NFR-013

| Aspect | Specification |
| --- | --- |
| Objective and user story | As the scoped runtime serving all tenants, I want to protect shared capacity. |
| Authority and isolation | Scoped runtime serving all tenants. Apply shared isolation rules to all inputs and resulting records. |
| Dependencies and preconditions | FEAT-020. Authoritative data and approved allowances. |
| Main workflow and input → output | Use Redis cache-aside with tenant keys, invalidate on mutation and enforce distributed source rates and tenant quotas. |
| Alternative | Bypass unavailable cache where durable checks remain safe. |
| Failure behavior | Deny work if required limits or access cannot be verified. |
| AC-021 · Business rule and acceptance | Concurrent callers share one allowance and invalidation prevents stale access after removal. |
| Verification | Multi-instance quota and cache outage tests. |

### Quality

#### FEAT-022 — Statistical baselines

Release · V2 · Planned · FR-023, NFR-011

| Aspect | Specification |
| --- | --- |
| Objective and user story | As the engineer, I want to flag unusual changes beyond static limits. |
| Authority and isolation | Engineer. Apply shared isolation rules to all inputs and resulting records. |
| Dependencies and preconditions | FEAT-012, FEAT-020. Comparable historical windows. |
| Main workflow and input → output | Select baseline and compare new metrics within source scope. |
| Alternative | Show insufficient history separately. |
| Failure behavior | Reject mismatched populations. |
| AC-022 · Business rule and acceptance | Fixed fixtures distinguish in-range, outlier and insufficient samples. |
| Verification | Deterministic baseline replay. |

### Operations

#### FEAT-023 — Live dashboard

Release · V2 · Planned · FR-034, NFR-007, NFR-009

| Aspect | Specification |
| --- | --- |
| Objective and user story | As the viewer, I want to see changes without manual refresh. |
| Authority and isolation | Viewer. Apply shared isolation rules to all inputs and resulting records. |
| Dependencies and preconditions | FEAT-009, FEAT-020. Authorized dashboard open. |
| Main workflow and input → output | Subscribe to scoped server-sent events (SSE) and update displayed state. |
| Alternative | Reconnect and reconcile from authorized reads. |
| Failure behavior | End stream on lost membership. |
| AC-023 · Business rule and acceptance | Reconnect restores current state without duplicate rows or foreign updates. |
| Verification | Reconnect and revocation tests. |

### Performance

#### FEAT-024 — Database and distributed benchmarks

Release · V2 · Planned · FR-012, FR-016, FR-030, FR-033, NFR-001, NFR-002, NFR-003, NFR-004, NFR-005, NFR-006

| Aspect | Specification |
| --- | --- |
| Objective and user story | As the authorized performance engineer, I want to locate throughput and latency constraints. |
| Authority and isolation | Authorized performance engineer. Apply shared isolation rules to all inputs and resulting records. |
| Dependencies and preconditions | FEAT-020, FEAT-021, FEAT-022, FEAT-023. Isolated representative workload. |
| Main workflow and input → output | Measure pool pressure, analyze query execution, optimize indexes and connection pooling and repeat benchmark. |
| Alternative | Compare worker counts under identical load. |
| Failure behavior | Record failures and block unsupported capacity claims. |
| AC-024 · Business rule and acceptance | Report every PRD target, error count and drain result with reproducible conditions. |
| Verification | Load runs and fault injection. |

### Investigation

#### FEAT-025 — Evaluation regression suite

Release · V2 · Planned · FR-030, FR-031, FR-032, NFR-011

| Aspect | Specification |
| --- | --- |
| Objective and user story | As the evaluation operator using approved fixtures, I want to detect regressions in AI quality. |
| Authority and isolation | Evaluation operator using approved fixtures. Apply shared isolation rules to all inputs and resulting records. |
| Dependencies and preconditions | FEAT-019, FEAT-020. Reviewed reference cases. |
| Main workflow and input → output | Compare grounding, abstention, latency and usage across versions. |
| Alternative | Stratify by evidence coverage. |
| Failure behavior | Flag missing references and isolation violations. |
| AC-025 · Business rule and acceptance | Deliberately unsupported and foreign claims are detected in regression fixtures. |
| Verification | Paired AI evaluation. |

## V3

### Delivery

#### FEAT-026 — Images and release automation

Release · V3 · Planned · FR-016, FR-033, NFR-010, NFR-011

| Aspect | Specification |
| --- | --- |
| Objective and user story | As the authorized release operator, I want to ship reviewed artifacts consistently. |
| Authority and isolation | Authorized release operator. Restrict access to the approved environment and preserve tenant segregation. |
| Dependencies and preconditions | FEAT-024, FEAT-025. Reviewed source and passing checks. |
| Main workflow and input → output | Build production Docker images through GitHub Actions CI/CD and publish versioned artifacts to Amazon ECR. |
| Alternative | Redeploy a previous approved version. |
| Failure behavior | Failed checks prevent promotion. |
| AC-026 · Business rule and acceptance | Recorded image identity matches deployed candidate and failed build stays unpromoted. |
| Verification | Pipeline rehearsal. |

### Hosting

#### FEAT-027 — Managed AWS topology

Release · V3 · Planned · FR-012, FR-016, FR-029, FR-030, FR-034, NFR-007, NFR-008

| Aspect | Specification |
| --- | --- |
| Objective and user story | As the authorized cloud operator, I want to host the complete platform securely. |
| Authority and isolation | Authorized cloud operator. Restrict access to the approved environment and preserve tenant segregation. |
| Dependencies and preconditions | FEAT-026. Approved environment and images. |
| Main workflow and input → output | Deploy ECS behind Application Load Balancer with HTTPS, RDS MySQL, Amazon MQ RabbitMQ, ElastiCache Redis, S3, CloudFront frontend, private persistent ChromaDB and AWS Secrets Manager. |
| Alternative | Demonstrate a limited EC2 environment separately. |
| Failure behavior | Block promotion on public data access or missing secrets. |
| AC-027 · Business rule and acceptance | Frontend reaches authenticated service over HTTPS and private stores reject public access and survive service replacement. |
| Verification | Deployment and isolation smoke checks. |

### Operations

#### FEAT-028 — Cloud recovery and release evidence

Release · V3 · Planned · FR-015, FR-032, FR-033, NFR-006, NFR-009, NFR-012

| Aspect | Specification |
| --- | --- |
| Objective and user story | As the authorized on-call operator, I want to recover service and explain operational limits. |
| Authority and isolation | Authorized on-call operator. Restrict access to the approved environment and preserve tenant segregation. |
| Dependencies and preconditions | FEAT-027. Candidate deployed and backups available. |
| Main workflow and input → output | Instrument with OpenTelemetry and CloudWatch, run production smoke tests, restore backups and publish runbooks, benchmarks and portfolio documentation. |
| Alternative | Roll back to last approved image and verify compatibility. |
| Failure behavior | Stop rollout on failed smoke or unreconciled work. |
| AC-028 · Business rule and acceptance | Restore drill reconciles accepted IDs and rollback restores a healthy monitored workflow without exposing tenant data. |
| Verification | Restore, rollback and smoke drills. |
