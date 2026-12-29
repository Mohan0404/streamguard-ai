# Pagination and filtering

All page operations accept optional limit (default 25, range 1–100) and cursor (up to 2048 characters). Fetch one extra row. Return items and next_cursor, null at exhaustion. No offset, client-selected SQL expressions, arbitrary joins, unbounded exports or free-form sort strings. Reject duplicate or unlisted parameters. Only listIncidents accepts status, required and one of open, investigating or resolved. listBatches, listMetrics and getDashboard require from and to as UTC timestamps defining a half-open interval. Propose a maximum span of 31 days. Use receipt time for batches and start time for metric windows. getDashboard is a bounded aggregate, not a page.

## Fixed order and index audit

Leading scope columns are equality predicates. All suffixes ascend unless marked descending. IDs in this table are **internal query coordinates** kept inside an opaque cursor. Never serialize raw coordinates into a response. Existing keys are in the [index catalogue](../database/INDEXING_STRATEGY.md).

| Operation | Equality scope and ordered suffix | Access path |
| --- | --- | --- |
| listTenants | user_id → tenant_id | ix_tenant_memberships_1, active membership check |
| listMembers | tenant_id → user_id | tenant_memberships PRIMARY, active only |
| listProjects | tenant_id → id | uq_projects_2 |
| listSources | tenant_id, project_id → id | uq_data_sources_3 |
| listKeys | tenant_id, source_id → id | Proposed api_keys(tenant_id, source_id, id). Existing revoked_at intervenes |
| listContracts | tenant_id, source_id → event_type | uq_data_contracts_2, immutable names |
| listVersions | tenant_id, contract_id → version_no descending | uq_contract_versions_2 |
| listBatches | tenant_id, source_id → received_at, id descending | ix_ingestion_batches_5 |
| listFailures | tenant_id, batch_id → event_position, evidence_hash | uq_validation_failures_1 |
| listRules | tenant_id, source_id → rule_key, revision | uq_quality_rules_2 |
| listMetrics | tenant_id, source_id → starts_at, id descending | ix_metric_windows_2 |
| listIncidents | tenant_id, project_id, status → last_seen_at, id descending | ix_incidents_5 |
| listTimeline | tenant_id, incident_id → created_at, id descending | ix_incident_events_2 |
| listAudit | tenant_id → created_at, id descending | ix_audit_logs_1 |
| listDependencies | tenant_id, project_id → upstream_id, downstream_id | uq_source_dependencies_1 |
| listDocuments | tenant_id, project_id → id | uq_knowledge_documents_3, active only |
| listDocumentVersions | tenant_id, document_id → version_no descending | uq_document_versions_3 |
| listInvestigations | tenant_id, project_id, incident_id → id | ix_ai_investigations_6 with InnoDB primary suffix, verify plan |
| listEvidence | tenant_id, investigation_id → citation_no | uq_investigation_evidence_1 |

## Cursor contract

Use an authenticated encrypted continuation or an opaque random handle with protected server state. Do not use bare base64 or a readable signed tuple. Bind to operation, actor, current tenant and membership scope, all ancestors, normalized filters, direction, limit, expiry and version. Rotate keys with a bounded overlap. Reauthorize before accepting any continuation. A mismatched, tampered or expired token yields 400 invalid_cursor after access checks. No foreign data or counts are disclosed.

For descending incident pages continue with timestamps strictly earlier than the saved timestamp or equal timestamps with smaller IDs. Preserve microseconds and unsigned precision. The unique tie-breaker makes traversal deterministic for a fixed dataset. Updates can move an incident between pages. Clients merge by incident_id and refresh after changes. Do not promise a historical snapshot or hold a transaction across calls. Bound dependency traversal independently by node and depth budgets and report truncation.

Verify plans with actual MySQL on skewed tenants, tied timestamps and deleted boundary rows. The extra key-list index requires owner review and no DDL change was made. A bounded scan with explicit sort is only an interim option after measuring source key counts.
