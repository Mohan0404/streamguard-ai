# Retention and recovery policy

These are proposed review targets for engineering tests, **not approved legal or business requirements**. The [PRD](../PRODUCT_REQUIREMENTS.md) proposes seven days for raw events and 90 days for metrics. All other durations below are new planning assumptions. Obtain privacy and recovery review before adoption. Enforce access expiry separately from physical deletion.

| Record | Proposed clock | Cleanup gate and dependencies |
| --- | --- | --- |
| users, tenants, tenant_memberships | Account lifetime plus 30 days after closure | Disable access first. Pseudonymize personal attributes while preserving minimal historical actor keys. Resolve owner replacement and dependent references. |
| projects, data_sources, api_keys | Active lifetime plus 90 days after archival | Disable keys immediately. Retire verifiers after retry and investigation needs. Keep scoped parents until dependents clear. |
| refresh_sessions | Proposed seven-day session, then 30 days for replay review | Revoke family on reuse. Keep consumed digests until every successor has expired plus review period. |
| batch_payloads | Seven days from receipt | Remove bytes or exact object version and row only after terminal work and reconciliation. Never persist raw events in the timeline. |
| ingestion_batches and idempotency keys | 90 days after terminal status, at least 30 days from receipt for supported request retries | Keep identity and hash together until all replay, pin and reporting dependencies clear. Reject changed requests while retained. Beyond purge no retry guarantee. |
| batch_contract_pins and batch_validation_summaries | Batch lifetime | Keep with metadata for explanations, then remove children first. Historical results remain explainable after raw expiry, full replay then becomes impossible. |
| validation_failures | 30 days after completion | Redact earlier on request. Preserve counts, remove capped samples before pins. Never use samples as full replay input. |
| data_contracts and contract_versions | Active lifetime plus one year from retirement, extended through last reference | Preserve immutable publications for all pinned batches and referenced incidents. No in-place schema replacement. |
| quality_rules and metric_windows | 90 days after window end for metrics | Keep revisions until windows and incidents release them. Reconcile partial windows before raw expiry and archive only finalized totals. |
| incidents and incident_events | One year after resolution | Preserve active history, dedup identities through replay and dependent investigation records. Strip sensitive snapshots separately. |
| audit_logs | One year from action | Restricted append access, privileged scheduled purge, no credential or payload copies. Preserve redacted resource labels. |
| source_dependencies | Until removal | Audit edits and remove invalid links before retiring sources. Historical impact is an authorized snapshot. |
| outbox_events | At least 90 days after confirmed or final disposition | Resolve undelivered work and all replay eligibility first. Keep parent through last consumer marker. |
| processed_messages | At least 90 days from handling and through maximum replay horizon | Retain through broker redelivery, retry, dead-letter replay and restore windows plus safety margin. Delete before outbox parent. |
| knowledge_documents and document_versions | Until deletion or replacement under owner policy | Revoke visibility on deletion, target physical cleanup within 24 hours. Retain only tombstone, hashes and revision metadata needed for reconciliation. |
| knowledge_chunks and ChromaDB vectors | Parent eligibility plus cleanup interval | Delete vectors by exact scoped ID, verify absence and remove manifests last. Sweep superseded versions, partial jobs and stale rebuilds. |
| ai_investigations and investigation_evidence | Proposed 90 days after terminal result and 30 days for evidence | Redact citations and affected report passages immediately on access loss or deletion. Retain request hashes through retry horizon. Keep minimized usage totals separately. |
| notification_deliveries | 30 days from confirmed or final disposition | Resolve uncertain provider outcomes first. Audit authorized replay. |
| tenant_usage_windows | One year after interval closes | Retain through quota reconciliation and any approved dispute window. Remove customer content entirely. |

## Cleanup protocol

1. Restrict cleanup jobs by role and tenant. Use small keyset pages and recheck status, active references, claim token and expiry under a short lock before removing rows. Track counts, failures and oldest overdue item without raw records.
2. Bound raw retention. Alert before expiry on unresolved processing. Block ordinary access at deadline. Drain or explicitly terminate and audit failed work before deleting inputs. Escalate conflicts between mandatory erasure, holds and recovery immediately. No silent extension or indefinite retry.
3. Proposed manual replay horizon is 30 days for jobs with retained inputs. Raw-dependent replay is shorter and ends at payload deletion. Reject older jobs unless an approved restoration and reconciliation plan reconstructs their identities. Do not expire markers while transport, operator or backup paths can reintroduce eligible work. Retain failed records until disposition.
4. For shared storage use immutable version references. Reconcile upload outcomes and uncertain commits. After a proposed 24-hour grace period, fence unfinished upload attempts, exclude any live or pending reference and recheck before deletion. Require bounded upload-to-commit time and prevent adoption of expired candidates. Verify removal of prior object versions, not just a delete marker. No MySQL transaction spans object calls.
5. On document erasure immediately exclude content in authorization, retrieval, report display and caches. Queue idempotent purge, reconcile index and storage, and record completion or exceptions. An old indexing worker must never restore eligibility. Escalate failed deletion targets.

## Backup and restore

Propose encrypted, access-restricted rolling backups with a 14-day recovery window subject to approval. Raw data may remain in protected backups after live expiry. If mandatory deadlines include backups, shorten coverage or approve an alternative before collecting data. Set recovery point and recovery time objectives before deployment.

Restore into isolation with dispatch and outbound calls disabled. Apply current revocations, deletion history and expired-data filters from an independently retained, protected recovery record before enabling reads. Verify backup age, immutable references, counts, latest acknowledged batches and active contract links. Reconcile pending leases, outbox state, consumer markers and provider outcomes against surviving transport state. Clear Redis and rebuild vector data only from authorized originals. Re-enable workers in stages. Block reopening on missing deletion evidence, tenant leakage or unexplained lost work. Record actual loss and elapsed recovery time in future drills.
