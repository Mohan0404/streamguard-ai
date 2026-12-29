# StreamGuard AI

StreamGuard AI is a planned multi-tenant developer infrastructure SaaS platform for monitoring event quality and investigating data incidents.

**Phase 0.7 covers documentation only.** Review the [database design](docs/DATABASE_DESIGN.md), [technology stack](docs/TECH_STACK.md), [system architecture](docs/SYSTEM_ARCHITECTURE.md), [MVP scope](docs/MVP_SCOPE.md), [feature specifications](docs/FEATURE_SPECIFICATION.md) and [release roadmap](docs/RELEASE_ROADMAP.md) alongside the [product requirements](docs/PRODUCT_REQUIREMENTS.md) and [traceability matrix](docs/REQUIREMENTS_TRACEABILITY.md). No application features, services or infrastructure have been implemented.

## Why teams need it

Checkout can return success while a change from a numeric order total to a string breaks revenue reporting. Service health alone may give the on-call engineer little indication of which events changed or which teams to alert.

StreamGuard is intended for backend engineers who publish events, data engineers who consume them and on-call teams responsible for downstream reliability.

## Planned MVP

- Receive copies of events as JSON batches through a REST ingestion API. Customer processing must continue independently when StreamGuard is unavailable.
- Validate events against versioned data contracts and check freshness, volume and null rates.
- Group related violations into incidents and review evidence and resolution history on a dashboard.

## Planned V1 additions

- Use manually configured lineage to identify potentially affected consumers.
- Help engineers investigate with AI summaries, hypotheses and recommendations tied to evidence. Engineers retain control of production changes.

Automatic lineage discovery is deferred. Inline enforcement, Kafka, Kubernetes and unnecessary microservices are outside the initial scope.

## Target stack

These choices describe the intended architecture. There is nothing to install or run in this phase.

| Area | Planned technologies |
| --- | --- |
| Frontend | React, TypeScript, Tailwind CSS, TanStack Query |
| Backend | Node.js, TypeScript, Fastify, Zod |
| Data contract validation | JSON Schema, AJV |
| Database | MySQL, Drizzle ORM |
| Messaging | RabbitMQ |
| Caching | Redis |
| AI investigation | Python, FastAPI, LangChain, ChromaDB |
| Infrastructure | Docker, AWS |

## Documentation

The [API design index](docs/api/API_DESIGN.md) links the [endpoint catalogue](docs/api/ENDPOINT_CATALOGUE.md), [public OpenAPI](docs/api/openapi.public.yaml), [private AI OpenAPI](docs/api/openapi.internal.yaml), [authorization matrix](docs/api/AUTHORIZATION_MATRIX.md) and [test plan](docs/api/API_TEST_PLAN.md).

Start with the [product domain guide](docs/PRODUCT_DOMAIN.md) for a checkout walkthrough. Read [ADR 001](docs/adr/001-out-of-band-monitoring.md) for the monitoring trade-off and the [progress tracker](docs/PROJECT_PROGRESS.md) for open questions. Coding agents should follow [AGENTS.md](AGENTS.md).
