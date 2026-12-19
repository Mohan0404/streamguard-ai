# ADR 001 — Out-of-band monitoring

**Status** — Accepted for the MVP. Implementation is pending.

## Context

A retailer wants to detect incompatible checkout events without making order processing depend on a monitoring provider. A monitoring outage must leave the customer's original event path available. The first integration must support external producers submitting JSON batches through REST.

## Decision

Observe copies outside the customer's critical path. Producers continue publishing original events to their existing destinations. They independently submit copies to StreamGuard. Neither a response from ingestion nor a validation result may gate the original operation.

StreamGuard will validate observed copies against versioned contracts, evaluate statistical rules and group related violations. Manually configured lineage will inform impact estimates. AI may investigate evidence and suggest actions. It cannot modify customer production systems.

## Alternatives considered

| Option | Benefit | Reason declined for the MVP |
| --- | --- | --- |
| Inline enforcement that blocks on failure | Can stop invalid events before delivery | A timeout or outage could interrupt checkout |
| Inline checks that allow delivery on failure | Can reject known violations while reachable | Waiting for a response or timeout still couples customer latency to monitoring and leaves gaps during outages |
| Read directly from customer brokers | Can observe existing streams without producer copy submissions | Requires broker-specific access and integration beyond the initial REST boundary |

## Advantages

- Customers can adopt monitoring without rerouting original events through StreamGuard.
- Validation and investigation can proceed independently of customer processing.
- A monitoring failure can be investigated separately from a checkout failure.

## Disadvantages

- Invalid originals may reach consumers before detection.
- Copies may arrive late, twice or never. A quiet monitor alone cannot establish a production outage.
- Producers must arrange independent delivery. Additional copies create privacy and retention concerns.

## Consequences

A second blocking HTTP call inside checkout would violate this decision even if errors were caught. A future integration test should make ingestion unavailable and verify that checkout and original publication still succeed without waiting for a monitoring timeout.

The product must distinguish observed violations from inferred impact. Copy buffering, retry limits, duplicate handling, redaction and retention remain [open decisions](../PROJECT_PROGRESS.md). No delivery guarantee follows from this ADR.

## When to reconsider

Revisit if customers require pre-delivery rejection, if measured copy gaps prevent reliable investigation or if producer integration proves impractical. Compare failure behavior, latency budgets, access requirements and operational ownership before approving a replacement ADR. Any inline mode would require explicit reconsideration of customer independence.
