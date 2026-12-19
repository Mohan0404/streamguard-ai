# Project progress

## Current phase

**Phase 0.1 — Product domain and data observability foundations.** Documentation delivered. Application implementation has not started.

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
- Configure lineage manually for the MVP. Defer automatic discovery.
- Use AI for evidence interpretation, investigation and recommendations only. Prohibit autonomous changes to customer production systems.
- Exclude Kafka, Kubernetes and unnecessary microservices from the initial scope.

## Pending decisions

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

**Phase 0.2 — Define the ingestion and tenant model** (proposal only). Walk through a valid batch, a mixed batch, an unknown version, a duplicate and a cross-tenant attempt. Specify expected outcomes and outage acceptance criteria before implementation. Await explicit authorization to begin.
