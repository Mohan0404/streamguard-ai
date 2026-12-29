# StreamGuard AI product requirements

Phase 0.2 · Draft for review · All capabilities planned

See the [domain walkthrough](PRODUCT_DOMAIN.md), [monitoring decision](adr/001-out-of-band-monitoring.md) and [verification matrix](REQUIREMENTS_TRACEABILITY.md). This document defines observable outcomes. It leaves storage layouts, endpoints and deployment design open.

## 1. Product overview

StreamGuard AI is a multi-tenant developer infrastructure SaaS product. Its vision is to help teams trace an unreliable business metric back to the event change that may explain it. Checkout can succeed while a string order total breaks revenue reporting. Responders need to know what changed, who might be affected and what evidence to check next.

Business objectives are to shorten detection and investigation time, consolidate repetitive failures and preserve customer control of production. The release covers organization and project access, authenticated event copies, versioned contracts, quality monitoring, incidents, manual dependencies, knowledge-assisted investigation and operational dashboards.

The customer owns original delivery and remediation. Exclude inline enforcement, automatic lineage discovery, autonomous fixes, general infrastructure monitoring and guarantees about unobserved events. Kafka, Kubernetes and unnecessary service splits remain outside initial scope.

## 2. User personas

| Actor | Problem | Goal | Useful capability |
| --- | --- | --- | --- |
| Backend engineer | Serializer changes break readers | Locate the incompatible field | Pinned schemas and validation evidence |
| Data engineer | Reports silently lose rows | Identify incomplete windows | Freshness, volume, null rates and lineage |
| SRE or DevOps engineer | Retries obscure the scale of a failure | Triage once and confirm recovery | Grouped incidents and operational history |
| Engineering manager | Impact and response ownership are unclear | Prioritize affected teams | Dashboard trends and incident status |
| External machine producer | Copy submission times out | Retry safely without blocking checkout | Source key and request idempotency |

## 3. Conceptual domain model

| Concept | Meaning |
| --- | --- |
| User | Human identity that can belong to several organizations |
| Tenant | Organization forming the authorization and data boundary |
| Membership | User's role within one tenant |
| Project | Tenant workspace grouping related streams and knowledge |
| Data source | Registered origin of event copies within a project |
| API key | Revocable machine credential scoped to a source |
| Data contract | Named expectations for a source's events |
| Contract version | Published immutable definition used for evaluation |
| Event batch | Group of copies submitted together and associated with a version |
| Validation result | Per-event outcome with evidence of any failed checks |
| Quality rule | Configured condition over observed data |
| Quality metric | Measured value with scope and observation window |
| Incident | Managed group of related violations |
| Dependency | Directed relationship to a downstream component |
| Knowledge document | Customer-supplied investigation reference |
| AI investigation | Evidence-based analysis of one incident |
| Audit log | Tenant-scoped history of accountable actions |

```mermaid
flowchart TD
    User --> Membership
    Membership --> Tenant
    Tenant --> Project
    Tenant --> Audit[Audit log]
    Project --> Source[Data source]
    Source --> Key[API key]
    Source --> Contract[Data contract]
    Contract --> Version[Contract version]
    Source --> Batch[Event batch]
    Batch -->|pins| Version
    Batch --> Result[Validation result]
    Batch --> Metric[Quality metric]
    Rule[Quality rule] -->|evaluates| Metric
    Source --> Rule
    Result -->|violations| Incident
    Rule -->|breaches| Incident
    Source --> Dependency
    Dependency --> Downstream[Downstream component]
    Project --> Document[Knowledge document]
    Document --> Analysis[AI investigation]
    Incident --> Analysis
```

## 4. Functional requirements

**Slice** means mandatory for the first synchronous backend path from source registration through incident evidence. **Release** adds mandatory capabilities for the complete production-style release, including distributed processing. Slice obligations continue as modules appear. **Later** denotes optional work. These are proposed delivery stages, independent of documentation phase numbers.

MoSCoW uses Must, Should, Could and Won't for this release. Mandatory items are Must, optional notifications are Could and section 1 exclusions are Won't. No Should items are currently assigned. Test examples and design choices below are proposals for review.

### Identity and access management

| ID | Requirement | Business justification | Priority | Proposed phase | Acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| FR-001 | Authenticate human users | Protect interactive access | Must | Slice | Valid credentials start a session and invalid credentials disclose no account details |
| FR-002 | Expire and revoke sessions | Limit stolen credential use | Must | Slice | Expired access fails, valid refresh restores access and logout prevents further refresh |
| FR-003 | Enforce membership and role checks per action | Prevent unauthorized changes | Must | Slice | Viewer writes and foreign tenant reads fail even with known resource identifiers |

### Tenant and project management

| ID | Requirement | Business justification | Priority | Proposed phase | Acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| FR-004 | Create an organization with an owner | Establish accountability | Must | Slice | Creation gives the creator sole initial ownership and an empty tenant workspace |
| FR-005 | Manage membership and roles | Support team changes | Must | Release | Removal blocks subsequent access and attempts to remove the last owner fail |
| FR-006 | Create and list projects within a tenant | Separate monitored workloads | Must | Slice | A new project appears only in its organization and excess active projects are refused |

### Data source management

| ID | Requirement | Business justification | Priority | Proposed phase | Acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| FR-007 | Register a producer source under a project | Attribute observations | Must | Slice | A registered source belongs to one authorized project and foreign project references fail |
| FR-008 | Issue and revoke source keys | Isolate machine writes | Must | Slice | A key submits only for its own source and fails after revocation |
| FR-009 | Rotate producer keys | Replace exposed credentials | Must | Release | Replacement works for the same source and the retired key fails without losing batch history |

### Data contract registry

| ID | Requirement | Business justification | Priority | Proposed phase | Acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| FR-010 | Define and check source contracts | Avoid unusable validation rules | Must | Slice | A malformed schema cannot be published and errors identify the invalid location |
| FR-011 | Publish immutable numbered versions | Reproduce historical decisions | Must | Slice | Publishing v2 preserves v1 and overwriting either published definition fails |

### Event ingestion

| ID | Requirement | Business justification | Priority | Proposed phase | Acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| FR-012 | Accept bounded JSON batches of copies | Protect the original pipeline | Must | Slice | Valid envelopes proceed independently of checkout and malformed or oversized requests create no batch |
| FR-013 | Pin the applicable contract at acceptance | Prevent validation drift | Must | Slice | A known published version remains attached after a newer publication and unknown versions fail explicitly |
| FR-014 | Deduplicate requests by source and key | Make retries safe | Must | Slice | Concurrent identical retries produce one batch and changed content under the same key conflicts |
| FR-015 | Persist accepted work before success | Prevent silent loss | Must | Slice | Restart preserves acknowledged work and failed persistence yields no success |
| FR-016 | Process accepted work asynchronously with retry | Survive worker interruptions | Must | Release | After a crash pending work resumes and repeat delivery produces one set of effects |

### Validation engine

| ID | Requirement | Business justification | Priority | Proposed phase | Acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| FR-017 | Validate each event deterministically against the pinned schema | Separate bad data from transport faults | Must | Slice | A mixed batch returns one outcome per event and a repeated evaluation agrees |
| FR-018 | Retain scoped validation evidence | Explain a failed check | Must | Slice | Failure identifies batch, event position, version, field path and violated constraint without exposing secrets |

### Data-quality monitoring

| ID | Requirement | Business justification | Priority | Proposed phase | Acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| FR-019 | Configure source rules with windows and thresholds | Adapt to traffic patterns | Must | Release | Invalid windows fail and a saved rule applies only within its configured scope |
| FR-020 | Evaluate freshness on a schedule | Detect silent streams | Must | Release | A previously active source breaches after its configured gap with no arrivals and a never-seen source shows unknown |
| FR-021 | Count events per window | Detect volume shifts | Must | Release | A completed window below its configured minimum records a breach and retries add no counts |
| FR-022 | Compute field null percentage | Detect incomplete data | Must | Release | Two explicit nulls in ten present values yield 20% and an empty denominator yields unknown |
| FR-023 | Apply statistical comparisons to quality metrics | Identify unusual changes | Must | Release | A fixed baseline fixture flags an outlier, accepts an in-range value and reports insufficient history separately |

### Incident management

| ID | Requirement | Business justification | Priority | Proposed phase | Acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| FR-024 | Open and deduplicate incidents by fingerprint | Reduce alert noise | Must | Slice | Two distinct matching violations share one active incident and a replay adds no occurrence |
| FR-025 | Control incident transitions and resolution | Preserve response history | Must | Release | Authorized transitions retain actor, time and reason and invalid transitions leave state unchanged |

### Data lineage

| ID | Requirement | Business justification | Priority | Proposed phase | Acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| FR-026 | Maintain manual dependency links | Record downstream context | Must | Release | Authorized users can add and remove links and cross-tenant edges fail |
| FR-027 | Traverse downstream dependencies | Prioritize checks | Must | Release | A cyclic graph terminates with each reachable downstream node shown once as potentially affected |

### Knowledge base

| ID | Requirement | Business justification | Priority | Proposed phase | Acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| FR-028 | Upload and prepare knowledge documents | Supply investigation context | Must | Release | Valid uploads become searchable after preparation and oversized or failed uploads stay unavailable |
| FR-029 | Restrict retrieval to authorized current documents | Avoid stale or foreign evidence | Must | Release | Removed, unauthorized and other-tenant documents never appear in results or prompts |

### AI investigation

| ID | Requirement | Business justification | Priority | Proposed phase | Acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| FR-030 | Request a structured incident report | Focus responder attention | Must | Release | Report separates observations, hypotheses, potential impact and recommended checks without executing actions |
| FR-031 | Reference evidence and flag gaps | Avoid unsupported diagnoses | Must | Release | Each observation resolves to authorized evidence and missing support yields an explicit insufficient-evidence finding |
| FR-032 | Isolate investigation failures | Keep monitoring available | Must | Release | An investigation timeout shows unavailable while a new schema violation still opens an incident |

### Dashboard and operational features

| ID | Requirement | Business justification | Priority | Proposed phase | Acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| FR-033 | Expose batch results and incident detail to authorized readers | Verify the first workflow | Must | Slice | A reader can follow a violation to its incident and pinned contract within the tenant |
| FR-034 | Display quality trends and incident states | Support triage | Must | Release | Project and time filters match fixture counts and distinguish missing observations from healthy values |
| FR-035 | Record sensitive actions and outcomes | Support accountability | Must | Slice | Membership, key, contract, incident, document and investigation changes as available record actor, scope, action, time and outcome without secrets |
| FR-036 | Send optional incident notifications | Reach off-duty dashboard users | Could | Later | A provider failure is visible and leaves the incident accessible |

## 5. Non-functional requirements

### Proposed distributed benchmark

All numerical performance goals are engineering proposals awaiting measurement. No measured capacity, guarantee or commercial SLA is asserted. Run a sustained 30-minute measurement with 100 concurrent virtual clients and 20 ingestion requests per second across sources, each carrying 20 events. This offers **400 incoming events per second**. Report achieved acceptance and completion rates separately.

Before testing, publish hardware, payload sizes and distributions, workload mix including read and AI frequencies, tenant split, deployment topology, software versions, test conditions, warm-up, quota settings and provider behavior. Identify simulated dependencies. Avoid unintended quota throttling and report any overrides. Count unexpected HTTP failures and timeouts against all attempted requests. Document expected negative probes separately.

Measure client request to acknowledgment, client request to standard read completion (incident list and detail), durable acceptance to persisted validation and incident effects, and investigation request to available report. Report p95 by operation with sample counts, failures, queue depth and drain time. Never infer AI latency from deterministic processing.

### Performance

| ID | Requirement | Business justification | Priority | Proposed phase | Acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| NFR-001 | Meet proposed ingestion response target | Keep sender backlog bounded | Must | Release | Ingestion acknowledgment p95 ≤ 200 ms in the distributed benchmark |
| NFR-002 | Meet proposed standard read target | Keep triage responsive | Must | Release | Standard read p95 ≤ 300 ms in the distributed benchmark |
| NFR-003 | Bound time to deterministic results | Surface faults promptly | Must | Release | Batch processing p95 ≤ 5 seconds in the distributed benchmark |
| NFR-004 | Bound investigation wait | Support timely decisions | Must | Release | AI investigation p95 ≤ 30 seconds in the distributed benchmark |

### Scalability

| ID | Requirement | Business justification | Priority | Proposed phase | Acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| NFR-005 | Sustain the proposed distributed load | Plan deployment capacity | Must | Release | 100 concurrent virtual clients sustain 20 ingestion requests per second with 20 events each for 30 minutes and backlog drains after load |

### Reliability

| ID | Requirement | Business justification | Priority | Proposed phase | Acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| NFR-006 | Limit unexpected failures | Protect monitoring continuity | Must | Release | Unexpected HTTP errors stay below 1% of benchmark requests and acknowledged batches reconcile after drain |

### Security

| ID | Requirement | Business justification | Priority | Proposed phase | Acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| NFR-007 | Isolate all tenant operations and secrets | Prevent disclosure | Must | Slice | Two-tenant probes across available reads, writes, jobs, caches and retrieval expose no foreign records or secrets |

### Privacy

| ID | Requirement | Business justification | Priority | Proposed phase | Acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| NFR-008 | Minimize sensitive data and enforce expiry | Limit exposure | Must | Slice | Seeded secrets are absent from logs and prompts and expired raw events and metrics are inaccessible under the configured policy |

### Observability

| ID | Requirement | Business justification | Priority | Proposed phase | Acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| NFR-009 | Correlate processing outcomes | Locate failures | Must | Slice | Operators trace a test batch from receipt to result or failure and distinguish retries without logging payloads |

### Maintainability

| ID | Requirement | Business justification | Priority | Proposed phase | Acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| NFR-010 | Separate domain checks from integrations | Contain change risk | Must | Slice | Review confirms schema evaluation can run without messaging, AI or UI dependencies |

### Testability

| ID | Requirement | Business justification | Priority | Proposed phase | Acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| NFR-011 | Support repeatable deterministic tests | Detect regressions | Must | Slice | Fixed inputs, clock and rules reproduce outcomes across two isolated runs |

### Recoverability

| ID | Requirement | Business justification | Priority | Proposed phase | Acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| NFR-012 | Recover durable state after disruption | Preserve accepted work | Must | Release | A restore drill reconciles acknowledged identifiers against recovered results and pending work and reports gaps and recovery duration |

### Resource consumption

| ID | Requirement | Business justification | Priority | Proposed phase | Acceptance criteria |
| --- | --- | --- | --- | --- | --- |
| NFR-013 | Bound per-tenant and per-source consumption | Prevent noisy neighbors | Must | Release | At-limit traffic succeeds, excess is refused without extra work and a second tenant retains its own allowance |

## 6. Business rules

| ID | Rule |
| --- | --- |
| BR-001 | Derive tenant scope from authenticated credentials and verified membership or source binding. Ignore untrusted identity claims. |
| BR-002 | Restrict each producer API key to its source. |
| BR-003 | Separate human sessions and machine authentication. |
| BR-004 | Published versions are immutable. |
| BR-005 | Retain applicable contract version references on accepted batches. |
| BR-006 | Reject malformed envelopes before acceptance. |
| BR-007 | Record contract-invalid business events as monitoring evidence. |
| BR-008 | Duplicate requests within the supported retry window create no duplicate batch. |
| BR-009 | Reusing a scoped idempotency key with different content returns a conflict. |
| BR-010 | Persist accepted work durably before acknowledgment. |
| BR-011 | Deduplicate incident creation for matching active failures. |
| BR-012 | Allow only authorized lifecycle transitions. |
| BR-013 | Separate observations from hypotheses in AI reports. |
| BR-014 | Explicitly report insufficient evidence for unsupported conclusions. |
| BR-015 | Never execute automatic production remediation. |
| BR-016 | AI failures must leave deterministic monitoring operational. |

## 7. Proposed authorization model

Roles apply organization-wide. Project-specific RBAC is deferred. A human needs active membership for the selected organization. A machine can only submit copies for its bound source. Deny unspecified actions. Manage includes read and authorized changes subject to immutability and lifecycle rules.

| Capability | Owner | Admin | Engineer | Viewer | External producer |
| --- | --- | --- | --- | --- | --- |
| Organization settings | Manage | Read | Read | Read | None |
| Members | Manage | Manage non-owners only | None | None | None |
| Projects | Manage | Manage | Read | Read | None |
| Sources | Manage | Manage | Manage | Read | None |
| API keys | Manage | Manage | None | None | None |
| Contracts | Manage | Manage | Manage | Read | None |
| Submit copies | None | None | None | None | Own source |
| Quality rules | Manage | Manage | Manage | Read | None |
| Incidents | Manage | Manage | Manage | Read | None |
| Dependencies | Manage | Manage | Manage | Read | None |
| Knowledge documents | Manage | Manage | Manage | Read | None |
| AI investigations | Run and read | Run and read | Run and read | Read | None |
| Dashboards | Read | Read | Read | Read | None |
| Audit logs | Read | Read | None | None | None |

Only an owner may grant ownership. Key management permits showing a newly issued secret once and reading metadata thereafter. A user may create a new organization before membership exists there.

## 8. Use cases

The following flows propose observable behavior for review. Each row assumes authorized scope unless the failure explicitly tests access.

| Use case and actor | Trigger | Preconditions | Main flow | Alternative | Failure | Postcondition |
| --- | --- | --- | --- | --- | --- | --- |
| Organization onboarding · User | Start workspace | Signed in | Supply organization details, create tenant, assign owner | Join an existing tenant via authorized membership | Invalid details leave no partial tenant | Active membership |
| Project creation · Admin | Monitor checkout | Active tenant | Name project, check quota, save | Select existing project | Limit reached blocks creation | Project visible in tenant |
| Source registration · Engineer | Connect checkout | Project exists | Identify producer, register source | Reuse known registration | Foreign project denied | Scoped source ready for setup |
| API key generation · Admin | Enable submissions | Registered source | Issue credential, reveal once, record issuance | Rotate an existing key | Unauthorized request reveals nothing | Active source credential |
| Contract publication · Engineer | Define order expectations | Source exists | Check draft, publish version | Publish revised version | Invalid schema leaves prior version intact | Immutable definition available |
| Event batch ingestion · Producer | Copies ready | Key and published version | Authenticate, check limits and replay, pin version, persist | Identical retry returns existing reference | Changed retry conflicts or failed storage prevents success | One durable batch |
| Schema validation · Validator | Batch accepted | Pinned version | Evaluate each copy, persist results, group violations | All valid yields no schema incident | Missing stored definition flags processing failure for recovery | Results or explicit pending failure |
| Quality anomaly detection · Monitor | Window closes | Rule configured | Measure, compare, record breach | Insufficient history yields unknown | Missing inputs flagged separately from zero | Scoped metric and evaluation state |
| Incident creation · Monitor | Violation observed | Evidence available | Calculate fingerprint, open incident, link evidence | Append a distinct occurrence to active match | Write failure leaves work pending for retry | One active group per fingerprint |
| Incident investigation · Engineer | Request analysis | Visible incident and quota | Gather evidence, retrieve references, generate and check report | Sparse evidence yields qualified findings | Provider outage shows unavailable | Scoped report or visible failure |
| Incident resolution · SRE with Engineer role | Recovery observed | Active investigation | Verify healthy observations and downstream status, record reason, resolve | Continue investigation if uncertain | Unauthorized transition denied | Recorded state and actor |
| Knowledge management · Engineer | Runbook changes | Project exists | Upload, validate, prepare, make searchable | Remove obsolete document | Preparation fails and document stays excluded | Only eligible references retrievable |

### First slice — synchronous processing of copies

Both designs start after independent customer publication. Synchronous here describes the copy request only. The producer must isolate that request from the original operation.

```mermaid
sequenceDiagram
    participant P as Producer copy sender
    participant S as StreamGuard
    participant D as Durable storage
    P->>S: Submit JSON copies and retry key
    S->>S: Authenticate and check envelope
    S->>D: Check scoped key and persist new batch with version
    alt New accepted batch
        S->>S: Validate each event and group failures
        S->>D: Save outcomes and incident effects
        S-->>P: Return batch reference and results
    else Identical retry
        S-->>P: Return existing batch and current status
    else Changed content
        S-->>P: Conflict
    end
```

Reject invalid credentials or envelopes before creating work. For a new request with no applicable published version, propose explicit rejection. A lost response after persistence must allow lookup by retry without reaccepting the batch. Interrupted work requires a recovery path even in the slice.

### Target release — asynchronous processing

```mermaid
sequenceDiagram
    participant P as Copy sender
    participant I as Ingestion
    participant D as MySQL
    participant Q as RabbitMQ
    participant W as Worker
    P->>I: Submit new authenticated batch
    I->>D: Persist batch, pinned version and pending work
    D-->>I: Confirm durable acceptance
    I-->>P: Acknowledge batch before validation completes
    I->>Q: Dispatch recoverable work reference
    Q->>W: Deliver reference
    W->>D: Load scoped batch and version
    W->>W: Evaluate deterministic checks
    W->>D: Persist idempotent results and incident effects
    W-->>Q: Acknowledge after persistence
```

Dispatch is conceptual. The mechanism for recovering a missed publication is open. Delivery is **at least once** with idempotent processing effects. Repeated delivery must not inflate metrics or incident counts. No exactly-once delivery guarantee applies.

### AI investigation — separate release workflow

```mermaid
sequenceDiagram
    participant E as Engineer
    participant A as Investigation
    participant R as Scoped evidence and retrieval
    participant M as AI provider
    E->>A: Request incident analysis
    A->>A: Verify membership, role, incident and quota
    A->>R: Fetch permitted evidence and documents
    R-->>A: Return references and coverage gaps
    alt Evidence available
        A->>M: Supply minimized context as untrusted data
        M-->>A: Draft observations, hypotheses and checks
        A->>A: Verify references and remove unsupported claims
        A-->>E: Present report with limitations
    else No support
        A-->>E: Report insufficient evidence
    end
```

Recheck permissions before displaying referenced content. A report may cite failed order totals and suggest checking the serializer. It cannot establish a deployment cause from timing alone or initiate a rollback.

## 9. Failure behavior

| Failure | Required safe outcome | Recovery check |
| --- | --- | --- |
| MySQL outage | Withhold success if durability is uncertain. Keep customer publication independent. | Retry with the same key after recovery and reconcile existing work first. |
| RabbitMQ outage | In distributed mode acknowledge only durable, recoverable work within safe backlog bounds. Otherwise refuse new work. | Resume pending dispatch and verify drain. |
| Worker crash | Leave incomplete work recoverable. | Redeliver and verify one effective result after a crash before or after persistence. |
| Duplicate message | Recognize prior effects within scope. | Compare result, metric and occurrence counts before and after replay. |
| Redis outage | Bypass optional caches using authorized durable reads. Deny affected operations if required access or quota checks cannot run safely. | Rebuild and check for stale permissions. |
| AI provider outage | Show investigation unavailable while deterministic checks continue. | Retry separately after recovery. |
| ChromaDB outage | Mark document context unavailable. Use only independently verified evidence or declare insufficient evidence. | Restore scoped retrieval and verify references. |
| Invalid contract | Block publication. Treat unreadable pinned versions as processing faults, never as invalid customer events. | Recover the original version and reprocess pending batches. |
| Notification provider outage | Preserve incident state and show failed delivery if notifications are enabled. | Retry under an approved policy and check delivery history. |

## 10. Proposed resource limits

These configurable starting defaults require validation and approval. Size, retention and quota boundaries need explicit tests.

| Resource | Provisional default |
| --- | --- |
| Events per batch | 100 maximum |
| Request payload | 1 MiB maximum |
| Individual event | 64 KiB maximum |
| Document upload | 10 MiB maximum |
| Active projects per tenant | 10 maximum |
| Sources per project | 20 maximum |
| Raw event retention | 7 days |
| Aggregated metric retention | 90 days |
| Ingestion per source | 20 requests per second |
| AI investigations per tenant | 20 per day |
| Access token lifetime | 15 minutes |
| Refresh session lifetime | 7 days |

Apply all size limits together. A batch of 100 events at 64 KiB each exceeds the request cap. The per-source rate policy and the aggregate benchmark answer different questions.

## 11. Product success metrics

No results exist. Record observation dates, sample sizes and scope for every measurement. Report undefined ratios as unavailable.

| Metric | Evaluation method |
| --- | --- |
| Detection accuracy | Correct positive and negative decisions divided by all labeled cases, broken down by rule |
| False-positive rate | Incorrect alerts divided by labeled negative cases |
| Incident creation latency | p95 from first qualifying observation or window close to visible incident |
| Duplicate incident rate | Redundant incidents divided by incidents opened for reviewed failure groups |
| AI grounding quality | Human-verified supported observations divided by factual observations, tracking abstentions separately |
| Recovery success | Disruption drills reconciling all acknowledged work without duplicate effects divided by total drills |
| Ingestion throughput | Durably accepted events per measured second alongside offered traffic |
| Processing latency | p95 acceptance to persisted deterministic effects |
| AI cost | Total provider spend including failed attempts divided by completed investigations |
| Tenant isolation | Count successful unauthorized accesses across attempted probes. Any disclosure blocks release. |

## 12. Assumptions and open questions

These proposals make tests concrete without approving architecture. See the [progress tracker](PROJECT_PROGRESS.md) for phase history.

| Proposed working assumption | Decision still needed |
| --- | --- |
| One source and one published version per distinct event type per batch, with invalid business events retained as evidence | How are versions selected, retired and checked for compatibility? |
| Require a source-scoped request key and compare submitted content | Define canonicalization, replay duration, post-expiry behavior and cross-request event duplication. |
| Group active incidents by tenant, project, source, version, rule and field where applicable | Confirm grouping window, severity, ownership, recurrence and whether related versions should merge. |
| Open → Investigating → Resolved, with a recorded reason | Approve allowed transitions, reopening and required recovery evidence. |
| Use receipt time for initial freshness and volume, explicit nulls over present fields for null rate | Confirm late data, missing fields, time zones, baseline selection and minimum samples. |
| Organization-wide roles and separate producer credentials | Decide sign-in mechanism, invitations, credential rotation overlap and revocation behavior. |
| Durable pending work before asynchronous acknowledgment | Select recovery and retry strategy, backlog bounds, restore objectives and outage policies. |
| Minimize evidence, keep manual dependencies current and treat documents as untrusted | Decide formats, redaction, deletion, evidence expiry, provider data policy and lineage ownership. |
| Use provisional limits and benchmark mix | Approve quota reset and charging rules, payload measurement, representative workloads and success thresholds. |

## 13. Workflow acceptance criteria

These are planned scenarios. The [matrix](REQUIREMENTS_TRACEABILITY.md) gives individual verification assignments.

| Scenario | Given | When | Then |
| --- | --- | --- | --- |
| Onboarding | A signed-in user | They create an organization, project and source | They become owner and can issue a key limited to that source |
| Isolation | Two tenants with similarly named projects | One tenant supplies the other's identifiers in reads, submissions or AI queries | Access fails and no foreign evidence or side effect appears |
| Mixed orders | Published v1 requires integer totalCents | A batch contains 2599 and the string "2599" as respective totals | Both events have outcomes and only the string yields a type violation with v1 evidence |
| Version safety | A batch pinned to v1 awaits evaluation | v2 is published and another submission requests unknown v3 | Pending work uses v1 and the new request is rejected without a batch |
| Retry safety | A durable acceptance response was lost | Identical retries race and a changed retry follows | One batch exists, its effects occur once and the changed retry conflicts |
| Out-of-band operation | StreamGuard is unreachable | A shopper places an order | Checkout and original publication finish without waiting for a monitoring timeout |
| Quality and grouping | Two completed windows each contain 2 nulls among 10 present values and the rule flags rates above 10% | Both windows are evaluated and one is replayed | Each measures 20% and one active incident has two occurrences |
| Investigation | A visible incident, downstream link and authorized runbook exist | An engineer requests analysis | Observations cite evidence, impact is qualified and unsupported causes remain hypotheses |
| Knowledge removal | A referenced runbook is removed | Retrieval runs again | No removed content is returned and lost support is disclosed |
| Recovery | A worker stops after saving results before acknowledgment | Work is redelivered | Counts remain stable and the pending work completes |
| Resolution | A responder verifies healthy traffic and reconciled downstream results | They resolve an investigating incident with a reason | Dashboard and audit history reflect the authorized change |
