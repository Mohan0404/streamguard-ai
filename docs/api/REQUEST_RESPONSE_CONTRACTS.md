# Request and response contracts

The [public YAML](openapi.public.yaml) and [private YAML](openapi.internal.yaml) are field-level definitions. The [catalogue](ENDPOINT_CATALOGUE.md) maps each operation to input, output, status, headers, permissions and persistence. All examples are synthetic. No request was sent.

## Wire conventions

Use application/json for JSON messages and application/problem+json on errors. Unknown command fields are rejected. A missing optional property is absent. Explicit null is allowed only where declared, such as an unset activation or the last page cursor. A response with 204 carries no entity. Represent application identifiers with UUIDs, amounts without implicit conversion, event positions as zero-based integers and large counters as decimal strings. Do not round receipt timestamps for pagination.

Session credentials are write-only inputs. Use Bearer access for workspace operations, never send the refresh cookie to ingestion. For source calls use the X-Source-Key header only on the designated origin. Examples intentionally omit credentials. Reject client-supplied ownership overrides, status fields, calculated counters and version numbers outside their allowed commands. Require at least one mutable property for a patch. Archived project names and logical identities remain reserved under the current uniqueness constraints.

## Contract publication, activation and preview

Create the source's contract identity with event_type, then POST a trusted envelope containing a customer schema. Publication allocates a number and returns immutable content. Use the activation subresource and [validator rules](IDEMPOTENCY_AND_CONCURRENCY.md) to select it. Example publication body:

```json
{
  "schema": {
    "type": "object",
    "required": ["amount"],
    "properties": { "amount": { "type": "number" } }
  }
}
```

Apply the restricted Draft 7 subset and isolation budgets from the [stack](../TECH_STACK.md). Reject unsupported references, unsafe keywords and excessive complexity before publication. Preview requires a publication in this contract. A failed preview returns 200 with valid false and bounded diagnostics. It creates no production finding.

## Monitoring copies

POST to `/api/v1/ingestion/sources/{source_id}/batches` with Content-Type application/json and Idempotency-Key equal to the illustrative value `orders-demo-03`. The versions array is optional. Unspecified types use their current active publications. Reject duplicate selectors, selectors without events, wrong-source versions and missing contracts before acceptance. One immutable pin per distinct type applies to all matching events.

```json
{
  "events": [
    {"event_type":"order.created","payload":{"amount":25}},
    {"event_type":"order.created","payload":{"amount":"25"}}
  ]
}
```

The wire payload is arbitrary JSON subject to parser limits. A string remains a string. Expected MVP completion returns 201 and Location pointing to the producer polling resource.

```json
{
  "batch_id":"6eb07778-16cd-48cc-9882-148495c93090",
  "status":"completed",
  "received_at":"2026-04-01T10:00:00.000000Z",
  "event_count":2,
  "pins":[{"event_type":"order.created","version_id":"a204f650-9971-44d5-9adc-7256bf761f45"}],
  "summary":{"total_count":2,"valid_count":1,"invalid_count":1,"error_count":1,"invalid_positions":[1]}
}
```

The second position is a monitored violation. A malformed events array instead fails before a batch exists. A completed summary must balance counts and list each invalid position once. error_count can exceed invalid_count. Only authorized human failure reads return redacted paths and keywords, capped by retention. A production failure is represented by status failed and a safe failure_code, never a fabricated validation result.

## Quality and incident data

Publishing the same rule_key allocates a revision under source lock. Validate type-specific semantics in addition to structural schemas. Freshness uses threshold seconds since last accepted receipt. Volume flags counts below the configured minimum in a complete window. Null rate flags fractions above a threshold in [0,1] for the required field_path, using explicit nulls over present fields. Omit field_path for other kinds. Require whole positive window seconds and integral count thresholds. A missing denominator yields unknown. Schema and later baseline rules are system-owned. Dashboard observed_events and invalid_events count distinct event positions within receipt bounds. Do not add per-rule denominators together. Incident counts show current state for the project at as_of. Coverage partial warns of processing lag.

PATCH an investigating incident with its current If-Match value:

```json
{"status":"resolved","reason":"Verified clean order receipts and reconciled the report."}
```

Successful transitions return the updated incident and ETag. Reasons must be redacted before persistence. A timeline link to the synthetic order uses batch_id and event_position. Store only authorized public labels in the existing bounded incident event evidence, never raw customer records.

## V1 document and intelligence inputs

Upload one file and title as multipart/form-data. Permit PDF, UTF-8 TXT and Markdown after actual content checks, extension checks and bounded extraction. Reject oversized files, executable or unsupported content, remote embeds and archive expansion. original filename is untrusted and never a storage key. On additional versions the title must match the parent. A 201 response creates the document or revision. Follow versions for indexing status. Title and activation metadata can appear while indexing remains pending.

A request with include_knowledge false limits context to verified incident evidence. A successful investigation returns a reviewed report with observations linked to citation_id values. Missing evidence and missing token usage are distinct from zero. Report access never grants access to removed content. See [internal protocol](INTERNAL_AI_API.md).
