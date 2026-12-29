# Logical and module ER diagrams

Proposed MySQL model. Read left to right as parent to child. A circle permits zero, a bar means one and a crow's foot means many. Keys shown are physical columns. Dashed lines indicate non-identifying relationships. PK and FK together mark membership identity. Each detail view is an induced subset. Omitted parents remain mandatory where specified in the [dictionary](DATA_DICTIONARY.md). Direct tenant links appear in the full view. Labels identify the non-tenant join field, including distinct upstream and downstream roles.

## Complete logical schema

Ownership uses tenant_id throughout except global accounts, their sessions and tenant roots. Optional notification and later usage records are included for planning.

```mermaid
erDiagram
    users {
        BIGINT id PK
    }
    tenants {
        BIGINT id PK
    }
    tenant_memberships {
        BIGINT tenant_id PK, FK
        BIGINT user_id PK, FK
    }
    refresh_sessions {
        BIGINT id PK
        BIGINT user_id FK
    }
    projects {
        BIGINT id PK
        BIGINT tenant_id FK
    }
    data_sources {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT project_id FK
    }
    api_keys {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT source_id FK
    }
    data_contracts {
        BIGINT id PK, FK
        BIGINT tenant_id FK
        BIGINT source_id FK
        BIGINT active_version_id FK
    }
    contract_versions {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT contract_id FK
    }
    ingestion_batches {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT source_id FK
    }
    batch_payloads {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT batch_id FK
    }
    batch_contract_pins {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT batch_id FK
        BIGINT source_id FK
        VARCHAR event_type FK
        BIGINT contract_id FK
        BIGINT version_id FK
    }
    batch_validation_summaries {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT batch_id FK
    }
    validation_failures {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT batch_id FK
        VARCHAR event_type FK
    }
    quality_rules {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT source_id FK
    }
    metric_windows {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT source_id FK
        BIGINT rule_id FK
    }
    incidents {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT project_id FK
        BIGINT source_id FK
        BIGINT contract_id FK
        VARCHAR event_type FK
        BIGINT version_id FK
        BIGINT rule_id FK
    }
    incident_events {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT incident_id FK
        BIGINT actor_user_id FK
    }
    audit_logs {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT actor_user_id FK
    }
    source_dependencies {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT project_id FK
        BIGINT upstream_id FK
        BIGINT downstream_id FK
    }
    outbox_events {
        BIGINT id PK
        BIGINT tenant_id FK
    }
    processed_messages {
        BIGINT id PK
        BIGINT tenant_id FK
        CHAR message_id FK
    }
    knowledge_documents {
        BIGINT id PK, FK
        BIGINT tenant_id FK
        BIGINT project_id FK
        BIGINT active_version_id FK
    }
    document_versions {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT document_id FK
    }
    knowledge_chunks {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT document_version_id FK
    }
    ai_investigations {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT project_id FK
        BIGINT incident_id FK
        BIGINT requested_by FK
    }
    investigation_evidence {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT investigation_id FK
    }
    notification_deliveries {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT incident_id FK
    }
    tenant_usage_windows {
        BIGINT id PK
        BIGINT tenant_id FK
    }
    tenants ||--o{ tenant_memberships : "tenant_id"
    users ||--o{ tenant_memberships : "user_id"
    users ||..o{ refresh_sessions : "user_id"
    tenants ||..o{ projects : "tenant_id"
    projects ||..o{ data_sources : "project_id"
    tenants ||..o{ data_sources : "tenant_id"
    data_sources ||..o{ api_keys : "source_id"
    tenants ||..o{ api_keys : "tenant_id"
    contract_versions |o..o| data_contracts : "active_version_id"
    data_sources ||..o{ data_contracts : "source_id"
    tenants ||..o{ data_contracts : "tenant_id"
    data_contracts ||..o{ contract_versions : "contract_id"
    tenants ||..o{ contract_versions : "tenant_id"
    data_sources ||..o{ ingestion_batches : "source_id"
    tenants ||..o{ ingestion_batches : "tenant_id"
    ingestion_batches ||..o| batch_payloads : "batch_id"
    tenants ||..o{ batch_payloads : "tenant_id"
    data_contracts ||..o{ batch_contract_pins : "source_id + contract_id + event_type"
    contract_versions ||..o{ batch_contract_pins : "contract_id + version_id"
    ingestion_batches ||..o{ batch_contract_pins : "source_id + batch_id"
    tenants ||..o{ batch_contract_pins : "tenant_id"
    ingestion_batches ||..o| batch_validation_summaries : "batch_id"
    tenants ||..o{ batch_validation_summaries : "tenant_id"
    batch_contract_pins ||..o{ validation_failures : "batch_id + event_type"
    tenants ||..o{ validation_failures : "tenant_id"
    data_sources ||..o{ quality_rules : "source_id"
    tenants ||..o{ quality_rules : "tenant_id"
    quality_rules ||..o{ metric_windows : "source_id + rule_id"
    tenants ||..o{ metric_windows : "tenant_id"
    data_contracts |o..o{ incidents : "source_id + contract_id + event_type"
    contract_versions |o..o{ incidents : "contract_id + version_id"
    data_sources ||..o{ incidents : "project_id + source_id"
    quality_rules |o..o{ incidents : "source_id + rule_id"
    tenants ||..o{ incidents : "tenant_id"
    tenant_memberships |o..o{ incident_events : "actor_user_id"
    incidents ||..o{ incident_events : "incident_id"
    tenants ||..o{ incident_events : "tenant_id"
    tenant_memberships |o..o{ audit_logs : "actor_user_id"
    tenants ||..o{ audit_logs : "tenant_id"
    data_sources ||..o{ source_dependencies : "project_id + downstream_id"
    data_sources ||..o{ source_dependencies : "project_id + upstream_id"
    tenants ||..o{ source_dependencies : "tenant_id"
    tenants ||..o{ outbox_events : "tenant_id"
    outbox_events ||..o{ processed_messages : "message_id"
    tenants ||..o{ processed_messages : "tenant_id"
    document_versions |o..o| knowledge_documents : "active_version_id"
    projects ||..o{ knowledge_documents : "project_id"
    tenants ||..o{ knowledge_documents : "tenant_id"
    knowledge_documents ||..o{ document_versions : "document_id"
    tenants ||..o{ document_versions : "tenant_id"
    document_versions ||..o{ knowledge_chunks : "document_version_id"
    tenants ||..o{ knowledge_chunks : "tenant_id"
    incidents ||..o{ ai_investigations : "project_id + incident_id"
    tenant_memberships ||..o{ ai_investigations : "requested_by"
    tenants ||..o{ ai_investigations : "tenant_id"
    ai_investigations ||..o{ investigation_evidence : "investigation_id"
    tenants ||..o{ investigation_evidence : "tenant_id"
    incidents ||..o{ notification_deliveries : "incident_id"
    tenants ||..o{ notification_deliveries : "tenant_id"
    tenants ||..o{ tenant_usage_windows : "tenant_id"
```

## Identity and tenancy

Each membership needs one user and one tenant. The owner minimum requires a transaction. A refresh family belongs to one global user.

```mermaid
erDiagram
    users {
        BIGINT id PK
    }
    tenants {
        BIGINT id PK
    }
    tenant_memberships {
        BIGINT tenant_id PK, FK
        BIGINT user_id PK, FK
    }
    refresh_sessions {
        BIGINT id PK
        BIGINT user_id FK
    }
    tenants ||--o{ tenant_memberships : "tenant_id"
    users ||--o{ tenant_memberships : "user_id"
    users ||..o{ refresh_sessions : "user_id"
```

## Projects and producer credentials

Both edge endpoints match the same tenant and project. A key binds only one source.

```mermaid
erDiagram
    tenants {
        BIGINT id PK
    }
    projects {
        BIGINT id PK
        BIGINT tenant_id FK
    }
    data_sources {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT project_id FK
    }
    api_keys {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT source_id FK
    }
    source_dependencies {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT project_id FK
        BIGINT upstream_id FK
        BIGINT downstream_id FK
    }
    tenant_usage_windows {
        BIGINT id PK
        BIGINT tenant_id FK
    }
    tenants ||..o{ projects : "tenant_id"
    projects ||..o{ data_sources : "project_id"
    tenants ||..o{ data_sources : "tenant_id"
    data_sources ||..o{ api_keys : "source_id"
    tenants ||..o{ api_keys : "tenant_id"
    data_sources ||..o{ source_dependencies : "project_id + downstream_id"
    data_sources ||..o{ source_dependencies : "project_id + upstream_id"
    tenants ||..o{ source_dependencies : "tenant_id"
    tenants ||..o{ tenant_usage_windows : "tenant_id"
```

## Contract registry and ingestion

The active pointer includes tenant and parent contract ID. The pin joins the batch by tenant and source, the contract by tenant, source and event type, and the version by tenant and contract. A retained batch has exactly one payload, then zero after expiry.

```mermaid
erDiagram
    data_sources {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT project_id FK
    }
    data_contracts {
        BIGINT id PK, FK
        BIGINT tenant_id FK
        BIGINT source_id FK
        BIGINT active_version_id FK
    }
    contract_versions {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT contract_id FK
    }
    ingestion_batches {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT source_id FK
    }
    batch_payloads {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT batch_id FK
    }
    batch_contract_pins {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT batch_id FK
        BIGINT source_id FK
        VARCHAR event_type FK
        BIGINT contract_id FK
        BIGINT version_id FK
    }
    contract_versions |o..o| data_contracts : "active_version_id"
    data_sources ||..o{ data_contracts : "source_id"
    data_contracts ||..o{ contract_versions : "contract_id"
    data_sources ||..o{ ingestion_batches : "source_id"
    ingestion_batches ||..o| batch_payloads : "batch_id"
    data_contracts ||..o{ batch_contract_pins : "source_id + contract_id + event_type"
    contract_versions ||..o{ batch_contract_pins : "contract_id + version_id"
    ingestion_batches ||..o{ batch_contract_pins : "source_id + batch_id"
```

## Validation and quality

Evidence attaches by tenant, batch and event type. A completed batch requires one summary by application invariant. Window contributions are transaction effects, without an extra join table.

```mermaid
erDiagram
    data_sources {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT project_id FK
    }
    ingestion_batches {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT source_id FK
    }
    batch_contract_pins {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT batch_id FK
        BIGINT source_id FK
        VARCHAR event_type FK
        BIGINT contract_id FK
        BIGINT version_id FK
    }
    batch_validation_summaries {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT batch_id FK
    }
    validation_failures {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT batch_id FK
        VARCHAR event_type FK
    }
    quality_rules {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT source_id FK
    }
    metric_windows {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT source_id FK
        BIGINT rule_id FK
    }
    data_sources ||..o{ ingestion_batches : "source_id"
    ingestion_batches ||..o{ batch_contract_pins : "source_id + batch_id"
    ingestion_batches ||..o| batch_validation_summaries : "batch_id"
    batch_contract_pins ||..o{ validation_failures : "batch_id + event_type"
    data_sources ||..o{ quality_rules : "source_id"
    quality_rules ||..o{ metric_windows : "source_id + rule_id"
```

## Incidents and audit

Nullable contract fields must be present together. Rule and contract identities share the source. Actor references keep removed membership rows. Audit UUIDs are history labels, not polymorphic links.

```mermaid
erDiagram
    tenant_memberships {
        BIGINT tenant_id PK, FK
        BIGINT user_id PK, FK
    }
    projects {
        BIGINT id PK
        BIGINT tenant_id FK
    }
    data_sources {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT project_id FK
    }
    data_contracts {
        BIGINT id PK, FK
        BIGINT tenant_id FK
        BIGINT source_id FK
        BIGINT active_version_id FK
    }
    contract_versions {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT contract_id FK
    }
    quality_rules {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT source_id FK
    }
    incidents {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT project_id FK
        BIGINT source_id FK
        BIGINT contract_id FK
        VARCHAR event_type FK
        BIGINT version_id FK
        BIGINT rule_id FK
    }
    incident_events {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT incident_id FK
        BIGINT actor_user_id FK
    }
    audit_logs {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT actor_user_id FK
    }
    notification_deliveries {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT incident_id FK
    }
    projects ||..o{ data_sources : "project_id"
    contract_versions |o..o| data_contracts : "active_version_id"
    data_sources ||..o{ data_contracts : "source_id"
    data_contracts ||..o{ contract_versions : "contract_id"
    data_sources ||..o{ quality_rules : "source_id"
    data_contracts |o..o{ incidents : "source_id + contract_id + event_type"
    contract_versions |o..o{ incidents : "contract_id + version_id"
    data_sources ||..o{ incidents : "project_id + source_id"
    quality_rules |o..o{ incidents : "source_id + rule_id"
    tenant_memberships |o..o{ incident_events : "actor_user_id"
    incidents ||..o{ incident_events : "incident_id"
    tenant_memberships |o..o{ audit_logs : "actor_user_id"
    incidents ||..o{ notification_deliveries : "incident_id"
```

## Messaging and recovery

The outbox job_key is a logical operation digest, not a batch FK. The outbox can serve multiple job kinds. The consumer joins the retained intent by tenant and stable message_id.

```mermaid
erDiagram
    tenants {
        BIGINT id PK
    }
    ingestion_batches {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT source_id FK
    }
    outbox_events {
        BIGINT id PK
        BIGINT tenant_id FK
    }
    processed_messages {
        BIGINT id PK
        BIGINT tenant_id FK
        CHAR message_id FK
    }
    tenants ||..o{ ingestion_batches : "tenant_id"
    tenants ||..o{ outbox_events : "tenant_id"
    outbox_events ||..o{ processed_messages : "message_id"
    tenants ||..o{ processed_messages : "tenant_id"
```

## Knowledge and AI

The active version belongs to its document. Project membership of an incident is part of the investigation FK. Evidence snapshots reference historical labels. Live retrieval requires separate checks.

```mermaid
erDiagram
    tenant_memberships {
        BIGINT tenant_id PK, FK
        BIGINT user_id PK, FK
    }
    projects {
        BIGINT id PK
        BIGINT tenant_id FK
    }
    incidents {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT project_id FK
        BIGINT source_id FK
        BIGINT contract_id FK
        VARCHAR event_type FK
        BIGINT version_id FK
        BIGINT rule_id FK
    }
    knowledge_documents {
        BIGINT id PK, FK
        BIGINT tenant_id FK
        BIGINT project_id FK
        BIGINT active_version_id FK
    }
    document_versions {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT document_id FK
    }
    knowledge_chunks {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT document_version_id FK
    }
    ai_investigations {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT project_id FK
        BIGINT incident_id FK
        BIGINT requested_by FK
    }
    investigation_evidence {
        BIGINT id PK
        BIGINT tenant_id FK
        BIGINT investigation_id FK
    }
    document_versions |o..o| knowledge_documents : "active_version_id"
    projects ||..o{ knowledge_documents : "project_id"
    knowledge_documents ||..o{ document_versions : "document_id"
    document_versions ||..o{ knowledge_chunks : "document_version_id"
    incidents ||..o{ ai_investigations : "project_id + incident_id"
    tenant_memberships ||..o{ ai_investigations : "requested_by"
    ai_investigations ||..o{ investigation_evidence : "investigation_id"
```
