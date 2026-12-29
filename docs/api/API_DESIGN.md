# REST API design

Phase 0.7 · Review draft · No running endpoints

The public contract serves a customer workspace and independent producer copy submission. Private AI tasks operate on authorized evidence. These are boundaries within the [approved architecture direction](../SYSTEM_ARCHITECTURE.md). The API never controls customer checkout or remediates production.

## Reading order

1. [Endpoint catalogue](ENDPOINT_CATALOGUE.md) and [request and response contracts](REQUEST_RESPONSE_CONTRACTS.md)
2. [Authorization matrix](AUTHORIZATION_MATRIX.md), [error model](ERROR_MODEL.md) and [rate limits](RATE_LIMITING.md)
3. [Pagination](PAGINATION_AND_FILTERING.md), [idempotency and concurrency](IDEMPOTENCY_AND_CONCURRENCY.md) and [async processing](ASYNC_PROCESSING.md)
4. [Internal AI API](INTERNAL_AI_API.md) and [test plan](API_TEST_PLAN.md)
5. Machine-readable [public OpenAPI](openapi.public.yaml) and [private OpenAPI](openapi.internal.yaml)

## Standards

Use HTTPS only. Resolve paths against the declared server base exactly once. The public base is `/api/v1`. Human tenant operations start at `/tenants/{tenant_id}`. Account operations, tenant discovery and creation precede tenant selection. Producer keys operate only under `/ingestion/sources/{source_id}`. Protected health checks share the public specification but should be network restricted. Never publish `/internal/v1` behind the public listener.

Use plural, hyphenated resource names and singleton subresources for current state such as activation. UUIDs are opaque public identifiers. A user_id is users.public_id, never the internal membership key. Use snake_case JSON fields, camelCase operation IDs, UTC ISO 8601 strings ending in Z and decimal strings for potentially large counters. Preserve six-digit time resolution in cursors. Use UTF-8 JSON, reject duplicate object members, reject unknown command fields and never coerce observed customer values.

GET reads current state. POST creates resources or requests computation. PUT replaces a named target's state. PATCH accepts only the listed fields, with omitted fields unchanged. DELETE removes access or eligibility and may retain history. No mutation via GET. A successful repeat of an idempotent operation need not reproduce the original status. Optimistic concurrency and retry identity solve different problems.

Use 200 for reads, computed results and recognized replays, 201 for a created resource, 202 for accepted unfinished work and 204 without a body. A new document or revision exists at 201 even if indexing remains pending. Location identifies addressable creations where specified. Non-addressable creations return their public coordinates. A 202 does not imply eventual success.

Use Content-Type for bodies and Accept for supported representations. Send credentials only through the designated security scheme. Never use secrets in query strings or paths. Responses return X-Request-ID and Cache-Control no-store. Ignore an untrusted correlation value or issue a new UUID. Poll using Location on the trusted same origin only. Separate request tracing from idempotency keys. Reject unsupported request media with 415. Clients must support JSON and Problem Details, plus event streams for V2.

## Compatibility and releases

API v1 is a wire version. Product V1 is the second delivery milestone. MVP includes 51 operations. V1 adds 15 public operations and four private tasks. V2 adds one SSE operation. V3 deploys and hardens existing contracts. Optional outbound notifications (FR-036) remain unassigned. No webhook, billing, rule scheduler, database or retry administration API is added.

Keep operation IDs, meanings, required scopes and status semantics stable. Adding optional inputs and new operations is normally compatible. Coordinate optional output additions with strict generated clients and response allowlists. Treat enum expansion, tighter limits, scope changes and identifier changes as potentially breaking. Use a new namespace for incompatible contracts, overlap versions with documented deprecation and usage review, and never silently reinterpret a saved retry key. Private tasks also carry a payload revision and must survive rolling deployment.

## Review decisions and constraints

No earlier versioned route catalogue was found. These names are proposals. The [PRD](../PRODUCT_REQUIREMENTS.md) one-time key display conflicts with the stronger no-secret-response direction. A protected provisioning handoff requires approval. Contract activation needs a revision to prevent stale writes. Some list indexes, durable citation identity and the lifecycle of optional metadata need review. No schema change is authorized here.

The PRD's membership and project permissions still apply. The current rule API exposes editable freshness, volume and null rates only. Schema checks remain automatic. Statistical baselines stay read-only until V2 policy approval. Tenant destruction, anonymous readiness, arbitrary file retrieval, autonomous actions and exposing internal job tables are excluded.

## Contract maintenance

Treat reviewed OpenAPI 3.1.1 as the compatibility baseline. Author future trusted Zod request boundaries and independent allowlisted response serializers. Compare exported input and output schemas separately with the baseline. Preserve raw payload values. Never compile submitted customer contracts as trusted route schemas. Draft 7 governs monitored customer content, independently of the OpenAPI dialect.

The [Fastify validation guide](https://fastify.dev/docs/latest/Reference/Validation-and-Serialization/) describes its validation and serialization paths. [Zod JSON Schema conversion](https://zod.dev/json-schema) has nonrepresentable types and distinct targets. The [Fastify Swagger plugin](https://github.com/fastify/fastify-swagger) and [Zod type provider](https://github.com/fastify/fastify-type-provider-zod) require a pinned compatibility trial. No round-trip guarantee is assumed. Prefer serving the reviewed static contract until a converter preserves nullable unions, formats, examples, multipart, response headers, streams, security and closed objects.

In future CI parse both files, validate each operation, compare runtime routes and status sets, run positive and negative fixtures through Fastify injection and private Pydantic handlers, regenerate frontend types with a verified 3.1 tool and reject unexplained diffs. Keep public SDK generation separate from internal clients.

Reference basis reviewed 2026-12-21 UTC — [HTTP semantics](https://www.rfc-editor.org/rfc/rfc9110.html), [OpenAPI 3.1.1](https://spec.openapis.org/oas/v3.1.1.html) and the [official schema index](https://spec.openapis.org/oas/). The other guides link their specific sources.
