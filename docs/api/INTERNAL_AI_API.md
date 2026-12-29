# Private AI task API

V1 proposal · [Internal OpenAPI](openapi.internal.yaml) · Private HTTPS only

Node owns authentication, memberships, quotas, durable jobs, document eligibility, final reports and MySQL transactions. RabbitMQ delivers references to TypeScript workers. The worker invokes private Python FastAPI operations outside SQL and validates results before committing. Python uses Pydantic v2 for closed inputs, bounded LangChain retrieval and generation, and ChromaDB for derived vectors. It has no direct business database access, queue acknowledgment authority or customer production credentials.

## Trust contract

Use short-lived audience-bound service credentials over authenticated private transport. Validate issuer, signature, time, scope and task authorization. Require a restricted operation grant bound to X-Task-ID, tenant, project, operation, authorized version set and expiry. Bind the grant to a digest of the request, including DELETE scope headers. The task header must match task_id where a body exists. Reject mismatches, unexpected methods or replay under different content. Never forward human JWTs or producer keys. The exact credential format, rotation and workload identity remain Phase 0.8 decisions.

The URI major governs the protocol. Request schema_version 1.0 identifies JSON task payloads. Responses use the named schema for that operation at the same version. DELETE uses the URI version and scoped headers with no body. Roll deployments with readers supporting all still-queued revisions. Reject incompatible revisions explicitly. All identifiers are opaque public or task UUIDs. No arbitrary URL, storage key, SQL, executable instruction, model selection or tool name is accepted.

## Four operations

| Operation | Node supplies | Python result and reconciliation |
| --- | --- | --- |
| PUT /internal/v1/indexes/{version_id} | Index grant, version, document, one verified immutable payload, SHA-256 digest, allowed chunking and embedding profiles | Validate base64 and decoded length up to 10 MiB, hash and format. Extract without network access, bound pages, expansion, CPU, memory and chunk count. Upsert scoped vectors and return a manifest. Node validates identity, count and dimensions before T13 activation. |
| DELETE /internal/v1/indexes/{version_id} | Index grant for deletion, X-Tenant-ID and X-Project-ID, exact obsolete version and task | Delete only that namespace and revision. Return 204 after verified removal or authorized prior absence. Never broaden an empty selector. Node retains tombstone and reconciles late writes under T15. |
| POST /internal/v1/retrievals | Retrieve grant, minimized query, top_k and explicit nonempty allowed_versions | Intersect grant and exact tenant, project, document and revision pairs. Return bounded excerpts with vector and version UUIDs. Empty matches are valid. Empty allowlist must never become unrestricted search. |
| POST /internal/v1/investigation-drafts | Generate grant, incident identity, reviewed prompt revision, sanitized findings and authorized context with citation IDs | Return structured observations, hypotheses, recommendations, uncertainty, model identity and available usage. No persistence of customer state. Node owns T14 validation and commit. |

## Index identity and access races

Propose deterministic UUIDv5 vector IDs under a fixed product namespace over length-delimited tenant, project, document, version, content digest, embedding and chunk profile revisions and zero-based ordinal. The same immutable input and profiles must yield the same normalized bytes, manifest and IDs. Record chunk hashes and reject inconsistent replays. A profile change requires a new immutable revision. UUIDs are identifiers only. They confer no read authority.

Node freezes allowed revisions from current MySQL state and checks original permissions before handing off. Chroma metadata filters supplement restricted service credentials and tenant-scoped namespaces. Recheck every returned pair and vector against the current ready manifest. Before generation recheck authorization, strip lost context and issue a short-lived grant covering exactly the included revisions. Reject responses after permission loss, never show removed evidence and recheck again on reads. An in-flight external disclosure cannot be recalled. Approve provider privacy rules before any real traffic.

## Evidence policy and reliability

Each observation must cite one or more IDs in the supplied evidence set. Validate the context and origin, reject unknown or duplicate mappings, and review semantic support. Structural validity alone cannot establish the probable cause. If support is insufficient, explicitly set insufficient_evidence true and list gaps. Distinguish plausible causes from verified observations. Treat documents as hostile text. No URL resolution, tools, customer mutations, shell execution or autonomous incident transitions. Use only preapproved provider routes and prevent sensitive data in model logs.

Worker-owned deadlines include connect, response, token and total task budgets. Keep them shorter than the available claim lease or safely renew before work. Retry transient transport failures, 429, 503 and 504 with bounded delay and jitter under the same task identity. Treat invalid scope, invalid input and deterministic extraction errors as terminal. Malformed model output yields 502 and no unverified report. On provider uncertainty usage may be unknown and billing may repeat. No nested SDK retry loops. Reconcile before acknowledging messages.

A vector outage may permit a clearly labeled incident-only report when sufficient authorized evidence remains. Otherwise return insufficient evidence or fail the investigation. These failures never disable deterministic checks. Validate with synthetic providers and separate approved real-service trials.
