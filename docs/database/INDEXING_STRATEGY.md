# Indexing strategy

InnoDB clusters rows by primary key. Secondary B-trees also carry primary key values, so wide keys multiply storage. Increasing internal IDs keep keys compact. Memberships cluster by tenant and user. Trees descend ordered pages to a starting key and scan adjacent entries. Equality on leading columns followed by one range is useful. A source-only predicate cannot rely on a tenant-first index for efficient navigation. A covering read can obtain projected fields from the index, while fetching large JSON generally requires the clustered record.

Unique keys reject concurrent duplicate identities. Multiple NULLs allow resolved history under the generated active key. Some unique keys containing id are mathematically redundant but deliberately support scoped references. Child indexes reuse existing leftmost prefixes. Low-selectivity status alone is weak. Queue indexes follow status with time and a deterministic tie-breaker.

Each predicate follows SELECT id FROM the named table (select user_id for memberships). Bind parameters. Add tenant scope for user-facing reads even on global ID probes. Internal FK probes and privileged maintenance scans are shown separately from authorization. Unique reference probes represent parent validation even when the optimizer prefers the clustered key.

For every entry budget a tree write on insert or removal plus indexed changes. PRIMARY stores the row. Unique secondaries also check conflicts. Other secondaries trade storage and page splits for selective access. For each row run EXPLAIN on its read and compare key, examined rows, actual loops and sorts using EXPLAIN ANALYZE on safe staging SELECTs only. It executes the query. Test unique entries with duplicates, FK paths with mismatched tenants and scans under skew. Measure bytes, insert latency and lock waits before keeping optional indexes. No plans or gains are claimed.

| Table | Index | Ordered columns | Kind | Predicate and ordering | Expected benefit |
| --- | --- | --- | --- | --- | --- |
| users | PRIMARY | id | Unique | `id = ?` | Clustered lookup |
| users | uq_users_1 | public_id | Unique | `public_id = ?` | Identity enforcement |
| users | uq_users_2 | email_normalized | Unique | `email_normalized = ?` | Identity enforcement |
| tenants | PRIMARY | id | Unique | `id = ?` | Clustered lookup |
| tenants | uq_tenants_1 | public_id | Unique | `public_id = ?` | Identity enforcement |
| tenant_memberships | PRIMARY | tenant_id, user_id | Unique | `tenant_id = ? AND user_id = ?` | Clustered lookup |
| tenant_memberships | ix_tenant_memberships_1 | user_id, tenant_id | Nonunique | `user_id = ? AND tenant_id = ?` | workspace switcher |
| tenant_memberships | ix_tenant_memberships_2 | tenant_id, status, role_name, user_id | Nonunique | `tenant_id = ? AND status = ? AND role_name = ? AND user_id = ?` | last owner check |
| refresh_sessions | PRIMARY | id | Unique | `id = ?` | Clustered lookup |
| refresh_sessions | uq_refresh_sessions_1 | token_digest | Unique | `token_digest = ?` | Identity enforcement |
| refresh_sessions | uq_refresh_sessions_2 | user_id, family_id, id | Unique | `user_id = ? AND family_id = ? AND id = ?` | Scoped parent key |
| refresh_sessions | ix_refresh_sessions_3 | expires_at | Nonunique | `expires_at <= ? ORDER BY expires_at LIMIT 100` | expiry scan |
| projects | PRIMARY | id | Unique | `id = ?` | Clustered lookup |
| projects | uq_projects_1 | public_id | Unique | `public_id = ?` | Identity enforcement |
| projects | uq_projects_2 | tenant_id, id | Unique | `tenant_id = ? AND id = ?` | Scoped parent key |
| projects | uq_projects_3 | tenant_id, name | Unique | `tenant_id = ? AND name = ?` | Identity enforcement |
| data_sources | PRIMARY | id | Unique | `id = ?` | Clustered lookup |
| data_sources | uq_data_sources_1 | public_id | Unique | `public_id = ?` | Identity enforcement |
| data_sources | uq_data_sources_2 | tenant_id, id | Unique | `tenant_id = ? AND id = ?` | Scoped parent key |
| data_sources | uq_data_sources_3 | tenant_id, project_id, id | Unique | `tenant_id = ? AND project_id = ? AND id = ?` | Scoped parent key |
| data_sources | uq_data_sources_4 | tenant_id, project_id, name | Unique | `tenant_id = ? AND project_id = ? AND name = ?` | Identity enforcement |
| api_keys | PRIMARY | id | Unique | `id = ?` | Clustered lookup |
| api_keys | uq_api_keys_1 | public_id | Unique | `public_id = ?` | Identity enforcement |
| api_keys | uq_api_keys_2 | lookup_prefix | Unique | `lookup_prefix = ?` | Identity enforcement |
| api_keys | uq_api_keys_3 | key_digest | Unique | `key_digest = ?` | Identity enforcement |
| api_keys | ix_api_keys_4 | tenant_id, source_id, revoked_at | Nonunique | `tenant_id = ? AND source_id = ? AND revoked_at = ?` | active credential listing |
| data_contracts | PRIMARY | id | Unique | `id = ?` | Clustered lookup |
| data_contracts | uq_data_contracts_1 | public_id | Unique | `public_id = ?` | Identity enforcement |
| data_contracts | uq_data_contracts_2 | tenant_id, source_id, event_type | Unique | `tenant_id = ? AND source_id = ? AND event_type = ?` | Identity enforcement |
| data_contracts | uq_data_contracts_3 | tenant_id, source_id, id, event_type | Unique | `tenant_id = ? AND source_id = ? AND id = ? AND event_type = ?` | Scoped parent key |
| data_contracts | uq_data_contracts_4 | tenant_id, id | Unique | `tenant_id = ? AND id = ?` | Scoped parent key |
| data_contracts | ix_data_contracts_5 | tenant_id, id, active_version_id | Nonunique | `tenant_id = ? AND id = ? AND active_version_id = ?` | parent check and child lookup |
| contract_versions | PRIMARY | id | Unique | `id = ?` | Clustered lookup |
| contract_versions | uq_contract_versions_1 | public_id | Unique | `public_id = ?` | Identity enforcement |
| contract_versions | uq_contract_versions_2 | tenant_id, contract_id, version_no | Unique | `tenant_id = ? AND contract_id = ? AND version_no = ?` | Identity enforcement |
| contract_versions | uq_contract_versions_3 | tenant_id, contract_id, id | Unique | `tenant_id = ? AND contract_id = ? AND id = ?` | Scoped parent key |
| ingestion_batches | PRIMARY | id | Unique | `id = ?` | Clustered lookup |
| ingestion_batches | uq_ingestion_batches_1 | public_id | Unique | `public_id = ?` | Identity enforcement |
| ingestion_batches | uq_ingestion_batches_2 | tenant_id, source_id, idempotency_key | Unique | `tenant_id = ? AND source_id = ? AND idempotency_key = ?` | Identity enforcement |
| ingestion_batches | uq_ingestion_batches_3 | tenant_id, source_id, id | Unique | `tenant_id = ? AND source_id = ? AND id = ?` | Scoped parent key |
| ingestion_batches | uq_ingestion_batches_4 | tenant_id, id | Unique | `tenant_id = ? AND id = ?` | Scoped parent key |
| ingestion_batches | ix_ingestion_batches_5 | tenant_id, source_id, received_at, id | Nonunique | `tenant_id = ? AND source_id = ? AND (received_at, id) < (?, ?) ORDER BY received_at DESC, id DESC LIMIT 50` | receipt window |
| ingestion_batches | ix_ingestion_batches_6 | status, next_attempt_at, id | Nonunique | `status = ? AND next_attempt_at <= ? ORDER BY next_attempt_at, id LIMIT 20` | due work |
| ingestion_batches | ix_ingestion_batches_7 | status, lease_until, id | Nonunique | `status = ? AND lease_until <= ? ORDER BY lease_until, id LIMIT 20` | expired claims |
| batch_payloads | PRIMARY | id | Unique | `id = ?` | Clustered lookup |
| batch_payloads | uq_batch_payloads_1 | tenant_id, batch_id | Unique | `tenant_id = ? AND batch_id = ?` | Identity enforcement |
| batch_payloads | ix_batch_payloads_2 | expires_at | Nonunique | `expires_at <= ? ORDER BY expires_at LIMIT 100` | expiry scan |
| batch_contract_pins | PRIMARY | id | Unique | `id = ?` | Clustered lookup |
| batch_contract_pins | uq_batch_contract_pins_1 | tenant_id, batch_id, event_type | Unique | `tenant_id = ? AND batch_id = ? AND event_type = ?` | Identity enforcement |
| batch_contract_pins | ix_batch_contract_pins_2 | tenant_id, source_id, contract_id, event_type | Nonunique | `tenant_id = ? AND source_id = ? AND contract_id = ? AND event_type = ?` | parent check and child lookup |
| batch_contract_pins | ix_batch_contract_pins_3 | tenant_id, contract_id, version_id | Nonunique | `tenant_id = ? AND contract_id = ? AND version_id = ?` | parent check and child lookup |
| batch_contract_pins | ix_batch_contract_pins_4 | tenant_id, source_id, batch_id | Nonunique | `tenant_id = ? AND source_id = ? AND batch_id = ?` | parent check and child lookup |
| batch_validation_summaries | PRIMARY | id | Unique | `id = ?` | Clustered lookup |
| batch_validation_summaries | uq_batch_validation_summaries_1 | tenant_id, batch_id | Unique | `tenant_id = ? AND batch_id = ?` | Identity enforcement |
| validation_failures | PRIMARY | id | Unique | `id = ?` | Clustered lookup |
| validation_failures | uq_validation_failures_1 | tenant_id, batch_id, event_position, evidence_hash | Unique | `tenant_id = ? AND batch_id = ? AND event_position = ? AND evidence_hash = ?` | Identity enforcement |
| validation_failures | ix_validation_failures_2 | tenant_id, batch_id, event_type | Nonunique | `tenant_id = ? AND batch_id = ? AND event_type = ?` | parent check and child lookup |
| quality_rules | PRIMARY | id | Unique | `id = ?` | Clustered lookup |
| quality_rules | uq_quality_rules_1 | public_id | Unique | `public_id = ?` | Identity enforcement |
| quality_rules | uq_quality_rules_2 | tenant_id, source_id, rule_key, revision | Unique | `tenant_id = ? AND source_id = ? AND rule_key = ? AND revision = ?` | Identity enforcement |
| quality_rules | uq_quality_rules_3 | tenant_id, source_id, id | Unique | `tenant_id = ? AND source_id = ? AND id = ?` | Scoped parent key |
| quality_rules | uq_quality_rules_4 | tenant_id, source_id, active_key | Unique | `tenant_id = ? AND source_id = ? AND active_key = ?` | Identity enforcement |
| metric_windows | PRIMARY | id | Unique | `id = ?` | Clustered lookup |
| metric_windows | uq_metric_windows_1 | tenant_id, source_id, rule_id, metric_key, starts_at, ends_at | Unique | `tenant_id = ? AND source_id = ? AND rule_id = ? AND metric_key = ? AND starts_at = ? AND ends_at = ?` | Identity enforcement |
| metric_windows | ix_metric_windows_2 | tenant_id, source_id, starts_at, id | Nonunique | `tenant_id = ? AND source_id = ? AND (starts_at, id) < (?, ?) ORDER BY starts_at DESC, id DESC LIMIT 50` | dashboard interval |
| incidents | PRIMARY | id | Unique | `id = ?` | Clustered lookup |
| incidents | uq_incidents_1 | public_id | Unique | `public_id = ?` | Identity enforcement |
| incidents | uq_incidents_2 | tenant_id, project_id, id | Unique | `tenant_id = ? AND project_id = ? AND id = ?` | Scoped parent key |
| incidents | uq_incidents_3 | tenant_id, id | Unique | `tenant_id = ? AND id = ?` | Scoped parent key |
| incidents | uq_incidents_4 | tenant_id, source_id, active_fingerprint | Unique | `tenant_id = ? AND source_id = ? AND active_fingerprint = ?` | Identity enforcement |
| incidents | ix_incidents_5 | tenant_id, project_id, status, last_seen_at, id | Nonunique | `tenant_id = ? AND project_id = ? AND status = ? AND (last_seen_at, id) < (?, ?) ORDER BY last_seen_at DESC, id DESC LIMIT 50` | incident cursor |
| incidents | ix_incidents_6 | tenant_id, source_id, contract_id, event_type | Nonunique | `tenant_id = ? AND source_id = ? AND contract_id = ? AND event_type = ?` | parent check and child lookup |
| incidents | ix_incidents_7 | tenant_id, contract_id, version_id | Nonunique | `tenant_id = ? AND contract_id = ? AND version_id = ?` | parent check and child lookup |
| incidents | ix_incidents_8 | tenant_id, project_id, source_id | Nonunique | `tenant_id = ? AND project_id = ? AND source_id = ?` | parent check and child lookup |
| incidents | ix_incidents_9 | tenant_id, source_id, rule_id | Nonunique | `tenant_id = ? AND source_id = ? AND rule_id = ?` | parent check and child lookup |
| incident_events | PRIMARY | id | Unique | `id = ?` | Clustered lookup |
| incident_events | uq_incident_events_1 | tenant_id, effect_key | Unique | `tenant_id = ? AND effect_key = ?` | Identity enforcement |
| incident_events | ix_incident_events_2 | tenant_id, incident_id, created_at, id | Nonunique | `tenant_id = ? AND incident_id = ? AND (created_at, id) < (?, ?) ORDER BY created_at DESC, id DESC LIMIT 50` | incident timeline |
| incident_events | ix_incident_events_3 | tenant_id, actor_user_id | Nonunique | `tenant_id = ? AND actor_user_id = ?` | parent check and child lookup |
| audit_logs | PRIMARY | id | Unique | `id = ?` | Clustered lookup |
| audit_logs | ix_audit_logs_1 | tenant_id, created_at, id | Nonunique | `tenant_id = ? AND (created_at, id) < (?, ?) ORDER BY created_at DESC, id DESC LIMIT 50` | audit cursor |
| audit_logs | ix_audit_logs_2 | tenant_id, actor_user_id | Nonunique | `tenant_id = ? AND actor_user_id = ?` | parent check and child lookup |
| source_dependencies | PRIMARY | id | Unique | `id = ?` | Clustered lookup |
| source_dependencies | uq_source_dependencies_1 | tenant_id, project_id, upstream_id, downstream_id | Unique | `tenant_id = ? AND project_id = ? AND upstream_id = ? AND downstream_id = ?` | Identity enforcement |
| source_dependencies | ix_source_dependencies_2 | tenant_id, project_id, downstream_id | Nonunique | `tenant_id = ? AND project_id = ? AND downstream_id = ?` | parent check and child lookup |
| outbox_events | PRIMARY | id | Unique | `id = ?` | Clustered lookup |
| outbox_events | uq_outbox_events_1 | message_id | Unique | `message_id = ?` | Identity enforcement |
| outbox_events | uq_outbox_events_2 | tenant_id, message_id | Unique | `tenant_id = ? AND message_id = ?` | Identity enforcement |
| outbox_events | ix_outbox_events_3 | status, next_attempt_at, id | Nonunique | `status = ? AND next_attempt_at <= ? ORDER BY next_attempt_at, id LIMIT 20` | due work |
| outbox_events | ix_outbox_events_4 | status, lease_until, id | Nonunique | `status = ? AND lease_until <= ? ORDER BY lease_until, id LIMIT 20` | expired claims |
| processed_messages | PRIMARY | id | Unique | `id = ?` | Clustered lookup |
| processed_messages | uq_processed_messages_1 | tenant_id, consumer_name, message_id | Unique | `tenant_id = ? AND consumer_name = ? AND message_id = ?` | Identity enforcement |
| processed_messages | ix_processed_messages_2 | tenant_id, message_id | Nonunique | `tenant_id = ? AND message_id = ?` | parent check and child lookup |
| knowledge_documents | PRIMARY | id | Unique | `id = ?` | Clustered lookup |
| knowledge_documents | uq_knowledge_documents_1 | public_id | Unique | `public_id = ?` | Identity enforcement |
| knowledge_documents | uq_knowledge_documents_2 | tenant_id, id | Unique | `tenant_id = ? AND id = ?` | Scoped parent key |
| knowledge_documents | uq_knowledge_documents_3 | tenant_id, project_id, id | Unique | `tenant_id = ? AND project_id = ? AND id = ?` | Scoped parent key |
| knowledge_documents | ix_knowledge_documents_4 | tenant_id, id, active_version_id | Nonunique | `tenant_id = ? AND id = ? AND active_version_id = ?` | parent check and child lookup |
| document_versions | PRIMARY | id | Unique | `id = ?` | Clustered lookup |
| document_versions | uq_document_versions_1 | public_id | Unique | `public_id = ?` | Identity enforcement |
| document_versions | uq_document_versions_2 | tenant_id, document_id, id | Unique | `tenant_id = ? AND document_id = ? AND id = ?` | Scoped parent key |
| document_versions | uq_document_versions_3 | tenant_id, document_id, version_no | Unique | `tenant_id = ? AND document_id = ? AND version_no = ?` | Identity enforcement |
| document_versions | uq_document_versions_4 | tenant_id, id | Unique | `tenant_id = ? AND id = ?` | Scoped parent key |
| knowledge_chunks | PRIMARY | id | Unique | `id = ?` | Clustered lookup |
| knowledge_chunks | uq_knowledge_chunks_1 | tenant_id, document_version_id, chunk_no | Unique | `tenant_id = ? AND document_version_id = ? AND chunk_no = ?` | Identity enforcement |
| knowledge_chunks | uq_knowledge_chunks_2 | vector_id | Unique | `vector_id = ?` | Identity enforcement |
| ai_investigations | PRIMARY | id | Unique | `id = ?` | Clustered lookup |
| ai_investigations | uq_ai_investigations_1 | public_id | Unique | `public_id = ?` | Identity enforcement |
| ai_investigations | uq_ai_investigations_2 | tenant_id, requested_by, idempotency_key | Unique | `tenant_id = ? AND requested_by = ? AND idempotency_key = ?` | Identity enforcement |
| ai_investigations | uq_ai_investigations_3 | tenant_id, id | Unique | `tenant_id = ? AND id = ?` | Scoped parent key |
| ai_investigations | ix_ai_investigations_4 | status, next_attempt_at, id | Nonunique | `status = ? AND next_attempt_at <= ? ORDER BY next_attempt_at, id LIMIT 20` | due work |
| ai_investigations | ix_ai_investigations_5 | status, lease_until, id | Nonunique | `status = ? AND lease_until <= ? ORDER BY lease_until, id LIMIT 20` | expired claims |
| ai_investigations | ix_ai_investigations_6 | tenant_id, project_id, incident_id | Nonunique | `tenant_id = ? AND project_id = ? AND incident_id = ?` | parent check and child lookup |
| investigation_evidence | PRIMARY | id | Unique | `id = ?` | Clustered lookup |
| investigation_evidence | uq_investigation_evidence_1 | tenant_id, investigation_id, citation_no | Unique | `tenant_id = ? AND investigation_id = ? AND citation_no = ?` | Identity enforcement |
| investigation_evidence | ix_investigation_evidence_2 | expires_at | Nonunique | `expires_at <= ? ORDER BY expires_at LIMIT 100` | expiry scan |
| notification_deliveries | PRIMARY | id | Unique | `id = ?` | Clustered lookup |
| notification_deliveries | uq_notification_deliveries_1 | tenant_id, delivery_key | Unique | `tenant_id = ? AND delivery_key = ?` | Identity enforcement |
| notification_deliveries | ix_notification_deliveries_2 | status, next_attempt_at, id | Nonunique | `status = ? AND next_attempt_at <= ? ORDER BY next_attempt_at, id LIMIT 20` | due work |
| notification_deliveries | ix_notification_deliveries_3 | tenant_id, incident_id | Nonunique | `tenant_id = ? AND incident_id = ?` | parent check and child lookup |
| tenant_usage_windows | PRIMARY | id | Unique | `id = ?` | Clustered lookup |
| tenant_usage_windows | uq_tenant_usage_windows_1 | tenant_id, usage_kind, starts_at, ends_at | Unique | `tenant_id = ? AND usage_kind = ? AND starts_at = ? AND ends_at = ?` | Identity enforcement |

For descending incident pages use last_seen_at and id under a fixed project and status. Compare tuple plans with expanded ranges. Live updates can move rows between pages. For bounded receipt intervals add lower and upper received_at bounds. Avoid deep OFFSET and indexing JSON by default. Review engine-created FK indexes for duplication. See [official references](../DATABASE_DESIGN.md).
