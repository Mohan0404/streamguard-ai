# C4-style architecture views

These standard Mermaid views describe planned responsibilities. A C4 container is a runnable application or data store. Docker packaging can group or replicate runtimes differently. Arrows identify callers and interactions. See [flows](DATA_FLOWS.md) for ordering.

## C1 · System context · MVP through V3

For owners and integrators. The customer controls original delivery. Only independent copies cross into StreamGuard. The optional external model receives minimized evidence from V1 under an approved data policy.

```mermaid
flowchart LR
    subgraph Customer
        P[Producer] -->|Original events| C[Customer consumers]
    end
    P -.->|HTTPS JSON copies and source key| S[StreamGuard monitoring and investigation]
    U[Engineering team] -->|HTTPS workspace and human session| S
    S -->|V1 outbound HTTPS analysis| L[External AI provider]
```

## C2 · MVP containers

For application developers. Assume one Fastify runtime hosts scheduling and recovery. Browser and producer inputs are untrusted. MySQL is private. Bounded payload storage in MySQL requires approval.

```mermaid
flowchart LR
    B[React workspace] -->|HTTPS session and polling| A
    P[Copy sender] -->|HTTPS batch and key| A
    subgraph Private application boundary
        A[Fastify API with checks and scheduler] -->|SQL durable records| D[(MySQL)]
    end
```

## C2 · Target production containers · V3

For backend and platform engineers. The API and job roles share code. Private services require authenticated access. Payloads are shared across replicas. Python has no business database write path.

```mermaid
flowchart LR
    B[React browser] -->|HTTPS REST and SSE| A
    P[Producer] -->|HTTPS copies| A
    subgraph Private services
        A[API replicas] -->|SQL acceptance| D[(MySQL)]
        A -->|HTTPS payloads| O[(Object storage)]
        A -->|Cache and limits| R[(Redis)]
        T[Scheduler] -->|SQL due checks| D
        X[Outbox relay] -->|SQL claims| D
        X -->|AMQP jobs| Q[RabbitMQ]
        Q -->|AMQP deliveries| W[TypeScript worker profiles]
        W -->|SQL effects| D
        W -->|HTTPS scoped reads| O
        W -->|Internal HTTPS evidence and indexing| F[Python FastAPI]
        F -->|Private retrieval| V[(ChromaDB)]
    end
    F -->|Outbound HTTPS| L[Model provider]
```

## C3 · Fastify application · MVP with V1 dispatch

For TypeScript maintainers. Requests cross authentication and scope checks before accessing application operations. The V1 worker calls the same application logic as synchronous intake. The outbox is written through the persistence adapter.

```mermaid
flowchart TD
    H[HTTP and Zod envelope checks] -->|Credentials| G[Identity and scope guard]
    G -->|Human context| C[Project and contract commands]
    G -->|Source context| I[Batch acceptance]
    C -->|Configuration| D[Drizzle persistence]
    I -->|Pin and pending work| D
    I -->|MVP bounded call| E[Evaluation service]
    W[V1 external worker runtime] -->|Shared application call| E
    E -->|Pinned inputs| V[AJV and quality rules]
    E -->|Findings| N[Incident grouping]
    N -->|Transactional effects| D
    G -->|Authorized queries| R[Dashboard reads]
    R -->|Scoped query| D
    D -->|SQL| M[(MySQL)]
```

## C3 · Python AI service · V1 onward

For AI and security reviewers. Assume private authenticated requests and approved document revisions. Treat retrieved text and provider output as untrusted. TypeScript performs final authorization, evidence verification and persistence.

```mermaid
flowchart LR
    W[TypeScript worker] -->|Internal HTTPS scoped task| F[FastAPI service guard]
    F -->|Authorized content| I[Extraction chunking and embeddings]
    I -->|Scoped upsert| C[(ChromaDB)]
    F -->|Evidence and allowed revisions| R[LangChain retrieval]
    R -->|Filtered search| C
    R -->|Permitted excerpts| O[Orchestration and minimization]
    O -->|HTTPS model request| P[External provider]
    O -->|Draft and usage| V[Report structure check]
    V -->|HTTP response| W
```

## Deployment · Managed AWS target · V3

For operators. Public ingress terminates at managed HTTPS entry points. ECS workloads and persistent services are private. Only approved outbound destinations are reachable. Placement and capacity remain open.

```mermaid
flowchart TB
    Browser -->|HTTPS static assets| CDN[CloudFront]
    CDN -->|Restricted origin| Assets[(S3 frontend)]
    Browser -->|HTTPS REST and SSE| LB[Application Load Balancer]
    Producer -->|HTTPS copies| LB
    subgraph Private network
        LB -->|Restricted forwarding| A[ECS API replicas]
        A -->|SQL| DB[(RDS MySQL)]
        A -->|Private cache| R[(ElastiCache Redis)]
        A -->|HTTPS| S[(S3 payloads)]
        X[ECS relay and scheduler] -->|SQL| DB
        X -->|AMQP publish| Q[Amazon MQ RabbitMQ]
        Q -->|AMQP delivery| W[ECS workers]
        W -->|SQL| DB
        W -->|HTTPS| S
        W -->|Internal HTTPS| F[ECS Python service]
        F -->|Private index access| C[ChromaDB with persistent storage]
    end
    F -->|Controlled HTTPS egress| L[AI provider]
    G[GitHub Actions] -->|Push images| E[ECR]
    E -->|Image pulls| Tasks[ECS task fleet]
    Tasks -->|Restricted secrets access| SM[Secrets Manager]
    Tasks -->|OpenTelemetry signals| CW[CloudWatch]
```

The fleet node summarizes the ECS roles above. It is not another service.
