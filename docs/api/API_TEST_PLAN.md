# API verification plan

All runtime tests below are **Planned**. No routes, tokens, brokers or databases were created. The identifiers group planned checks and do not replace [existing requirement tests](../REQUIREMENTS_TRACEABILITY.md).

## Contract gate

**Phase 0.7 static review.** Both saved files passed duplicate-aware YAML parsing and the [official OpenAPI 3.1 schema, revision 2026-11-05](https://spec.openapis.org/oas/3.1/schema/2026-11-05) using the available Python jsonschema validator. Checked 72 component schemas, embedded examples, six JSON guide examples, 71 unique operations, local references, declared security names, path parameters, conditional headers, catalogue mappings, domain table names, nine database status sets and referenced index names. No dedicated OpenAPI CLI, generated client, rendered Mermaid check or runtime integration test was used. Repeat after editing either contract.

Parse both YAML files with duplicate mapping rejection. Validate the OpenAPI 3.1 documents against the official schema and separately check Schema Objects under JSON Schema 2020-12. Resolve local references, check unique operation IDs and normalized path templates, security names, required path coverage, examples, allowed status codes and catalogue parity. Compare domain tables and status vocabularies to the dictionary. Structural checks cannot prove runtime routing or authorization.

For every operation exercise a valid example, missing or incorrect credential, each permitted and denied role, missing or invalid parameters, unknown fields, an inaccessible object when applicable, media handling, declared error shape and output allowlist. Verify correlation, cache controls, safe audit and redaction on success and failure. Use contract fixtures for streams, multipart and cookies in addition to JSON.

| Planned group | Requirement trace | Fixture and expected result |
| --- | --- | --- |
| Sessions and tenant access | FR-001–006 | Reject generic login failures without enumeration. Race two refreshes. Verify reuse revocation, logout, CSRF denial, last-owner safety and client cache clearing after membership loss. |
| Source and key lifecycle | FR-007–009 | Swap project and source UUIDs, try human credentials on intake and wrong-source producer credentials. Reject retired keys. After handoff approval test handle replay and interrupted rotation. |
| Contract publication | FR-010–011, FR-013 | Reject malformed schema, prohibited references and over-budget compilation. Publish competing versions. Verify immutable history, stale activation denial and A → B → A rejection after revision approval. |
| Ten-order slice | FR-012–018, FR-024, FR-033 | Submit nine numeric amounts and one string. Expect ten outcomes, one invalid position, one linked incident. Repeat unchanged after activation. Preserve pin, counts and last receipt. |
| Invalid envelopes | FR-012–015 | Test empty, duplicate property, oversized, unknown type and wrong selector. Expect 400, 413 or 422 as specified with no durable work. Check two registered types have exactly two pins. |
| Concurrent acceptance | FR-014–016 | Race same and changed content on real MySQL. One commit, identical status replays, changed hash 409. Kill after commit before reply and recover without duplicate effects. |
| Async delivery | FR-016, NFR-006, NFR-012 | Real broker return plus confirm, lost confirms, expired lease and duplicate messages after commit. Protect job effects, bound retries and reconcile failed work. |
| Rules and windows | FR-019–023 | Simulate silence, never-seen source, backlog, zero denominator, two nulls among ten present fields and overlapping tick attempts. Distinguish unknown, partial and breached outcomes. |
| Incidents and audit | FR-024–025, FR-035 | Omit If-Match for 428. Concurrent updates yield one transition and one 412. Fresh illegal transition yields 409. Verify reason and actor without private payloads. |
| Lineage and knowledge | FR-026–029 | Reject foreign edges and self-links. Traverse a cycle. Delete while indexing, replay stale tasks and confirm no search eligibility or cross-tenant excerpts. |
| AI | FR-030–032, NFR-008 | Reject wrong task audience, forged version, URL input, malicious instructions and invented citations. Test abstention, timeout, unknown usage, provider outage and continuing monitoring. |
| Pagination and live updates | FR-033–034 | Exercise every list at equal timestamps, wrong cursor scope, changed limit and interrupted streams. Verify no foreign cache hit and fresh snapshot on reconnect. |
| Budgets and availability | NFR-001–006, NFR-013 | Separate 429 from 503. Check Retry-After, Redis loss, pool saturation and traffic isolation. Exercise private health probes, verify customer independence and measure only against documented workload conditions. |

## Execution sequence once approved

Use Vitest and Fastify injection for request semantics and deterministic fake AI for report contracts. Add real MySQL concurrency and RabbitMQ integration before claiming recovery behavior. Use Pytest with private task fixtures and a compatible Chroma server for vector lifecycle. Run Playwright for role changes and tenant switching. Exercise SSE via a real proxy. Run k6 trials only after documenting environment and dependency mode. Record failed cases, exact versions, elapsed time and unresolved risks. V3 adds HTTPS, managed failover, network restrictions and production smoke checks. Optional notifications stay outside coverage until approved.
