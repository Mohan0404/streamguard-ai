# Endpoint catalogue

All operations are proposed. Paths include the server prefix. The [public](openapi.public.yaml) and [internal](openapi.internal.yaml) contracts define exact field types. Each operation inherits the profiles below. Together the profiles and rows define the endpoint contract. No implicit CRUD or direct queue, vector or SQL administration endpoints.

## Reading a row

- Braced path segments are required public UUIDs. Query and header names ending in ? are optional. A dash means absent. JSON is the default. Upload is multipart, Stream is text/event-stream, failures are application/problem+json. See [contract examples](REQUEST_RESPONSE_CONTRACTS.md) and [error codes](ERROR_MODEL.md).
- Authentication and minimum permission use the [authorization matrix](AUTHORIZATION_MATRIX.md). Bind every tenant chain from current membership through each ancestor to the leaf. Never resolve only the final UUID. Apply equivalent checks to body references. Arbitrary projects within other tenants remain inaccessible even when the user belongs to both.
- **Common records** supplement the listed domain tables. Human sessions check users and authenticated session validity. Tenant operations check tenants and tenant_memberships, then projects, data_sources, data_contracts, incidents or knowledge_documents for each applicable ancestor. Producer operations recheck api_keys, data_sources, projects and tenants. Private rows list Node-owned records only. Python never accesses MySQL. Health probes inspect no customer records.
- All operations also declare 500 internal_error for unexpected failures. All operations accept optional X-Request-ID and return a validated correlation ID. Authentication columns supply the separate credential header or cookie. Responses forbid storage. 202 returns Location and Retry-After. Batch and investigation replays preserve Location. ETag applies to getIncident, transitionIncident, getActivation and activateVersion. See [concurrency](IDEMPOTENCY_AND_CONCURRENCY.md).
- **Change** appends redacted audit_logs with sensitive mutation in the same commit, including key and role changes. **Access** records minimal read telemetry and authorization denials, with privileged audit reads independently recorded. **Security** records redacted authentication outcomes without a fabricated tenant. **Receipt** records aggregate intake outcome and denied credential attempts without payloads. **Task** correlates Node job and service outcome. **Probe** records availability only. Failure to append mandatory mutation audit aborts the change.
- **Safe** reads can repeat. **Conditional** changes require a fresh validator. **Durable** uses a scoped request key. **Remove** leaves the resource inactive on repetition, with 204 for an already inactive authorized target or 404 when unavailable. **Reconcile** requires a fresh read before reissuing uncertain writes, no replay guarantee. **Compute** is non-persistent. **Upsert** replaces the same derived identities. **Attempt** may incur repeat model charges.

## Transaction profiles

T numbers refer to [database transactions](../database/TRANSACTION_DESIGN.md). Reads use short scoped statements or a consistent snapshot for multi-query responses. No transaction spans polling, streaming, upload, AI work or broker publication.

| Profile | Boundary and outcome |
| --- | --- |
| create-account, create-family, revoke-family | Normalize identity and insert once. Verify credentials before a short locked recheck and session creation. Logout revokes current family. |
| T1, rename | Lock tenant then membership set for ownership changes. Creating a tenant assigns the owner atomically. Rename locks the authorized root. |
| quota-create, project-state, source-state | Lock parent for active quota and name checks. Apply allowed fields together. Archive or disable blocks new intake without deleting accepted history. |
| provision, replace-key, revoke-key | Lock source, verify active credential where required and consume provisioning authorization once. Commit verifier and retirement together on rotation. |
| T3, preview | Create stable identity, publish immutable content or switch an already published version under a locked parent. Sample validation creates no batch or incident. |
| T4–T8 | MVP accepts before bounded evaluation. V1 adds outbox_events at acceptance and processed_messages on worker completion. T9 is a scheduled check, never a public trigger. |
| revise-rule, retire-rule | Lock source, allocate next revision by rule_key and retire the old active revision atomically. Retirement retains historical evidence. |
| T10 | Enforce role, current state and exact row version. Commit timeline entry with transition. |
| add-edge, remove-edge, traverse | Check both project endpoints, reject self-edges and duplicates. Use a bounded visited set for downstream reads. |
| store-document, store-revision | Verify bounded file outside DB, then commit durable content reference, pending immutable version and index intent. First upload also creates the parent. Reconcile orphan content on rollback. |
| T13, T15 | Node activates complete authorized manifests. Logical deletion immediately prevents retrieval, then asynchronous cleanup removes derived content. |
| T14, retrieval | Node commits request and budget reservation before dispatch. V2 adds tenant_usage_windows. Recheck allowed revisions before disclosure. Python returns drafts or excerpts only. |
| process, readiness, stream | No persistent change. End each authorization read before sending data. |

## Authentication · MVP

| Operation ID | Method and path | Auth / permission | Query | Headers | Body → success | Errors | Domain records | Transaction / replay / audit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| registerUser | `POST /api/v1/auth/registrations` | Guest / Guest | - | X-Request-ID? | Registration → 201 Account | 400, 409, 413, 415, 422, 429, 503 | users | create-account / Reconcile / Security |
| login | `POST /api/v1/auth/sessions` | Guest / Guest | - | X-Request-ID?, Origin | Credentials → 200 Session | 400, 401, 403, 413, 415, 422, 429, 503 | users, refresh_sessions | create-family / Reconcile / Security |
| refreshSession | `POST /api/v1/auth/refresh` | Refresh / Refresh | - | X-Request-ID?, Origin | - → 200 Session | 400, 401, 403, 429, 503 | users, refresh_sessions | T2 / Reconcile / Security |
| logout | `DELETE /api/v1/auth/session` | Refresh / Refresh | - | X-Request-ID?, Origin | - → 204 - | 400, 401, 403, 429, 503 | refresh_sessions | revoke-family / Remove / Security |
| getProfile | `GET /api/v1/me` | Human / User | - | X-Request-ID? | - → 200 Account | 400, 401, 403, 404, 429, 503 | users | read / Safe / Security |
## Tenants · MVP

| Operation ID | Method and path | Auth / permission | Query | Headers | Body → success | Errors | Domain records | Transaction / replay / audit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| listTenants | `GET /api/v1/tenants` | Human / User | limit?, cursor? | X-Request-ID? | - → 200 TenantPage | 400, 401, 403, 429, 503 | tenants, tenant_memberships | read / Safe / Access |
| createTenant | `POST /api/v1/tenants` | Human / User | - | X-Request-ID? | Name → 201 Tenant | 400, 401, 403, 409, 413, 415, 422, 429, 503 | tenants, tenant_memberships | T1 / Reconcile / Change |
| getTenant | `GET /api/v1/tenants/{tenant_id}` | Human / View | - | X-Request-ID? | - → 200 Tenant | 400, 401, 403, 404, 429, 503 | tenants | read / Safe / Access |
| renameTenant | `PATCH /api/v1/tenants/{tenant_id}` | Human / Owner | - | X-Request-ID? | Name → 200 Tenant | 400, 401, 403, 404, 409, 413, 415, 422, 429, 503 | tenants | rename / Reconcile / Change |
## Memberships · MVP

| Operation ID | Method and path | Auth / permission | Query | Headers | Body → success | Errors | Domain records | Transaction / replay / audit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| listMembers | `GET /api/v1/tenants/{tenant_id}/memberships` | Human / Admin | limit?, cursor? | X-Request-ID? | - → 200 MemberPage | 400, 401, 403, 404, 429, 503 | tenant_memberships, users | read / Safe / Access |
| addMember | `POST /api/v1/tenants/{tenant_id}/memberships` | Human / Admin | - | X-Request-ID? | AddMember → 201 Member | 400, 401, 403, 404, 409, 413, 415, 422, 429, 503 | users, tenant_memberships | T1 / Reconcile / Change |
| changeMemberRole | `PATCH /api/v1/tenants/{tenant_id}/memberships/{user_id}` | Human / Admin | - | X-Request-ID? | RoleChange → 200 Member | 400, 401, 403, 404, 409, 413, 415, 422, 429, 503 | tenant_memberships | T1 / Reconcile / Change |
| removeMember | `DELETE /api/v1/tenants/{tenant_id}/memberships/{user_id}` | Human / Admin | - | X-Request-ID? | - → 204 - | 400, 401, 403, 404, 409, 429, 503 | tenant_memberships | T1 / Remove / Change |
## Projects · MVP

| Operation ID | Method and path | Auth / permission | Query | Headers | Body → success | Errors | Domain records | Transaction / replay / audit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| listProjects | `GET /api/v1/tenants/{tenant_id}/projects` | Human / View | limit?, cursor? | X-Request-ID? | - → 200 ProjectPage | 400, 401, 403, 404, 429, 503 | projects | read / Safe / Access |
| createProject | `POST /api/v1/tenants/{tenant_id}/projects` | Human / Admin | - | X-Request-ID? | Name → 201 Project | 400, 401, 403, 404, 409, 413, 415, 422, 429, 503 | projects | quota-create / Reconcile / Change |
| getProject | `GET /api/v1/tenants/{tenant_id}/projects/{project_id}` | Human / View | - | X-Request-ID? | - → 200 Project | 400, 401, 403, 404, 429, 503 | projects | read / Safe / Access |
| updateProject | `PATCH /api/v1/tenants/{tenant_id}/projects/{project_id}` | Human / Admin | - | X-Request-ID? | ProjectChange → 200 Project | 400, 401, 403, 404, 409, 413, 415, 422, 429, 503 | projects | project-state / Reconcile / Change |
## Sources · MVP

| Operation ID | Method and path | Auth / permission | Query | Headers | Body → success | Errors | Domain records | Transaction / replay / audit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| listSources | `GET /api/v1/tenants/{tenant_id}/projects/{project_id}/sources` | Human / View | limit?, cursor? | X-Request-ID? | - → 200 SourcePage | 400, 401, 403, 404, 429, 503 | data_sources | read / Safe / Access |
| registerSource | `POST /api/v1/tenants/{tenant_id}/projects/{project_id}/sources` | Human / Edit | - | X-Request-ID? | Name → 201 Source | 400, 401, 403, 404, 409, 413, 415, 422, 429, 503 | data_sources | quota-create / Reconcile / Change |
| getSource | `GET /api/v1/tenants/{tenant_id}/projects/{project_id}/sources/{source_id}` | Human / View | - | X-Request-ID? | - → 200 Source | 400, 401, 403, 404, 429, 503 | data_sources | read / Safe / Access |
| updateSource | `PATCH /api/v1/tenants/{tenant_id}/projects/{project_id}/sources/{source_id}` | Human / Edit | - | X-Request-ID? | SourceChange → 200 Source | 400, 401, 403, 404, 409, 413, 415, 422, 429, 503 | data_sources | source-state / Reconcile / Change |
## Keys · MVP

| Operation ID | Method and path | Auth / permission | Query | Headers | Body → success | Errors | Domain records | Transaction / replay / audit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| listKeys | `GET /api/v1/tenants/{tenant_id}/projects/{project_id}/sources/{source_id}/api-keys` | Human / Admin | limit?, cursor? | X-Request-ID? | - → 200 KeyPage | 400, 401, 403, 404, 429, 503 | api_keys | read / Safe / Access |
| issueKey | `POST /api/v1/tenants/{tenant_id}/projects/{project_id}/sources/{source_id}/api-keys` | Human / Admin | - | X-Request-ID? | Provision → 201 Key | 400, 401, 403, 404, 409, 413, 415, 422, 429, 503 | api_keys | provision / Reconcile / Change |
| rotateKey | `POST /api/v1/tenants/{tenant_id}/projects/{project_id}/sources/{source_id}/api-keys/{key_id}/rotations` | Human / Admin | - | X-Request-ID? | Provision → 201 Key | 400, 401, 403, 404, 409, 413, 415, 422, 429, 503 | api_keys | replace-key / Reconcile / Change |
| revokeKey | `DELETE /api/v1/tenants/{tenant_id}/projects/{project_id}/sources/{source_id}/api-keys/{key_id}` | Human / Admin | - | X-Request-ID? | - → 204 - | 400, 401, 403, 404, 409, 429, 503 | api_keys | revoke-key / Remove / Change |
## Contracts · MVP

| Operation ID | Method and path | Auth / permission | Query | Headers | Body → success | Errors | Domain records | Transaction / replay / audit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| listContracts | `GET /api/v1/tenants/{tenant_id}/projects/{project_id}/sources/{source_id}/contracts` | Human / View | limit?, cursor? | X-Request-ID? | - → 200 ContractPage | 400, 401, 403, 404, 429, 503 | data_contracts | read / Safe / Access |
| createContract | `POST /api/v1/tenants/{tenant_id}/projects/{project_id}/sources/{source_id}/contracts` | Human / Edit | - | X-Request-ID? | ContractInput → 201 Contract | 400, 401, 403, 404, 409, 413, 415, 422, 429, 503 | data_contracts | T3 / Reconcile / Change |
| getContract | `GET /api/v1/tenants/{tenant_id}/projects/{project_id}/sources/{source_id}/contracts/{contract_id}` | Human / View | - | X-Request-ID? | - → 200 Contract | 400, 401, 403, 404, 429, 503 | data_contracts | read / Safe / Access |
| publishVersion | `POST /api/v1/tenants/{tenant_id}/projects/{project_id}/sources/{source_id}/contracts/{contract_id}/versions` | Human / Edit | - | X-Request-ID? | Publish → 201 Version | 400, 401, 403, 404, 409, 413, 415, 422, 429, 503 | data_contracts, contract_versions | T3 / Reconcile / Change |
| listVersions | `GET /api/v1/tenants/{tenant_id}/projects/{project_id}/sources/{source_id}/contracts/{contract_id}/versions` | Human / View | limit?, cursor? | X-Request-ID? | - → 200 VersionInfoPage | 400, 401, 403, 404, 429, 503 | contract_versions | read / Safe / Access |
| getVersion | `GET /api/v1/tenants/{tenant_id}/projects/{project_id}/sources/{source_id}/contracts/{contract_id}/versions/{version_id}` | Human / View | - | X-Request-ID? | - → 200 Version | 400, 401, 403, 404, 429, 503 | contract_versions | read / Safe / Access |
| getActivation | `GET /api/v1/tenants/{tenant_id}/projects/{project_id}/sources/{source_id}/contracts/{contract_id}/activation` | Human / View | - | X-Request-ID? | - → 200 Activation | 400, 401, 403, 404, 429, 503 | data_contracts, contract_versions | read / Safe / Access |
| activateVersion | `PUT /api/v1/tenants/{tenant_id}/projects/{project_id}/sources/{source_id}/contracts/{contract_id}/activation` | Human / Edit | - | X-Request-ID?, If-Match | Activate → 200 Activation | 400, 401, 403, 404, 409, 412, 413, 415, 422, 428, 429, 503 | data_contracts, contract_versions | T3 / Conditional / Change |
| validateSample | `POST /api/v1/tenants/{tenant_id}/projects/{project_id}/sources/{source_id}/contracts/{contract_id}/sample-validations` | Human / Edit | - | X-Request-ID? | Sample → 200 Diagnostics | 400, 401, 403, 404, 413, 415, 422, 429, 503 | contract_versions | preview / Compute / Access |
## Ingestion · MVP

| Operation ID | Method and path | Auth / permission | Query | Headers | Body → success | Errors | Domain records | Transaction / replay / audit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| submitBatch | `POST /api/v1/ingestion/sources/{source_id}/batches` | Producer / Producer | - | X-Request-ID?, Idempotency-Key | BatchInput → 201,202,200 Batch | 400, 401, 403, 404, 409, 413, 415, 422, 429, 503 | api_keys, data_sources, data_contracts, contract_versions, ingestion_batches, batch_payloads, batch_contract_pins, batch_validation_summaries, validation_failures, quality_rules, metric_windows, incidents, incident_events | T4–T8 / Durable / Receipt |
| pollBatch | `GET /api/v1/ingestion/sources/{source_id}/batches/{batch_id}` | Producer / Producer | - | X-Request-ID? | - → 200 Batch | 400, 401, 403, 404, 429, 503 | ingestion_batches, batch_contract_pins, batch_validation_summaries | read / Safe / Receipt |
| listBatches | `GET /api/v1/tenants/{tenant_id}/projects/{project_id}/sources/{source_id}/batches` | Human / View | limit?, cursor?, from, to | X-Request-ID? | - → 200 BatchPage | 400, 401, 403, 404, 429, 503 | ingestion_batches, batch_contract_pins, batch_validation_summaries | read / Safe / Access |
| getBatch | `GET /api/v1/tenants/{tenant_id}/projects/{project_id}/sources/{source_id}/batches/{batch_id}` | Human / View | - | X-Request-ID? | - → 200 Batch | 400, 401, 403, 404, 429, 503 | ingestion_batches, batch_contract_pins, batch_validation_summaries | read / Safe / Access |
| listFailures | `GET /api/v1/tenants/{tenant_id}/projects/{project_id}/sources/{source_id}/batches/{batch_id}/failures` | Human / View | limit?, cursor? | X-Request-ID? | - → 200 FailurePage | 400, 401, 403, 404, 429, 503 | ingestion_batches, batch_contract_pins, validation_failures | read / Safe / Access |
## Quality · MVP

| Operation ID | Method and path | Auth / permission | Query | Headers | Body → success | Errors | Domain records | Transaction / replay / audit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| listRules | `GET /api/v1/tenants/{tenant_id}/projects/{project_id}/sources/{source_id}/quality-rules` | Human / View | limit?, cursor? | X-Request-ID? | - → 200 RulePage | 400, 401, 403, 404, 429, 503 | quality_rules | read / Safe / Access |
| publishRule | `POST /api/v1/tenants/{tenant_id}/projects/{project_id}/sources/{source_id}/quality-rules` | Human / Edit | - | X-Request-ID? | RuleInput → 201 Rule | 400, 401, 403, 404, 409, 413, 415, 422, 429, 503 | quality_rules | revise-rule / Reconcile / Change |
| retireRule | `DELETE /api/v1/tenants/{tenant_id}/projects/{project_id}/sources/{source_id}/quality-rules/{rule_id}` | Human / Edit | - | X-Request-ID? | - → 204 - | 400, 401, 403, 404, 409, 429, 503 | quality_rules | retire-rule / Remove / Change |
| listMetrics | `GET /api/v1/tenants/{tenant_id}/projects/{project_id}/sources/{source_id}/metrics` | Human / View | limit?, cursor?, from, to | X-Request-ID? | - → 200 MetricPage | 400, 401, 403, 404, 429, 503 | metric_windows, quality_rules | read / Safe / Access |
| getDashboard | `GET /api/v1/tenants/{tenant_id}/projects/{project_id}/dashboard` | Human / View | from, to | X-Request-ID? | - → 200 Dashboard | 400, 401, 403, 404, 429, 503 | data_sources, metric_windows, incidents | read / Safe / Access |
## Incidents · MVP

| Operation ID | Method and path | Auth / permission | Query | Headers | Body → success | Errors | Domain records | Transaction / replay / audit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| listIncidents | `GET /api/v1/tenants/{tenant_id}/projects/{project_id}/incidents` | Human / View | limit?, cursor?, status | X-Request-ID? | - → 200 IncidentPage | 400, 401, 403, 404, 429, 503 | incidents | read / Safe / Access |
| getIncident | `GET /api/v1/tenants/{tenant_id}/projects/{project_id}/incidents/{incident_id}` | Human / View | - | X-Request-ID? | - → 200 Incident | 400, 401, 403, 404, 429, 503 | incidents | read / Safe / Access |
| transitionIncident | `PATCH /api/v1/tenants/{tenant_id}/projects/{project_id}/incidents/{incident_id}` | Human / Edit | - | X-Request-ID?, If-Match | Transition → 200 Incident | 400, 401, 403, 404, 409, 412, 413, 415, 422, 428, 429, 503 | incidents, incident_events | T10 / Conditional / Change |
| listTimeline | `GET /api/v1/tenants/{tenant_id}/projects/{project_id}/incidents/{incident_id}/events` | Human / View | limit?, cursor? | X-Request-ID? | - → 200 TimelineEventPage | 400, 401, 403, 404, 429, 503 | incident_events | read / Safe / Access |
## Audit · MVP

| Operation ID | Method and path | Auth / permission | Query | Headers | Body → success | Errors | Domain records | Transaction / replay / audit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| listAudit | `GET /api/v1/tenants/{tenant_id}/audit-logs` | Human / Admin | limit?, cursor? | X-Request-ID? | - → 200 AuditPage | 400, 401, 403, 404, 429, 503 | audit_logs | read / Safe / Access |
## Operations · MVP

| Operation ID | Method and path | Auth / permission | Query | Headers | Body → success | Errors | Domain records | Transaction / replay / audit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| getLiveness | `GET /api/v1/health/live` | Probe / Probe | - | X-Request-ID? | - → 200 Health | 400, 401, 403, 429, 503 | - | process / Safe / Probe |
| getReadiness | `GET /api/v1/health/ready` | Probe / Probe | - | X-Request-ID? | - → 200 Health | 400, 401, 403, 429, 503 | - | readiness / Safe / Probe |
## Lineage · V1

| Operation ID | Method and path | Auth / permission | Query | Headers | Body → success | Errors | Domain records | Transaction / replay / audit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| listDependencies | `GET /api/v1/tenants/{tenant_id}/projects/{project_id}/dependencies` | Human / View | limit?, cursor? | X-Request-ID? | - → 200 EdgePage | 400, 401, 403, 404, 429, 503 | source_dependencies | read / Safe / Access |
| createDependency | `POST /api/v1/tenants/{tenant_id}/projects/{project_id}/dependencies` | Human / Edit | - | X-Request-ID? | Edge → 201 Edge | 400, 401, 403, 404, 409, 413, 415, 422, 429, 503 | source_dependencies, data_sources | add-edge / Reconcile / Change |
| deleteDependency | `DELETE /api/v1/tenants/{tenant_id}/projects/{project_id}/dependencies/{upstream_id}/{downstream_id}` | Human / Edit | - | X-Request-ID? | - → 204 - | 400, 401, 403, 404, 409, 429, 503 | source_dependencies | remove-edge / Remove / Change |
| getImpact | `GET /api/v1/tenants/{tenant_id}/projects/{project_id}/sources/{source_id}/impact` | Human / View | - | X-Request-ID? | - → 200 Impact | 400, 401, 403, 404, 429, 503 | source_dependencies, data_sources | traverse / Safe / Access |
## Knowledge · V1

| Operation ID | Method and path | Auth / permission | Query | Headers | Body → success | Errors | Domain records | Transaction / replay / audit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| listDocuments | `GET /api/v1/tenants/{tenant_id}/projects/{project_id}/documents` | Human / View | limit?, cursor? | X-Request-ID? | - → 200 DocumentPage | 400, 401, 403, 404, 429, 503 | knowledge_documents | read / Safe / Access |
| createDocument | `POST /api/v1/tenants/{tenant_id}/projects/{project_id}/documents` | Human / Edit | - | X-Request-ID? | Upload → 201 Document | 400, 401, 403, 404, 409, 413, 415, 422, 429, 503 | knowledge_documents, document_versions, outbox_events | store-document / Reconcile / Change |
| getDocument | `GET /api/v1/tenants/{tenant_id}/projects/{project_id}/documents/{document_id}` | Human / View | - | X-Request-ID? | - → 200 Document | 400, 401, 403, 404, 429, 503 | knowledge_documents | read / Safe / Access |
| uploadVersion | `POST /api/v1/tenants/{tenant_id}/projects/{project_id}/documents/{document_id}/versions` | Human / Edit | - | X-Request-ID? | Upload → 201 DocumentVersion | 400, 401, 403, 404, 409, 413, 415, 422, 429, 503 | knowledge_documents, document_versions, outbox_events | store-revision / Reconcile / Change |
| listDocumentVersions | `GET /api/v1/tenants/{tenant_id}/projects/{project_id}/documents/{document_id}/versions` | Human / View | limit?, cursor? | X-Request-ID? | - → 200 DocumentVersionPage | 400, 401, 403, 404, 429, 503 | document_versions | read / Safe / Access |
| getDocumentVersion | `GET /api/v1/tenants/{tenant_id}/projects/{project_id}/documents/{document_id}/versions/{version_id}` | Human / View | - | X-Request-ID? | - → 200 DocumentVersion | 400, 401, 403, 404, 429, 503 | document_versions | read / Safe / Access |
| deleteDocument | `DELETE /api/v1/tenants/{tenant_id}/projects/{project_id}/documents/{document_id}` | Human / Edit | - | X-Request-ID? | - → 204 - | 400, 401, 403, 404, 409, 429, 503 | knowledge_documents, document_versions, outbox_events | T15 / Remove / Change |
## Investigations · V1

| Operation ID | Method and path | Auth / permission | Query | Headers | Body → success | Errors | Domain records | Transaction / replay / audit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| requestInvestigation | `POST /api/v1/tenants/{tenant_id}/projects/{project_id}/incidents/{incident_id}/investigations` | Human / Edit | - | X-Request-ID?, Idempotency-Key | InvestigationInput → 202,200 Investigation | 400, 401, 403, 404, 409, 413, 415, 422, 429, 503 | incidents, ai_investigations, outbox_events | T14 / Durable / Change |
| listInvestigations | `GET /api/v1/tenants/{tenant_id}/projects/{project_id}/incidents/{incident_id}/investigations` | Human / View | limit?, cursor? | X-Request-ID? | - → 200 InvestigationPage | 400, 401, 403, 404, 429, 503 | ai_investigations | read / Safe / Access |
| getInvestigation | `GET /api/v1/tenants/{tenant_id}/projects/{project_id}/incidents/{incident_id}/investigations/{investigation_id}` | Human / View | - | X-Request-ID? | - → 200 Investigation | 400, 401, 403, 404, 429, 503 | ai_investigations, investigation_evidence, knowledge_documents, document_versions | read / Safe / Access |
| listEvidence | `GET /api/v1/tenants/{tenant_id}/projects/{project_id}/incidents/{incident_id}/investigations/{investigation_id}/evidence` | Human / View | limit?, cursor? | X-Request-ID? | - → 200 EvidencePage | 400, 401, 403, 404, 429, 503 | investigation_evidence, knowledge_documents, document_versions | read / Safe / Access |
## Live · V2

| Operation ID | Method and path | Auth / permission | Query | Headers | Body → success | Errors | Domain records | Transaction / replay / audit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| streamProject | `GET /api/v1/tenants/{tenant_id}/projects/{project_id}/updates` | Human / View | - | X-Request-ID? | - → 200 Stream | 400, 401, 403, 404, 429, 503 | projects | stream / Safe / Access |
## PrivateAI · V1

| Operation ID | Method and path | Auth / permission | Query | Headers | Body → success | Errors | Domain records | Transaction / replay / audit |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| indexDocument | `PUT /internal/v1/indexes/{version_id}` | Service / Index | - | X-Request-ID?, X-Task-ID | IndexInput → 200 Manifest | 400, 401, 403, 404, 409, 413, 415, 422, 429, 502, 503, 504 | document_versions, knowledge_chunks | T13 / Upsert / Task |
| purgeVectors | `DELETE /internal/v1/indexes/{version_id}` | Service / Index | - | X-Request-ID?, X-Task-ID, X-Tenant-ID, X-Project-ID | - → 204 - | 400, 401, 403, 404, 409, 429, 502, 503, 504 | knowledge_documents, document_versions, knowledge_chunks | T15 / Remove / Task |
| retrieveContext | `POST /internal/v1/retrievals` | Service / Retrieve | - | X-Request-ID?, X-Task-ID | Retrieval → 200 Matches | 400, 401, 403, 404, 413, 415, 422, 429, 502, 503, 504 | knowledge_documents, document_versions, knowledge_chunks | retrieval / Compute / Task |
| generateReport | `POST /internal/v1/investigation-drafts` | Service / Generate | - | X-Request-ID?, X-Task-ID | Generation → 200 Draft | 400, 401, 403, 404, 413, 415, 422, 429, 502, 503, 504 | ai_investigations, investigation_evidence | T14 / Attempt / Task |
