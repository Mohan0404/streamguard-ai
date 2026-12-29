# Technology stack and engineering decisions

Phase 0.5 · Recommendations for owner review · No software installed

Read the [compatibility register and dated sources](architecture/DEPENDENCY_STRATEGY.md) for runtime constraints and verification gates. The [trade-off review](architecture/TECHNOLOGY_TRADEOFFS.md) compares alternatives. Together these form the selection record. Every unnumbered component requires a stable supported release and an exact compatibility check. No version here is a lock or a measured result.

## 1. Selection principles

Start with the smallest stack that observes a real event end to end. Prefer recoverable writes, explicit trust boundaries and operational evidence. Add a service only for a release requirement. Compare maintenance, security, cost and reversibility alongside developer experience. Learning a technology alone is insufficient reason to operate it.

## 2. Architecture constraints

[ADR 001](adr/001-out-of-band-monitoring.md) keeps original customer traffic independent of monitoring availability. TypeScript modules share deterministic logic between API and worker runtimes. MySQL owns business decisions. Persist both request and message idempotency. Isolate model calls in Python and keep them off the validation path. No extra microservice per module.

## 3. Stack overview

| Earliest use | Components | What the user gains |
| --- | --- | --- |
| MVP browser | React 19.x, strict TypeScript, Vite, Tailwind CSS 4.x, TanStack Query 5.x, React Router, conditional Lucide React and Recharts | Workspace navigation, trends and evidence |
| MVP API | Node.js 24 LTS candidate, ESM, Fastify 5.x, Zod 4.x, Pino, OpenAPI, AJV 8.x, restricted Draft 7 | Authenticated bounded intake and reproducible checks |
| MVP persistence and access | MySQL 8.4 LTS, InnoDB, Drizzle ORM, Drizzle Kit, mysql2, Argon2id, JWT, persistent sessions and source keys | Durable recovery and scoped operations |
| MVP engineering | Git, pnpm, TypeScript compiler, ESLint, Prettier, Docker Compose, Vitest, Fastify injection, Playwright | Repeatable local work and regression checks |
| V1 delivery | RabbitMQ supported 4.x, AMQP 0-9-1, amqplib | Recoverable background jobs |
| V1 intelligence | Python 3.12 candidate, FastAPI, Uvicorn, Pydantic v2, optional HTTPX, LangChain, proposed OpenRouter, Sentence Transformers, ChromaDB, uv, Ruff, Pytest | Cited investigations and searchable knowledge |
| V2 distributed | Redis-compatible engine with proposed node-redis, shared payload storage, SSE and k6 | Replica coordination, live updates and workload tests |
| V3 operations | Docker, GitHub Actions, AWS managed services, OpenTelemetry and CloudWatch | Controlled promotion, telemetry and recovery evidence |

## 4. Approved direction

The [architecture](SYSTEM_ARCHITECTURE.md) and current brief fix the modular application, TypeScript workers, separate Python AI boundary, MySQL authority and release progression. React, Fastify, Zod, AJV, Drizzle, RabbitMQ, Redis-compatible caching, LangChain, ChromaDB, Docker and AWS remain within the previously specified direction. Only ADR 001 currently carries Accepted status. The remaining records describe design proposals even where technology direction is established.

## 5. Proposed decisions

Review [runtime](adr/009-runtime.md), [HTTP framework](adr/010-fastify.md), [dual validation](adr/011-validation.md), [SQL access](adr/012-mysql-drizzle.md), [cache](adr/013-cache.md), [vector retrieval](adr/014-chroma.md), [bounded investigation](adr/015-rag.md), [hosting](adr/016-aws.md) and [version policy](adr/017-dependencies.md). Existing [AI](adr/004-python-ai.md) and [messaging](adr/005-rabbitmq-outbox.md) records retain their IDs. [Payload persistence](adr/008-payload-storage.md) still requires approval. Candidate versions, adapters, budgets and providers remain provisional.

## 6. Backend runtime

Use Node.js 24 LTS as the candidate for ESM API and worker processes. Shared modules allow a recovered order to follow the same logic as a fresh submission. Keep network and database work asynchronous. Limit CPU concurrency separately to avoid request starvation. Check module exports and shutdown under real load. Revisit Node support or pool sizing when security maintenance, memory or responsiveness changes.

## 7. Type system

Enable strict TypeScript in client, API and workers. Use explicit states such as pending, completed and failed so consumers handle recovery. The compiler catches incompatible internal edits at build time but cannot verify external JSON. Treat credentials, messages and provider output as unknown until checked. Test the compiled ESM output alongside type checks and review compiler upgrades for new errors.

## 8. Backend framework

Fastify routes adapt trusted application schemas, authorize operations and delegate to shared services. Use Pino for structured logs and generate OpenAPI only for the application's reviewed interface. Check generated documentation for drift, secret examples and unintended administrative routes. Scope plugin registration and test boot order. Express or NestJS would change integration effort. Reconsider if supported plugins cannot meet the required runtime baseline.

## 9. Request validation

Use Zod 4 to parse envelopes, control commands and internal messages. Check byte limits before expensive parsing, bound counts and reject unsupported shapes. Keep business payload values unchanged. A missing batch identifier can invalidate the envelope. A string amount in an otherwise well-formed batch must reach monitoring. Prefer explicit Zod parsing until an adapter proves correct error mapping and OpenAPI output.

## 10. Data contract validation

AJV 8 runs customer JSON Schema Draft 7 through a separate restricted engine. Never register customer schemas as Fastify route schemas. Fastify's ordinary request validation defaults must not leak into evidence handling. Disable coercion, default insertion and removal of properties. An order with amount supplied as the string “25” must still fail a numeric check.

**Proposed limits for adversarial testing**, subject to approval and measurement, supplement the PRD envelope limits.

| Boundary | Initial proposal | Expected outcome |
| --- | --- | --- |
| Schema admission | 64 KiB UTF-8, depth 12, 256 schema nodes, 64 properties per object | Reject before compilation using bounded traversal |
| Supported vocabulary | Draft marker, type, properties, required, additionalProperties as boolean, scalar const, single items schema, minimum, maximum, minLength, maxLength, maxItems and scalar enum up to 32 entries | Reject unknown keywords, other dialects and unsupported schema forms explicitly |
| Complexity | Reject references including local recursion and remote fetching, composition, custom code, formats, pattern and patternProperties | Prevent remote access, combinatorial branching and customer regex backtracking |
| Evaluation | Bound input nesting and array traversal, cap error output and limit concurrent jobs by tenant | Separate resource exhaustion from an invalid field |

Compile and evaluate inside a bounded pool of terminable isolated workers even in the synchronous MVP. The parent owns deadlines for both stages and actively terminates and replaces overdue workers. A Promise timeout alone cannot interrupt synchronous CPU work. Prefer restricted child processes with memory and CPU ceilings, no credentials, network or application writes. A thread alone is not a security sandbox. Bound pool queues, compiled cache size and per-tenant admission. Cache only by tenant, immutable version, dialect and policy revision. Set numeric execution budgets after hostile-fixture trials. Reject unsafe publication, retain pending work on transient runtime loss and classify exhausted evaluation as a processing fault. Never invent customer violations from a timeout.

## 11. Database and ORM

Use MySQL 8.4 LTS with InnoDB for durable business transactions, foreign keys and concurrent writers. Enforce tenant ownership in query predicates and relationships. Scope uniqueness to the relevant tenant and source. Pair Drizzle ORM with mysql2 for typed SQL access. Keep Drizzle Kit in controlled migration tooling. Review generated changes, rehearse upgrade and recovery and parameterize raw SQL for operations the ORM cannot express clearly. Restrict dynamic identifiers to reviewed choices.

Keep retry identity, pinned version and pending work atomic. Commit processing markers with effects. Budget pooled connections across replicas and close them on shutdown. Measure slow queries, examine plans, validate indexes under write load and watch lock contention. Revisit storage costs before introducing any alternative database.

## 12. Authentication technologies

Argon2id is the password hashing direction. Calibrate memory and CPU cost against login concurrency and limit attempts. Fastify-compatible JWT verification handles human access, with persistent refresh sessions for renewal and revocation. Use secure, HttpOnly cookies where applicable, explicit SameSite policy and CSRF defenses for cookie-authenticated changes. Restrict token algorithms and validate intended issuer, audience and lifetime. Redact credentials and cookies throughout.

Producer keys are separate high-entropy, revocable source credentials. Store verifiers, restrict display and audit rotation. Enforce current membership, tenant scope and RBAC on the backend even after a previously valid login. Phase 0.8 owns detailed token placement, rotation, cookie policy, session flows and key handling.

## 13. Messaging

V1 introduces one RabbitMQ 4.x transport through amqplib over protected AMQP 0-9-1. Persist transactional outbox intent with business state. Use mandatory routing detection, returns and publisher confirms. A confirm does not prove processing. A returned publish must remain unresolved even if confirmed. Dispatch references rather than full payloads.

Consumers verify scope and logical identity and manually acknowledge after required durable effects. Use finite prefetch, bounded delayed retries and terminal failure records from V1. Harden dead-letter queues, replay and scaling in V2. At-least-once delivery allows duplicates. Exercise connection loss and invalid routing before accepting broker overhead. Verify Amazon MQ feature parity before V3. No Kafka or BullMQ companion.

## 14. Caching

V2 proposes node-redis and a Redis-compatible engine for cache-aside contract versions and dashboard aggregates, distributed limits, temporary coordination and optional best-effort invalidation fan-out. Include tenant, authorization scope, resource revision and window in keys. Invalidate changes and expire stale values. Never depend on fan-out for durable delivery or cache locks for business correctness.

Bypass optional cache reads with bounded database load on outage. Deny security-sensitive requests if neither distributed nor authoritative fallback can enforce limits. Review Redis 8 licensing and Valkey command compatibility before production. Measure hit rate, memory, stale reads and failover behavior. Drop caches whose maintenance exceeds measured benefits.

## 15. Python AI service

V1 uses a private Python 3.12 service with FastAPI for typed tasks, Uvicorn as ASGI server and Pydantic v2 for runtime validation. Use HTTPX where custom outbound calls need explicit connection pools and timeouts. Avoid duplicate retries inside clients and orchestration. Restrict inbound service identity, egress and content size. TypeScript supplies authorized context and owns business commits. Python never modifies core records. Measure native dependency footprint and startup memory before scaling.

## 16. AI orchestration

LangChain coordinates one bounded retrieval and generation workflow. Resolve approved evidence, retrieve a limited set of current passages, verify authorization again, minimize context and generate a structured draft. Treat passages as untrusted data. Budget tokens, time and provider calls. Verify citations and separate observations, hypotheses, gaps and suggested checks. Abstain when evidence is inadequate. No arbitrary tools or production actions. Compare a direct SDK if orchestration hides usage or retry behavior. Stateful agents stay deferred.

## 17. LLM provider strategy

OpenRouter is an initial gateway candidate. Keep provider and model replaceable through reviewed configuration. Evaluate schema adherence, citation accuracy, appropriate abstention, p95 latency, cost per completed report including failed attempts, quotas, rate limits, retention, region and downstream routing. Approve data handling before external trials. Reject unapproved fallback routes. Never hardcode a model. Use deterministic fake providers for automated behavior tests and separately approved evaluation runs for actual quality.

## 18. Embedding strategy

Trial a lightweight local Sentence Transformers encoder for English engineering documents. Record identity, exact revision, license, dimensions, normalization, chunk size, overlap, extraction revision and source version. Isolate embedding behind one provider-independent operation. Measure retrieval relevance, CPU, RAM and indexing time against a fixed corpus. Changing dimensions or semantics requires a separate rebuild and tested cutover. Consider hosted embeddings only after cost and privacy review.

## 19. Vector database

ChromaDB is a derived index with a separately tested server and Python client. Authorize in MySQL first, restrict service access and namespace searches by tenant and permitted project. Apply metadata filters and recheck each returned revision against current permissions before exposure. Filtering alone cannot authorize access.

Deletion first denies retrieval, then removes originals, chunks, embeddings, cached excerpts and obsolete index versions under retention policy. Track retries to verified completion, prevent stale jobs from recreating data and replay deletion records after restore. Rebuild only eligible revisions. Test deletion during indexing and tenant crossover. Account for a second persistent service, backup policies and index drift. Reconsider if recovery cost outweighs retrieval quality.

## 20. Frontend

Build a client-side React 19 application with Vite and strict TypeScript. Tailwind CSS 4 supplies styling with browser support checked against actual clients. React Router maps workspace and incident navigation. Use Lucide React only for needed icons with accessible labels. Add Recharts when trend visualization is implemented, alongside readable counts and tables. Measure bundle size and chart rendering before expanding either dependency.

TanStack Query 5 owns server snapshots. Include identity, tenant, project, resource, filters and permission revision in keys. Cancel pending requests, clear cached results and remove subscriptions on logout, tenant switch or authority changes. Discard late responses from old contexts. Test switching organizations with overlapping project names. Poll first and use authorized SSE hints in V2. Avoid extra client stores without demonstrated local state complexity.

## 21. Object storage

[ADR 008](adr/008-payload-storage.md) remains proposed. Bounded MySQL bytes would simplify atomic MVP acceptance at the cost of database growth. A local filesystem adapter has a separate commit window and requires host affinity. Shared objects support V2 replicas. S3 is the V3 target. Verify durable upload and immutable version reference before committing metadata, pin and outbox. No cross-store transaction exists.

Use least privilege, encryption, redaction and controlled retention. Reconcile failed uploads and uncertain commits. Remove orphan versions only after grace and live-reference checks. Include pending recovery and deletion obligations in cleanup tests. Measure storage, request, backup and egress costs before migration.

## 22. Containers and cloud infrastructure

Docker provides repeatable runtime images. Compose introduces MySQL locally first and the broker and AI stack only with V1. Run restricted processes, pin reviewed image digests and avoid host secrets. The MVP requires no AWS account.

| V3 target | Responsibility and rationale | Operational check and cost driver |
| --- | --- | --- |
| GitHub Actions, Amazon ECR, ECS with Fargate | Build and promote reviewed images and independently scale API and workers without host administration | Restrict deployment roles, rehearse rollback and budget runner time, image retention and task CPU and RAM |
| Application Load Balancer, S3 and CloudFront | HTTPS application ingress, private objects and static client delivery | Test SSE idle behavior, origin isolation and cache rules. Budget requests and transfer |
| RDS MySQL, Amazon MQ RabbitMQ, ElastiCache Redis or Valkey | Managed authoritative persistence, durable transport and disposable acceleration | Verify private access, supported versions, failover, restore and baseline instance spend |
| IAM and Secrets Manager | Least-privilege workload roles and rotated credentials | Test denied access and rotation. Budget secrets and calls |
| CloudWatch and OpenTelemetry | Correlate failures across processes | Check redaction and alert quality. Control ingestion, retention and cardinality |

Keep ChromaDB private with verified persistent storage. Restrict provider connectivity. A lower-cost EC2 demonstration requires additional host maintenance and has a different failure domain. It cannot certify the managed architecture. Re-evaluate sizing after actual workloads and budget review.

## 23. Testing

| Level and start | Tools and evidence | Boundary |
| --- | --- | --- |
| Unit · MVP | Vitest fixtures for pins, rules and transitions. Pytest with deterministic model fakes from V1 | Logic only |
| API · MVP | Fastify inject for access, mixed batches and errors | Does not exercise network or TLS |
| Integration · MVP onward | Real MySQL for races and rollback, real RabbitMQ from V1 for returns and redelivery, actual vector server for deletion | Run isolated fixtures with scoped credentials and cleanup |
| End to end · MVP | Playwright for onboarding, replay, role changes and dashboard visibility | Maintain browser versions and protect trace artifacts |
| Fault injection · MVP onward | Kill isolated validation and API processes, recover pending batches, later disrupt broker, cache and model access | Use controlled environments and reconcile durable outcomes |
| Performance · V2 and V3 | k6 for sustained requests, latency, errors and drain evidence | Budget load infrastructure and provider calls. Record hardware, mix and quotas per PRD |

Mock results cannot verify infrastructure. Revisit tests that are flaky or fail to detect seeded regressions.

## 24. Observability

Pino emits structured, redacted records for correlation, processing stage, duration and disposition. Exclude raw payloads, prompts, cookies and keys. Track backlog age, retries, duplicate effects prevented and investigation failures. V3 OpenTelemetry propagates bounded trace context across HTTP and messaging. CloudWatch receives approved signals. Verify one failed order can be traced without leaking content and losing telemetry cannot stop ingestion. Review sampling and retention against cost.

## 25. Development tooling

Git tracks reviewable changes. pnpm workspaces share TypeScript modules with one dependency graph. Use the TypeScript compiler for type checks, ESLint for static rules and Prettier for formatting. Python uses uv for resolution and Ruff for lint and formatting. Keep ecosystems and locks separate. GitHub Actions automates reviewed checks and V3 promotion. Limit job permissions and review third-party actions. Reassess automation overhead when measured CI time or maintenance becomes excessive.

## 26. Version policies

Follow the [dependency strategy](architecture/DEPENDENCY_STRATEGY.md). Require supported stable combinations and reproducible builds. Keep developer tooling out of runtime images. Verify current official support, peers, license, advisory status and real integration before approval. No preview or unsupported release may be selected to satisfy an example.

## 27. Introduction sequence

Phase 0.5 records choices only. Phase 0.6 is database engineering and ERD. Phase 0.8 will settle authentication detail. Preserve the [roadmap](RELEASE_ROADMAP.md) stages. Deliver MVP identity through the ten-order dashboard slice first, then complete quality and lifecycle controls. Gate V1 AI on safe asynchronous delivery, V2 scaling on correctness under replay and V3 managed deployment on reproducible tests and cost review.

## 28. Deferred technologies

Next.js, Redux, Zustand, Nx and Turborepo require a demonstrated gap. No Kafka, BullMQ, Kubernetes, PostgreSQL, MongoDB or analytics database in the planned stack. No stateful AI agents or autonomous remediation. Alternatives remain comparisons only.

## 29. Open questions

Confirm exact stable dependency combinations, runtime support horizons, schema vocabulary and resource budgets, isolation platform, MySQL payload approval, digest and retry retention, authentication details, broker region and queue features, Redis license or Valkey compatibility, model data policy and embedding evaluation, Chroma persistence, browser targets and cloud budget. Record approvals before implementation.
