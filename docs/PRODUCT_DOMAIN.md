# StreamGuard AI product domain

StreamGuard is planned as a multi-tenant service for teams that depend on event data. Each customer organization is a tenant whose contracts, events, dependency map and investigations must remain isolated.

This guide describes intended behavior. The retailer, values, schema, rules and incident timeline are illustrative. They do not define an API or production defaults.

## From checkout to reporting

A distributed application divides work among independently running components. A retailer might use checkout to accept orders, inventory to reserve stock and analytics to calculate revenue. Each can be healthy while disagreeing about the meaning of an order total.

A shopper submits an order and waits for checkout to respond. This is **synchronous communication**. Checkout can also announce a fact, `OrderPlaced`, for other services to process later. This is **asynchronous communication**. The shopper need not wait for the revenue report to update.

Checkout is the **producer**. The **event** describes something that already happened. Inventory and analytics are **consumers**. A **message broker** accepts messages and routes them to destinations so consumers can process them independently. A broker can deliver a message successfully even when its contents violate a consumer's expectations.

```mermaid
flowchart LR
    Shopper -->|Submit order| Checkout
    Checkout -->|Order confirmation| Shopper
    Checkout -->|Original OrderPlaced| Broker[Customer broker]
    Broker --> Inventory
    Broker --> Analytics
    Analytics --> Report[Revenue report]
    Checkout -.->|Independent copies| Ingest[StreamGuard REST ingestion]
    Ingest --> Rules[Validation and statistical rules]
    Rules --> Incidents[Incident grouping]
    Map[Manual lineage] --> Impact[Potential impact]
    Incidents --> Impact
    Impact --> Investigation[AI assisted investigation]
    Investigation --> Engineer[Human review]
```

The broker belongs to the example customer. Customers need no particular broker to submit REST batches. RabbitMQ is planned for StreamGuard messaging. Its internal responsibilities remain open.

The dotted path is **out of band**. Checkout must continue even if submitting copies fails. REST requests can have responses, but the original operation must never wait for them. See [ADR 001](adr/001-out-of-band-monitoring.md).

## What is observable?

Application observability uses signals such as errors, latency and traces to ask whether checkout is operating successfully. Data observability asks whether the resulting events are timely, complete enough and usable by consumers. A successful checkout response and an unusable order total can coexist.

### Five pillars of data observability

| Pillar | Question | Illustrative signal and interpretation |
| --- | --- | --- |
| Freshness | How recent is the data? | At 10:15 the newest observed order occurred at 10:00. A 15-minute gap could reflect quiet sales or delayed copies. Compare occurrence and receipt times. |
| Volume | How many events arrived? | A window with 40 copies against a typical 200 for that weekday and hour warrants checking checkout counts and copy delivery. |
| Distribution | How are values spread? | The share of zero totals rises from 2% to 35%. A promotion could explain it even if every value passes validation. |
| Schema | Do fields have the expected structure and types? | A string total violates a contract requiring an integer. Check the declared version before attributing a producer defect. |
| Lineage | What depends on these events? | A manual link from checkout through analytics to a revenue report identifies where to check for missing sales. |

Freshness, volume and distribution depend on context. Compare equivalent windows within the same tenant and event type. A new stream may lack history. Duplicates can inflate counts, late batches can distort windows and invalid totals can bias statistics if excluded. A useful investigation states its denominator and missing evidence.

Lineage is a dependency map. Starting in V1 customers will supply it manually. A link establishes a possible path of impact. Confirm actual harm with consumer evidence. Inventory might read only the order identifier, while analytics needs the total. Either could reject an entire malformed event.

## Contracts and schema evolution

A **data contract** records what a producer promises consumers. A schema captures machine-checkable structure. Meaning, ownership and change expectations also matter. For example, a valid integer can still be wrong if checkout reports dollars where analytics expects cents.

Suppose the checkout team owns `OrderPlaced` version 1. Analytics expects a nonnegative total in US cents, so 2599 means USD 25.99. The following JSON Schema fragment describes one illustrative payload. Batch metadata and version selection remain undecided.

```json
{
  "type": "object",
  "required": ["orderId", "totalCents", "currency"],
  "properties": {
    "orderId": { "type": "string", "minLength": 1 },
    "totalCents": { "type": "integer", "minimum": 0 },
    "currency": { "const": "USD" }
  }
}
```

An example batch of two payloads for comparison follows. Only the first satisfies the schema.

```json
[
  { "orderId": "A101", "totalCents": 2599, "currency": "USD" },
  { "orderId": "A102", "totalCents": "2599", "currency": "USD" }
]
```

| Change to a valid payload | Outcome under version 1 |
| --- | --- |
| Omit `orderId` | Required field missing |
| Send `"2599"` as the total | String fails the integer constraint |
| Send `-1` as the total | Value falls below the minimum |
| Send `EUR` | Currency differs from the required constant |
| Send `26` after rounding dollars | Structurally valid but financially incorrect for the example order |

JSON Schema and AJV are planned for contract validation. A violation describes an observed copy. It cannot undo the sale or stop original delivery.

**Schema evolution** means changing a contract over time. Adding an optional `couponCode` could preserve compatibility because this example allows extra properties, provided existing readers tolerate them. Renaming `totalCents` to `amount` breaks readers that require the old name. Making a new field mandatory can also break a new reader replaying old events.

An illustrative migration would publish a separate version, check old and new payloads with affected consumers and coordinate retirement of the previous version. A version label alone does not make readers compatible. Version negotiation, compatibility policy and handling of unknown versions remain open.

## From a violation to an incident

A **violation** is a failed check. A **data-quality incident** groups related failures into a problem that a team can investigate and resolve. For example, hundreds of string totals might reflect one serialization change. A separate drop in shipment volume deserves its own investigation unless evidence connects the two.

### Planned business workflow

This describes the full product. The [MVP](MVP_SCOPE.md) supports human investigation from incident evidence. Manual lineage and AI assistance in steps 6 and 7 arrive in V1.

1. A tenant identifies producers and consumers, registers versioned contracts and records downstream dependencies.
2. A producer publishes original events normally and independently sends copies in JSON batches to the REST ingestion API.
3. StreamGuard establishes the authorized tenant context and associates each observed event with the applicable contract. A missing version must be distinguishable from evidence of an invalid field.
4. Deterministic checks evaluate structure and constraints. Statistical rules compare observed measures with configured expectations. Findings should retain the relevant rule, observation and comparison context.
5. Related findings are grouped within the tenant. Event type, contract version, failing field and time window are possible grouping inputs. Exact grouping and severity rules remain open.
6. Manual lineage identifies potentially affected consumers. An engineer checks actual downstream behavior and prioritizes the response.
7. AI interprets available evidence, suggests plausible causes and recommends verification steps. The engineer validates the explanation and controls remediation.
8. The team monitors subsequent events and checks downstream recovery before closing the incident. Any replay or correction belongs to the customer.

### Incident lifecycle and root-cause investigation

The following is a proposed human workflow. State names and transition rules are still undecided. All times refer to the same fictional morning.

| Stage | Example evidence and action |
| --- | --- |
| Detect | At 10:05, 120 of 200 observed version 1 copies in five minutes contain string totals. The preceding window had 0 of 190. |
| Triage | The responder groups the type failures and checks the analytics and inventory links. Analytics reports rejected records. Inventory impact is unknown. |
| Investigate | The first observed failure follows a 10:00 checkout release. Compare original events and submitted copies to test whether the copy sender converted the values. |
| Confirm cause | In this example, originals also contain strings. A customer test reproduces the change with the new checkout serializer and returns integers with the previous serializer. This supports the serializer change as the cause. |
| Mitigate | The customer restores integer serialization and identifies rejected orders for reconciliation. StreamGuard makes no production changes. |
| Verify and close | The responder checks that expected copy volume continues, new totals validate and analytics reconciles affected orders. Record the cause and add a producer contract test to prevent recurrence. |

The release timestamp alone shows correlation. If originals contain integers and only copies contain strings, investigate the copy path first. If copies stop arriving entirely, the absence of new violations is insufficient evidence of recovery.

## Responsibility boundaries

| Responsibility | Owner | Example |
| --- | --- | --- |
| Decide whether a payload matches a known contract | Deterministic validator | Identify expected integer and observed string at `totalCents` |
| Evaluate changes over time | Statistical rules | Compare a measured proportion with a defined baseline and threshold |
| Organize evidence and trace dependencies | StreamGuard processing | Group related failures and follow tenant-configured links |
| Interpret evidence | AI investigation | Cite the failed field and time window, rank hypotheses and identify missing consumer evidence |
| Confirm cause and act | Customer engineer | Reproduce the defect, approve a fix and verify recovery |

Detection must work independently of AI availability. AI should distinguish observations from hypotheses and acknowledge gaps. Release records, original messages and consumer logs in the walkthrough are customer-side evidence. The MVP does not assume automatic access to them.

## MVP limits

- Only submitted copies in JSON batches through REST are in initial scope. Coverage depends on customer delivery. No completeness or performance guarantee is assumed.
- Monitoring cannot enforce contracts inline, repair originals or autonomously change customer systems.
- Automatic lineage discovery is deferred. Stale manual links can obscure downstream impact.
- Kafka, Kubernetes and unnecessary microservices are outside the initial scope. See the [tracker](PROJECT_PROGRESS.md) for design questions.

## Glossary

| Term | Meaning |
| --- | --- |
| Tenant | Customer organization with an isolated data and access boundary |
| Producer / consumer | Application publishing an event / application using it |
| Event / copy | Record of a business fact / independently submitted observation of that record |
| Broker | Intermediary routing messages to consumers |
| Contract / schema | Agreement on event expectations / machine-checkable structural constraints |
| Breaking change | Change that makes previously supported producers or consumers incompatible |
| Baseline | Reference behavior used to evaluate a new observation |
| Lineage | Recorded dependencies between sources and downstream users of data |
| Violation / incident | Failed check / related failures managed together |
| Potential impact | Downstream effect suggested by dependencies and awaiting verification |
| Root cause | Underlying explanation supported by evidence that accounts for the failure |
