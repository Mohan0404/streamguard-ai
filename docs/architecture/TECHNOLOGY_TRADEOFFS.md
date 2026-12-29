# Engineering trade-offs

Phase 0.5 review draft. The [stack](../TECH_STACK.md) assigns releases and the [dependency strategy](DEPENDENCY_STRATEGY.md) records evidence and pending checks. Alternatives below are evaluation options only.

## Decision criteria

A product requirement is an observable outcome such as preserving the original type of an invalid order amount after a retry. Learning transaction boundaries, SQL and worker recovery is a useful secondary goal. Learning a queue or container platform alone cannot justify its operating cost. Compare choices against isolation, recovery, change effort, operational burden and measured workload needs. No framework benchmark establishes StreamGuard throughput.

## Application and data

| Decision | Workload-specific comparison | Cost or trigger for review |
| --- | --- | --- |
| Node.js, Python, Java, Go | Node keeps ingestion and workers on one TypeScript implementation. Python fits embedding and model libraries but moving ingestion there duplicates browser-facing types. Java offers explicit JVM tooling and Go offers a compiled service model. Either adds a toolchain or replaces the shared runtime. | Node requires CPU isolation. Profile schema execution and pool saturation before reconsidering runtime boundaries. |
| JavaScript or TypeScript | JavaScript removes a compilation step. Strict TypeScript lets a new pending state surface in consumers across API, UI and workers. Both need runtime checks on received JSON. | Budget compilation and type maintenance. Simplify overly complex types before weakening checks. |
| Fastify, Express, NestJS | Fastify gives routes, plugin scopes and injection tests for a small modular application. Express leaves more conventions to the team. NestJS provides module and dependency injection conventions at the cost of another abstraction layer. | Revisit when repeated wiring or plugin support becomes a demonstrated issue. |
| Zod or AJV with JSON Schema | Zod describes trusted application envelopes. Draft 7 is a portable customer format and AJV executes its supported subset. Using only Zod would require translating customer contracts. Route-level AJV alone would confuse malformed submissions with observable bad events. | Maintain separate error mappings and validate the same mixed fixture through both boundaries. |
| MySQL, PostgreSQL, MongoDB | MySQL transactions fit linked tenant, publication, batch and incident invariants. PostgreSQL could also support them and pgvector, but switching changes the persistence baseline. MongoDB offers document flexibility while cross-document ownership and version constraints still require design. | Watch write contention and growth. JSON inputs alone do not require a document database. |
| Drizzle, Prisma, raw SQL | Drizzle keeps typed queries close to SQL for scoped writes. Prisma offers a generated client and different migration workflow. Raw SQL gives direct control over claims and plans but increases mapping and review effort. | Use parameterized SQL for measured gaps. Verify it participates in the same transaction as ORM operations. |
| Redis, Memcached, Valkey | Redis-compatible operations cover counters and cache-aside together. Memcached could serve disposable reads while requiring separate rate-limit design. Valkey is a candidate where licensing or managed availability favors it. | Test actual commands, expiry, failover and client support. A successful connection alone is insufficient. |
| RabbitMQ, Kafka, BullMQ, Amazon SQS | RabbitMQ fits directed jobs, confirmations and controlled redelivery. Kafka emphasizes retained streams and consumer offsets. BullMQ adds Redis queue durability requirements. SQS offers managed queues with different acknowledgment, routing and local testing semantics. | Run one transport. Reopen only for a proven replay requirement or unsustainable broker operations. |

## Intelligence

| Decision | Workload-specific comparison | Cost or trigger for review |
| --- | --- | --- |
| FastAPI, Flask, Django | FastAPI plus Pydantic handles typed private tasks. Flask leaves more request validation to local conventions. Django provides administration and persistence features already owned by TypeScript. | Keep Python stateless with respect to business records. Revisit if service responsibilities change. |
| Direct SDK, LangChain, LangGraph | Direct SDKs simplify a single call. LangChain can coordinate retrieval and provider adapters for one bounded report. LangGraph introduces state and checkpoint concerns useful only for approved multi-step processes. | Keep a direct adapter escape path if orchestration obscures retries or token usage. |
| ChromaDB, pgvector, Qdrant, FAISS | ChromaDB provides a separate searchable derived index. pgvector would bring PostgreSQL into a MySQL design. Qdrant is another vector service requiring independent operational review. FAISS would leave service access, persistence and lifecycle coordination to the team. | Compare deletion, rebuild time, isolation and retrieval quality on the same corpus before any substitution. |
| Local or hosted embeddings | Local Sentence Transformers keeps English documents within the processing boundary and fixes model revision. Hosted inference moves compute off the worker while adding data transfers, quotas, outages and per-request pricing. | Measure memory, indexing time and retrieval relevance. Approve outbound data handling before any hosted trial. |

**The second store has a real cost.** MySQL commits document eligibility independently of vector writes. A crash may leave partial chunks or embeddings for a deleted revision. This requires scoped credentials, separate persistent storage, index monitoring, revision checks, cleanup jobs and rebuild drills. Keep deleted content inaccessible even during restore. Compare the operating effort with measured investigation value. If retrieval is unavailable, display evidence gaps and continue deterministic monitoring.

## Interface, storage and delivery

| Decision | Workload-specific comparison | Cost or trigger for review |
| --- | --- | --- |
| React with Vite, Next.js, Angular | An authenticated dashboard needs interactive filters and server data. Vite builds a client application for static hosting. Next.js adds rendering and server conventions without a current public rendering need. Angular provides stronger framework conventions but changes the UI baseline. | Revisit for public rendering requirements or demonstrated coordination problems. |
| Polling, SSE, WebSockets | MVP polling makes recovery a fresh authorized read. V2 SSE pushes one-way hints when repeated polling becomes costly. WebSockets add bidirectional connection state without a present two-way requirement. | Test reconnection, proxy timeouts and revocation. Keep snapshots authoritative. |
| MySQL bytes, local files, S3 | Bounded MySQL bytes simplify atomic acceptance. Local files can survive process restart on the same disk but couple work to a host. S3 enables shared reads with separate object and SQL failure windows. | Compare backup size, recovery duration, object costs and orphan cleanup. ADR 008 remains proposed. |
| Docker or Podman | Docker Compose describes the progressive local stack. Podman is an alternative where host policy favors rootless workflows. Verify networking, volumes and Compose semantics before switching. | Review desktop license eligibility and CI parity. Neither option authorizes privileged application containers. |
| EC2, ECS Fargate, EKS | An EC2 demo concentrates processes and host maintenance. ECS Fargate lets API and worker tasks scale separately without operating hosts directly. EKS introduces cluster management without a Kubernetes requirement. | Compare idle spend, managed data services, egress and availability. A demo cannot pass the managed V3 gate. |
| npm, pnpm, Yarn | npm offers a familiar workspace path. pnpm workspaces make shared TypeScript packages explicit under one lock. Yarn also supports workspaces with different resolution choices. | Select one manager and test clean builds. Avoid multiple locks and task orchestration until build times justify it. |

## Future evidence

Compare alternatives with anonymized order batches, simultaneous duplicate requests, a silent source, a revoked member and a deleted runbook. Hold hardware, payload mix and test duration constant. Record correctness, p95 latency, recovery time, operator effort and cost alongside unsuccessful runs. [PRD targets](../PRODUCT_REQUIREMENTS.md) remain proposals.
