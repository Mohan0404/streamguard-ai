# MVP scope — Core Data Observability

Phase 0.3 proposal for review. All results below are expected behavior. No application or test run exists.

## 1. Product hypothesis

If a team can isolate a bad order copy, see the exact failed constraint and follow related occurrences in one place, it can investigate a broken revenue feed without delaying checkout. Test this by asking a responder to identify the offending event and explain the evidence without consulting raw production logs.

## 2. Objective

Deliver a complete non-AI monitoring loop from producer onboarding to human resolution. Demonstrate safe retries, tenant isolation and recovery before distributing processing.

## 3. Target users

Backend engineers own schemas and producer integration. Data engineers configure quality checks. On-call engineers triage and resolve incidents. Managers can review trends as Viewers. External producers submit copies only.

## 4. Core business workflow

An organization registers checkout, publishes a contract and connects a producer. Independent copy submission pins a version. Deterministic checks produce evidence and metrics. Scheduled checks can also detect a silent stream. Related breaches open or update an incident. A responder investigates, verifies recovery and records a resolution.

## 5. Included capabilities

| Area | MVP outcome | Feature range |
| --- | --- | --- |
| Access | Registration, authentication, refresh, logout, organizations, membership, organization RBAC, projects, sources and scoped key issuance, rotation and revocation | FEAT-001–003 |
| Contracts | JSON Schema drafts, immutable publication, history, activation and isolated sample checks | FEAT-004–005 |
| Observation | Configurable limits, envelope checks, durable idempotent acceptance, pinning, AJV results, restart recovery and deduplicated incidents | FEAT-006–008 |
| Operations | Basic dashboard, evidence drill-down, security audit and retention | FEAT-009–010 |
| Response | Schema counts, scheduled freshness, configurable volume and null thresholds, incident lifecycle and timeline | FEAT-011–013 |

Core automated tests and documentation accompany each capability. See [feature specifications](FEATURE_SPECIFICATION.md).

## 6. Exclusions

Defer RabbitMQ, manual lineage, documents, AI, LangChain, ChromaDB and any LLM to V1. Defer Redis, distributed tuning and live updates to V2 and AWS to V3. No inline blocking, automated customer changes, automatic lineage, generic infrastructure monitoring or required external notifications. See [release roadmap](RELEASE_ROADMAP.md).

## 7. Technology stack

| Concern | MVP choice |
| --- | --- |
| Browser | React, TypeScript, Tailwind CSS, TanStack Query |
| Application | Node.js, TypeScript, Fastify, Zod for request envelopes |
| Contract checks | JSON Schema and AJV for business events |
| Storage | MySQL with Drizzle ORM |
| Identity | JWT for human access and source-scoped API keys for producers |
| Verification and local environment | Vitest and Docker Compose |

## 8. Conceptual architecture

```mermaid
flowchart LR
    P[Customer producer] --> C[Original customer destination]
    P -. Independent copies .-> A[Fastify intake]
    U[React workspace] --> H[Authorized application operations]
    subgraph App[Modular monolith]
        A --> B[Durable acceptance]
        B --> V[Bounded AJV processing]
        R[Restart recovery] --> V
        V --> I[Evidence and incidents]
        S[Scheduled quality checks] --> I
        H --> I
    end
    B --> D[(MySQL)]
    D --> R
    I --> D
    H --> D
```

Only the independent sender waits for bounded synchronous processing. The original publication cannot wait on StreamGuard, even during an outage. Keep domain evaluation independent of HTTP, queues and UI. Apply configured byte and event caps together before accepting work.

**Proposed recovery contract.** Persist the batch, source-scoped retry identity, content comparison data, contract pin and pending work atomically. On a matching retry return current progress or prior results. A changed payload conflicts. If the commit outcome is uncertain, withhold success and reconcile by retry key. A processing deadline leaves durable work pending, never reported as fully evaluated.

At startup and periodically, reclaim interrupted work under exclusive ownership. Reuse the original pin and reconcile saved per-event results before applying missing effects. Link each distinct failure once and count each event once. Bound attempts and expose exhausted failures for authorized review. Test interruption just after acceptance and after partial effects. Recovery must work without producer resubmission or a broker.

## 9. Business module boundaries

| Owner | Owns | Boundary |
| --- | --- | --- |
| Identity and organizations | Sessions, memberships and projects | Supplies authorized context to each operation |
| Sources and contracts | Key lifecycle and immutable publications | Provides scoped version selection |
| Ingestion | Envelope, retry identity, durability and recovery | Passes stored inputs to validation |
| Validation and quality | Per-event findings and window evaluations | Emits reproducible evidence independent of transport |
| Incidents | Grouping, transitions and history | Consumes evidence and controls state changes |
| Operations and governance | Authorized views, audit, telemetry and retention | Reads scoped outcomes without redefining domain rules |

## 10. First complete vertical slice

Use a narrow path through FEAT-001–004 and FEAT-006–010. Deliver registration and access prerequisites, audit, isolation and restart safety alongside the first business actions. Finish broader feature cases separately before the MVP gate.

1. An authenticated backend engineer creates an organization and becomes its Owner. Acting as Owner, the engineer creates a project, registers checkout and issues a source key. The Engineer role alone cannot create projects or issue keys under the proposed [PRD permissions](PRODUCT_REQUIREMENTS.md).
2. Publish and activate illustrative JSON Schema version 1 for `order.created`. Require a string order identifier and a numeric `amount`. Validate without coercing strings to numbers.
3. Submit ten copies with distinct order IDs A01 through A10 under one source-scoped retry key. A01–A09 each carry numeric `25`. A10 carries the JSON string `"25"`. The envelope is valid.
4. Expect one durable batch pinned to v1, nine valid events, one type violation at `amount` for A10 and one active incident. Persist the failed constraint, event position and version. Open the dashboard and trace the incident back to A10.
5. Resubmit identical content under the same key. Expect the original reference, ten outcomes, one failed event, one occurrence and one incident. Changing A10 under that key must conflict.

This illustrative fixture tests submission and investigation together. A transport rejection of the whole batch would hide the business violation.

## 11. User journey beyond the slice

Preview a corrected order without polluting metrics. Configure a freshness gap, minimum volume and null-rate ceiling. Review trends and distinguish unknown data from healthy intervals. Move the incident to Investigating, rotate a compromised source key if necessary and verify actual consumer recovery separately. Record a resolution reason and review the timeline.

## 12. Acceptance criteria

- Given two organizations, when a member or source substitutes another tenant's identifier, deny access without exposing evidence or creating work.
- Given a malformed or oversized envelope, persist no accepted batch. Given the valid mixed fixture, preserve all ten outcomes.
- Given a crash after persistence and activation of v2, recover the batch under v1 with no duplicate effects.
- Given previously observed traffic, detect a freshness breach without new submissions. For two explicit nulls among ten present values display 20%. Count failures per event even when multiple fields fail.
- Given a Viewer, reject transitions. Given an authorized responder, preserve the reason, actor and time of resolution.
- Given unavailable monitoring, the example customer's original checkout and publication still complete independently.

## 13. Release gate

Require evidence for AC-001 through AC-013, all applicable PRD checks and the [Definition of Done](RELEASE_ROADMAP.md). Rehearse the complete fixture, outage and recovery cases in the local stack with no AI, broker or cache. Block release on unexplained lost work, duplicate effects or unauthorized access. Record review and residual risks.

## 14. Known limitations

Bounded synchronous work ties copy latency to processing time. Missing copies can resemble absent sales. A valid schema cannot prove a correct amount. No automatic downstream confirmation or distributed capacity claim is possible.

## 15. Assumptions and open questions

Propose one published version per distinct event type per batch with explicit selection or active default. Confirm selection precedence, activation permissions, key overlap, retry retention, comparison rules, processing deadline, reclaim timing, retry exhaustion and ownership of manual recovery. Approve measurement windows, null semantics, thresholds, audit retention and [PRD provisional limits](PRODUCT_REQUIREMENTS.md) before implementation.
