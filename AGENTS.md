# Working on StreamGuard AI

## Establish scope first

1. Read the [README](README.md), [current phase](docs/PROJECT_PROGRESS.md), [domain guide](docs/PRODUCT_DOMAIN.md) and relevant [architecture decisions](docs/adr/001-out-of-band-monitoring.md). Inspect existing files and Git status. Preserve unrelated work.
2. Implement only the authorized phase. Phase 0.7 permits API documentation only. Read the [API design](docs/api/API_DESIGN.md), [database design](docs/DATABASE_DESIGN.md), [stack](docs/TECH_STACK.md), [requirements](docs/PRODUCT_REQUIREMENTS.md), [traceability matrix](docs/REQUIREMENTS_TRACEABILITY.md), [roadmap](docs/RELEASE_ROADMAP.md) and [architecture](docs/SYSTEM_ARCHITECTURE.md). Do not scaffold frameworks, install dependencies, create migrations, provision infrastructure or implement APIs. Stop before Phase 0.8.
3. Document expected behavior, failure cases and acceptance criteria before implementation. Record unresolved choices in the tracker. Obtain owner approval for architecture changes and document accepted decisions in an ADR. A target stack entry alone does not authorize installation.

## Engineering priorities for future phases

- Work backend first. Define tenant boundaries, ingestion semantics, contracts and failure behavior before building UI around them.
- Keep monitoring out of band. Customer processing must never wait for StreamGuard. Keep detection reproducible with deterministic validation and statistical rules. AI may interpret evidence and recommend checks. Never grant it autonomous production changes.
- Apply KISS by choosing the simplest design that meets the current requirements. Apply DRY by sharing stable domain rules. Apply YAGNI by deferring speculative abstractions, services and dependencies.
- Derive tenant identity from authenticated context. Enforce authorization for every resource access. Scope queries, jobs, cache keys, lineage, AI retrieval and outputs to the tenant. Reject cross-tenant references. Keep secrets and sensitive payloads out of logs, examples and prompts. Treat event content as untrusted data.

## Verify and teach

- Review documentation links, Markdown, Mermaid and terminology. Keep the tracker and README aligned with actual delivery.
- When executable behavior exists, test the changed path and relevant failure modes, including malformed input, version mismatches, tenant isolation and monitoring outages. Run applicable repository checks and inspect the final diff, including new files.
- Report checks actually run, results, skipped checks and remaining risks. Never invent test results, measurements, evidence or implementation status.
- Explain why a change matters in plain language. Use a concrete event to illustrate a trade-off and show the owner how to verify the outcome.
