# Physical data dictionary

Illustrative MySQL 8.4 only. **Never executed.** Apply each deferred ALTER immediately after the corresponding versions table in a future reviewed migration. DDL below defines all types, defaults, nullability, generated expressions, named constraints and ordered indexes. Omitted FK actions default to restrictive InnoDB behavior. PRIMARY is the primary index name. Required inputs have no default unless explicit or generated. Omitted optional inputs default to NULL. Generated active keys return NULL outside their live state.

Every record is confidential. Restricted records require additional redaction and access control. Examples are fragments. See [query catalogue](INDEXING_STRATEGY.md), [transaction tests](TRANSACTION_DESIGN.md) and [retention rules](RETENTION_STRATEGY.md). Stage identifies earliest table use. Later columns can be introduced with consuming features. Test every FK against wrong tenant and missing parent.

## 1. users

Identity · MVP · Slice foundation · Restricted · FR-001 / TEST-FR-001

Pseudonymize after closure. Example fragment — email_normalized = reader@example.invalid.

```sql
CREATE TABLE users (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `public_id` CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
  `email_normalized` VARCHAR(254) NOT NULL,
  `password_hash` VARCHAR(255) NOT NULL,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  `status` VARCHAR(24) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY uq_users_1 (`public_id`),
  UNIQUE KEY uq_users_2 (`email_normalized`),
  CONSTRAINT ck_users_1 CHECK (status IN ('active','disabled'))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;
```

## 2. tenants

Tenancy · MVP · Slice foundation · Confidential · FR-004 / TEST-FR-004

Suspend before offboarding. Example fragment — name = Retail.

```sql
CREATE TABLE tenants (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `public_id` CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
  `name` VARCHAR(120) NOT NULL,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  `status` VARCHAR(24) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY uq_tenants_1 (`public_id`),
  CONSTRAINT ck_tenants_1 CHECK (status IN ('active','suspended'))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;
```

## 3. tenant_memberships

Tenancy · MVP · Slice foundation · Confidential · FR-005 / TEST-FR-005

Keep removed actor links. Example fragment — role_name = owner.

```sql
CREATE TABLE tenant_memberships (
  `tenant_id` BIGINT UNSIGNED NOT NULL,
  `user_id` BIGINT UNSIGNED NOT NULL,
  `role_name` VARCHAR(16) NOT NULL,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  `status` VARCHAR(24) NOT NULL,
  PRIMARY KEY (`tenant_id`, `user_id`),
  KEY ix_tenant_memberships_1 (`user_id`, `tenant_id`),
  KEY ix_tenant_memberships_2 (`tenant_id`, `status`, `role_name`, `user_id`),
  CONSTRAINT ck_tenant_memberships_1 CHECK (status IN ('active','removed')),
  CONSTRAINT ck_tenant_memberships_2 CHECK (role_name IN ('owner','admin','engineer','viewer')),
  CONSTRAINT fk_tenant_memberships_1 FOREIGN KEY (`tenant_id`) REFERENCES tenants (`id`),
  CONSTRAINT fk_tenant_memberships_2 FOREIGN KEY (`user_id`) REFERENCES users (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;
```

## 4. refresh_sessions

Identity · MVP · Slice foundation · Restricted · FR-002 / TEST-FR-002

Rotate once and retain through replay review. Example fragment — two rotations per family.

```sql
CREATE TABLE refresh_sessions (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `user_id` BIGINT UNSIGNED NOT NULL,
  `family_id` CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
  `token_digest` BINARY(32) NOT NULL,
  `expires_at` DATETIME(6) NOT NULL,
  `consumed_at` DATETIME(6) NULL DEFAULT NULL,
  `revoked_at` DATETIME(6) NULL DEFAULT NULL,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  PRIMARY KEY (`id`),
  UNIQUE KEY uq_refresh_sessions_1 (`token_digest`),
  UNIQUE KEY uq_refresh_sessions_2 (`user_id`, `family_id`, `id`),
  KEY ix_refresh_sessions_3 (`expires_at`),
  CONSTRAINT fk_refresh_sessions_1 FOREIGN KEY (`user_id`) REFERENCES users (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;
```

## 5. projects

Projects · MVP · Slice foundation · Confidential · FR-006 / TEST-FR-006

Archive with child history. Example fragment — name = Checkout.

```sql
CREATE TABLE projects (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `public_id` CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
  `tenant_id` BIGINT UNSIGNED NOT NULL,
  `name` VARCHAR(120) NOT NULL,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  `status` VARCHAR(24) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY uq_projects_1 (`public_id`),
  UNIQUE KEY uq_projects_2 (`tenant_id`, `id`),
  UNIQUE KEY uq_projects_3 (`tenant_id`, `name`),
  CONSTRAINT ck_projects_1 CHECK (status IN ('active','archived')),
  CONSTRAINT fk_projects_1 FOREIGN KEY (`tenant_id`) REFERENCES tenants (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;
```

## 6. data_sources

Sources · MVP · Slice foundation · Confidential · FR-007 / TEST-FR-007

Disable without resetting receipt. Example fragment — name = Orders.

```sql
CREATE TABLE data_sources (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `public_id` CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
  `tenant_id` BIGINT UNSIGNED NOT NULL,
  `project_id` BIGINT UNSIGNED NOT NULL,
  `name` VARCHAR(120) NOT NULL,
  `last_received_at` DATETIME(6) NULL DEFAULT NULL,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  `status` VARCHAR(24) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY uq_data_sources_1 (`public_id`),
  UNIQUE KEY uq_data_sources_2 (`tenant_id`, `id`),
  UNIQUE KEY uq_data_sources_3 (`tenant_id`, `project_id`, `id`),
  UNIQUE KEY uq_data_sources_4 (`tenant_id`, `project_id`, `name`),
  CONSTRAINT ck_data_sources_1 CHECK (status IN ('active','disabled')),
  CONSTRAINT fk_data_sources_1 FOREIGN KEY (`tenant_id`, `project_id`) REFERENCES projects (`tenant_id`, `id`),
  CONSTRAINT fk_data_sources_2 FOREIGN KEY (`tenant_id`) REFERENCES tenants (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;
```

## 7. api_keys

Credentials · MVP · Slice foundation · Restricted · FR-008 / TEST-FR-008

Revoke independently. Example fragment — revoked_at = NULL.

```sql
CREATE TABLE api_keys (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `public_id` CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
  `tenant_id` BIGINT UNSIGNED NOT NULL,
  `source_id` BIGINT UNSIGNED NOT NULL,
  `lookup_prefix` VARBINARY(128) NOT NULL,
  `key_digest` BINARY(32) NOT NULL,
  `expires_at` DATETIME(6) NULL DEFAULT NULL,
  `revoked_at` DATETIME(6) NULL DEFAULT NULL,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  PRIMARY KEY (`id`),
  UNIQUE KEY uq_api_keys_1 (`public_id`),
  UNIQUE KEY uq_api_keys_2 (`lookup_prefix`),
  UNIQUE KEY uq_api_keys_3 (`key_digest`),
  KEY ix_api_keys_4 (`tenant_id`, `source_id`, `revoked_at`),
  CONSTRAINT fk_api_keys_1 FOREIGN KEY (`tenant_id`, `source_id`) REFERENCES data_sources (`tenant_id`, `id`),
  CONSTRAINT fk_api_keys_2 FOREIGN KEY (`tenant_id`) REFERENCES tenants (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;
```

## 8. data_contracts

Contracts · MVP · Slice foundation · Confidential · FR-010 / TEST-FR-010

Keep with historical pins. Example fragment — event_type = order.created.

```sql
CREATE TABLE data_contracts (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `public_id` CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
  `tenant_id` BIGINT UNSIGNED NOT NULL,
  `source_id` BIGINT UNSIGNED NOT NULL,
  `event_type` VARCHAR(120) NOT NULL,
  `active_version_id` BIGINT UNSIGNED NULL DEFAULT NULL,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  PRIMARY KEY (`id`),
  UNIQUE KEY uq_data_contracts_1 (`public_id`),
  UNIQUE KEY uq_data_contracts_2 (`tenant_id`, `source_id`, `event_type`),
  UNIQUE KEY uq_data_contracts_3 (`tenant_id`, `source_id`, `id`, `event_type`),
  UNIQUE KEY uq_data_contracts_4 (`tenant_id`, `id`),
  KEY ix_data_contracts_5 (`tenant_id`, `id`, `active_version_id`),
  CONSTRAINT fk_data_contracts_2 FOREIGN KEY (`tenant_id`, `source_id`) REFERENCES data_sources (`tenant_id`, `id`),
  CONSTRAINT fk_data_contracts_3 FOREIGN KEY (`tenant_id`) REFERENCES tenants (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;
```

## 9. contract_versions

Contracts · MVP · Slice foundation · Confidential · FR-011 / TEST-FR-011

Immutable after insert. Example fragment — version_no = 2.

```sql
CREATE TABLE contract_versions (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `public_id` CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
  `tenant_id` BIGINT UNSIGNED NOT NULL,
  `contract_id` BIGINT UNSIGNED NOT NULL,
  `version_no` INT UNSIGNED NOT NULL,
  `schema_body` JSON NOT NULL,
  `schema_hash` BINARY(32) NOT NULL,
  `policy_revision` VARCHAR(40) NOT NULL,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  PRIMARY KEY (`id`),
  UNIQUE KEY uq_contract_versions_1 (`public_id`),
  UNIQUE KEY uq_contract_versions_2 (`tenant_id`, `contract_id`, `version_no`),
  UNIQUE KEY uq_contract_versions_3 (`tenant_id`, `contract_id`, `id`),
  CONSTRAINT ck_contract_versions_1 CHECK (version_no > 0),
  CONSTRAINT fk_contract_versions_1 FOREIGN KEY (`tenant_id`, `contract_id`) REFERENCES data_contracts (`tenant_id`, `id`),
  CONSTRAINT fk_contract_versions_2 FOREIGN KEY (`tenant_id`) REFERENCES tenants (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;

ALTER TABLE data_contracts ADD CONSTRAINT fk_data_contracts_1 FOREIGN KEY (`tenant_id`, `id`, `active_version_id`) REFERENCES contract_versions (`tenant_id`, `contract_id`, `id`);
```

## 10. ingestion_batches

Ingestion · MVP · Slice foundation · Confidential · FR-014 / TEST-FR-014

Keep job after payload expiry. Example fragment — event_count = 10.

```sql
CREATE TABLE ingestion_batches (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `public_id` CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
  `tenant_id` BIGINT UNSIGNED NOT NULL,
  `source_id` BIGINT UNSIGNED NOT NULL,
  `idempotency_key` VARBINARY(128) NOT NULL,
  `request_hash` BINARY(32) NOT NULL,
  `received_at` DATETIME(6) NOT NULL,
  `event_count` INT UNSIGNED NOT NULL,
  `completed_at` DATETIME(6) NULL DEFAULT NULL,
  `claim_token` CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NULL DEFAULT NULL,
  `lease_until` DATETIME(6) NULL DEFAULT NULL,
  `attempt_count` INT UNSIGNED NOT NULL,
  `next_attempt_at` DATETIME(6) NOT NULL,
  `last_error_code` VARCHAR(64) NULL DEFAULT NULL,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  `status` VARCHAR(24) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY uq_ingestion_batches_1 (`public_id`),
  UNIQUE KEY uq_ingestion_batches_2 (`tenant_id`, `source_id`, `idempotency_key`),
  UNIQUE KEY uq_ingestion_batches_3 (`tenant_id`, `source_id`, `id`),
  UNIQUE KEY uq_ingestion_batches_4 (`tenant_id`, `id`),
  KEY ix_ingestion_batches_5 (`tenant_id`, `source_id`, `received_at`, `id`),
  KEY ix_ingestion_batches_6 (`status`, `next_attempt_at`, `id`),
  KEY ix_ingestion_batches_7 (`status`, `lease_until`, `id`),
  CONSTRAINT ck_ingestion_batches_1 CHECK (status IN ('pending','processing','completed','failed')),
  CONSTRAINT ck_ingestion_batches_2 CHECK (event_count BETWEEN 1 AND 100),
  CONSTRAINT ck_ingestion_batches_3 CHECK ((status = 'completed') = (completed_at IS NOT NULL)),
  CONSTRAINT ck_ingestion_batches_4 CHECK ((status = 'processing' AND claim_token IS NOT NULL AND lease_until IS NOT NULL) OR (status <> 'processing' AND claim_token IS NULL AND lease_until IS NULL)),
  CONSTRAINT fk_ingestion_batches_1 FOREIGN KEY (`tenant_id`, `source_id`) REFERENCES data_sources (`tenant_id`, `id`),
  CONSTRAINT fk_ingestion_batches_2 FOREIGN KEY (`tenant_id`) REFERENCES tenants (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;
```

## 11. batch_payloads

Ingestion · MVP · Slice foundation · Restricted · FR-015 / TEST-FR-015

Delete after processing and expiry. Example fragment — storage_backend = mysql.

```sql
CREATE TABLE batch_payloads (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `tenant_id` BIGINT UNSIGNED NOT NULL,
  `batch_id` BIGINT UNSIGNED NOT NULL,
  `storage_backend` VARCHAR(12) NOT NULL,
  `inline_bytes` MEDIUMBLOB NULL DEFAULT NULL,
  `object_ref` VARCHAR(512) NULL DEFAULT NULL,
  `payload_hash` BINARY(32) NOT NULL,
  `expires_at` DATETIME(6) NOT NULL,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  PRIMARY KEY (`id`),
  UNIQUE KEY uq_batch_payloads_1 (`tenant_id`, `batch_id`),
  KEY ix_batch_payloads_2 (`expires_at`),
  CONSTRAINT ck_batch_payloads_1 CHECK ((storage_backend = 'mysql' AND inline_bytes IS NOT NULL AND OCTET_LENGTH(inline_bytes) BETWEEN 1 AND 1048576 AND object_ref IS NULL) OR (storage_backend = 'object' AND inline_bytes IS NULL AND object_ref IS NOT NULL AND CHAR_LENGTH(object_ref) > 0)),
  CONSTRAINT fk_batch_payloads_1 FOREIGN KEY (`tenant_id`, `batch_id`) REFERENCES ingestion_batches (`tenant_id`, `id`),
  CONSTRAINT fk_batch_payloads_2 FOREIGN KEY (`tenant_id`) REFERENCES tenants (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;
```

## 12. batch_contract_pins

Ingestion · MVP · Slice foundation · Confidential · FR-013 / TEST-FR-013

Freeze at acceptance. Example fragment — event_type = order.created.

```sql
CREATE TABLE batch_contract_pins (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `tenant_id` BIGINT UNSIGNED NOT NULL,
  `batch_id` BIGINT UNSIGNED NOT NULL,
  `source_id` BIGINT UNSIGNED NOT NULL,
  `event_type` VARCHAR(120) NOT NULL,
  `contract_id` BIGINT UNSIGNED NOT NULL,
  `version_id` BIGINT UNSIGNED NOT NULL,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  PRIMARY KEY (`id`),
  UNIQUE KEY uq_batch_contract_pins_1 (`tenant_id`, `batch_id`, `event_type`),
  KEY ix_batch_contract_pins_2 (`tenant_id`, `source_id`, `contract_id`, `event_type`),
  KEY ix_batch_contract_pins_3 (`tenant_id`, `contract_id`, `version_id`),
  KEY ix_batch_contract_pins_4 (`tenant_id`, `source_id`, `batch_id`),
  CONSTRAINT fk_batch_contract_pins_1 FOREIGN KEY (`tenant_id`, `source_id`, `contract_id`, `event_type`) REFERENCES data_contracts (`tenant_id`, `source_id`, `id`, `event_type`),
  CONSTRAINT fk_batch_contract_pins_2 FOREIGN KEY (`tenant_id`, `contract_id`, `version_id`) REFERENCES contract_versions (`tenant_id`, `contract_id`, `id`),
  CONSTRAINT fk_batch_contract_pins_3 FOREIGN KEY (`tenant_id`, `source_id`, `batch_id`) REFERENCES ingestion_batches (`tenant_id`, `source_id`, `id`),
  CONSTRAINT fk_batch_contract_pins_4 FOREIGN KEY (`tenant_id`) REFERENCES tenants (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;
```

## 13. batch_validation_summaries

Validation · MVP · Slice foundation · Confidential · FR-017 / TEST-FR-017

Keep with batch. Example fragment — valid_count = 9.

```sql
CREATE TABLE batch_validation_summaries (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `tenant_id` BIGINT UNSIGNED NOT NULL,
  `batch_id` BIGINT UNSIGNED NOT NULL,
  `total_count` INT UNSIGNED NOT NULL,
  `valid_count` INT UNSIGNED NOT NULL,
  `invalid_count` INT UNSIGNED NOT NULL,
  `error_count` INT UNSIGNED NOT NULL,
  `invalid_positions` JSON NOT NULL,
  `evaluator_revision` VARCHAR(40) NOT NULL,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  PRIMARY KEY (`id`),
  UNIQUE KEY uq_batch_validation_summaries_1 (`tenant_id`, `batch_id`),
  CONSTRAINT ck_batch_validation_summaries_1 CHECK (total_count BETWEEN 1 AND 100 AND valid_count + invalid_count = total_count AND error_count >= invalid_count),
  CONSTRAINT fk_batch_validation_summaries_1 FOREIGN KEY (`tenant_id`, `batch_id`) REFERENCES ingestion_batches (`tenant_id`, `id`),
  CONSTRAINT fk_batch_validation_summaries_2 FOREIGN KEY (`tenant_id`) REFERENCES tenants (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;
```

## 14. validation_failures

Validation · MVP · Slice foundation · Restricted · FR-018 / TEST-FR-018

Expire bounded samples. Example fragment — event_position = 9.

```sql
CREATE TABLE validation_failures (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `tenant_id` BIGINT UNSIGNED NOT NULL,
  `batch_id` BIGINT UNSIGNED NOT NULL,
  `event_type` VARCHAR(120) NOT NULL,
  `event_position` INT UNSIGNED NOT NULL,
  `occurred_at` DATETIME(6) NULL DEFAULT NULL,
  `field_path` VARCHAR(255) NOT NULL,
  `keyword_name` VARCHAR(48) NOT NULL,
  `evidence_hash` BINARY(32) NOT NULL,
  `redacted_sample` JSON NULL DEFAULT NULL,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  PRIMARY KEY (`id`),
  UNIQUE KEY uq_validation_failures_1 (`tenant_id`, `batch_id`, `event_position`, `evidence_hash`),
  KEY ix_validation_failures_2 (`tenant_id`, `batch_id`, `event_type`),
  CONSTRAINT ck_validation_failures_1 CHECK (event_position < 100),
  CONSTRAINT fk_validation_failures_1 FOREIGN KEY (`tenant_id`, `batch_id`, `event_type`) REFERENCES batch_contract_pins (`tenant_id`, `batch_id`, `event_type`),
  CONSTRAINT fk_validation_failures_2 FOREIGN KEY (`tenant_id`) REFERENCES tenants (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;
```

## 15. quality_rules

Monitoring · MVP · Release · Confidential · FR-019 / TEST-FR-019

Retire without rewriting configuration. Example fragment — rule_kind = null_rate.

```sql
CREATE TABLE quality_rules (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `public_id` CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
  `tenant_id` BIGINT UNSIGNED NOT NULL,
  `source_id` BIGINT UNSIGNED NOT NULL,
  `rule_key` VARCHAR(96) NOT NULL,
  `revision` INT UNSIGNED NOT NULL,
  `rule_kind` VARCHAR(24) NOT NULL,
  `definition` JSON NOT NULL,
  `effective_at` DATETIME(6) NOT NULL,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  `status` VARCHAR(24) NOT NULL,
  `active_key` VARCHAR(96) GENERATED ALWAYS AS (IF(status = 'active', rule_key, NULL)) STORED,
  PRIMARY KEY (`id`),
  UNIQUE KEY uq_quality_rules_1 (`public_id`),
  UNIQUE KEY uq_quality_rules_2 (`tenant_id`, `source_id`, `rule_key`, `revision`),
  UNIQUE KEY uq_quality_rules_3 (`tenant_id`, `source_id`, `id`),
  UNIQUE KEY uq_quality_rules_4 (`tenant_id`, `source_id`, `active_key`),
  CONSTRAINT ck_quality_rules_1 CHECK (status IN ('active','retired')),
  CONSTRAINT ck_quality_rules_2 CHECK (revision > 0 AND rule_kind IN ('freshness','volume','null_rate','schema','baseline')),
  CONSTRAINT fk_quality_rules_1 FOREIGN KEY (`tenant_id`, `source_id`) REFERENCES data_sources (`tenant_id`, `id`),
  CONSTRAINT fk_quality_rules_2 FOREIGN KEY (`tenant_id`) REFERENCES tenants (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;
```

## 16. metric_windows

Monitoring · MVP · Release · Confidential · FR-021 / TEST-FR-021

Finalize before archival. Example fragment — numerator = 2.

```sql
CREATE TABLE metric_windows (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `tenant_id` BIGINT UNSIGNED NOT NULL,
  `source_id` BIGINT UNSIGNED NOT NULL,
  `rule_id` BIGINT UNSIGNED NOT NULL,
  `metric_key` BINARY(32) NOT NULL,
  `starts_at` DATETIME(6) NOT NULL,
  `ends_at` DATETIME(6) NOT NULL,
  `numerator` BIGINT UNSIGNED NOT NULL,
  `denominator` BIGINT UNSIGNED NOT NULL,
  `evaluated_at` DATETIME(6) NULL DEFAULT NULL,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  `status` VARCHAR(24) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY uq_metric_windows_1 (`tenant_id`, `source_id`, `rule_id`, `metric_key`, `starts_at`, `ends_at`),
  KEY ix_metric_windows_2 (`tenant_id`, `source_id`, `starts_at`, `id`),
  CONSTRAINT ck_metric_windows_1 CHECK (status IN ('partial','ready','breached','unknown')),
  CONSTRAINT ck_metric_windows_2 CHECK (ends_at > starts_at),
  CONSTRAINT fk_metric_windows_1 FOREIGN KEY (`tenant_id`, `source_id`, `rule_id`) REFERENCES quality_rules (`tenant_id`, `source_id`, `id`),
  CONSTRAINT fk_metric_windows_2 FOREIGN KEY (`tenant_id`) REFERENCES tenants (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;
```

## 17. incidents

Incidents · MVP · Slice foundation · Confidential · FR-024 / TEST-FR-024

Resolve and preserve history. Example fragment — status = investigating.

```sql
CREATE TABLE incidents (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `public_id` CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
  `tenant_id` BIGINT UNSIGNED NOT NULL,
  `project_id` BIGINT UNSIGNED NOT NULL,
  `source_id` BIGINT UNSIGNED NOT NULL,
  `contract_id` BIGINT UNSIGNED NULL DEFAULT NULL,
  `event_type` VARCHAR(120) NULL DEFAULT NULL,
  `version_id` BIGINT UNSIGNED NULL DEFAULT NULL,
  `rule_id` BIGINT UNSIGNED NULL DEFAULT NULL,
  `fingerprint` BINARY(32) NOT NULL,
  `occurrence_count` BIGINT UNSIGNED NOT NULL,
  `row_version` BIGINT UNSIGNED NOT NULL,
  `last_seen_at` DATETIME(6) NOT NULL,
  `resolved_at` DATETIME(6) NULL DEFAULT NULL,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  `status` VARCHAR(24) NOT NULL,
  `active_fingerprint` BINARY(32) GENERATED ALWAYS AS (IF(status = 'resolved', NULL, fingerprint)) STORED,
  PRIMARY KEY (`id`),
  UNIQUE KEY uq_incidents_1 (`public_id`),
  UNIQUE KEY uq_incidents_2 (`tenant_id`, `project_id`, `id`),
  UNIQUE KEY uq_incidents_3 (`tenant_id`, `id`),
  UNIQUE KEY uq_incidents_4 (`tenant_id`, `source_id`, `active_fingerprint`),
  KEY ix_incidents_5 (`tenant_id`, `project_id`, `status`, `last_seen_at`, `id`),
  KEY ix_incidents_6 (`tenant_id`, `source_id`, `contract_id`, `event_type`),
  KEY ix_incidents_7 (`tenant_id`, `contract_id`, `version_id`),
  KEY ix_incidents_8 (`tenant_id`, `project_id`, `source_id`),
  KEY ix_incidents_9 (`tenant_id`, `source_id`, `rule_id`),
  CONSTRAINT ck_incidents_1 CHECK (status IN ('open','investigating','resolved')),
  CONSTRAINT ck_incidents_2 CHECK ((contract_id IS NULL AND version_id IS NULL AND event_type IS NULL) OR (contract_id IS NOT NULL AND version_id IS NOT NULL AND event_type IS NOT NULL)),
  CONSTRAINT ck_incidents_3 CHECK ((status = 'resolved') = (resolved_at IS NOT NULL)),
  CONSTRAINT fk_incidents_1 FOREIGN KEY (`tenant_id`, `source_id`, `contract_id`, `event_type`) REFERENCES data_contracts (`tenant_id`, `source_id`, `id`, `event_type`),
  CONSTRAINT fk_incidents_2 FOREIGN KEY (`tenant_id`, `contract_id`, `version_id`) REFERENCES contract_versions (`tenant_id`, `contract_id`, `id`),
  CONSTRAINT fk_incidents_3 FOREIGN KEY (`tenant_id`, `project_id`, `source_id`) REFERENCES data_sources (`tenant_id`, `project_id`, `id`),
  CONSTRAINT fk_incidents_4 FOREIGN KEY (`tenant_id`, `source_id`, `rule_id`) REFERENCES quality_rules (`tenant_id`, `source_id`, `id`),
  CONSTRAINT fk_incidents_5 FOREIGN KEY (`tenant_id`) REFERENCES tenants (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;
```

## 18. incident_events

Incidents · MVP · Slice foundation · Restricted · FR-025 / TEST-FR-025

Append through history horizon. Example fragment — event_kind = resolved.

```sql
CREATE TABLE incident_events (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `tenant_id` BIGINT UNSIGNED NOT NULL,
  `incident_id` BIGINT UNSIGNED NOT NULL,
  `actor_user_id` BIGINT UNSIGNED NULL DEFAULT NULL,
  `event_kind` VARCHAR(40) NOT NULL,
  `effect_key` BINARY(32) NOT NULL,
  `evidence` JSON NOT NULL,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  PRIMARY KEY (`id`),
  UNIQUE KEY uq_incident_events_1 (`tenant_id`, `effect_key`),
  KEY ix_incident_events_2 (`tenant_id`, `incident_id`, `created_at`, `id`),
  KEY ix_incident_events_3 (`tenant_id`, `actor_user_id`),
  CONSTRAINT fk_incident_events_1 FOREIGN KEY (`tenant_id`, `actor_user_id`) REFERENCES tenant_memberships (`tenant_id`, `user_id`),
  CONSTRAINT fk_incident_events_2 FOREIGN KEY (`tenant_id`, `incident_id`) REFERENCES incidents (`tenant_id`, `id`),
  CONSTRAINT fk_incident_events_3 FOREIGN KEY (`tenant_id`) REFERENCES tenants (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;
```

## 19. audit_logs

Audit · MVP · Slice foundation · Restricted · FR-035 / TEST-FR-035

Append with privileged expiry. Example fragment — action_name = key.rotate.

```sql
CREATE TABLE audit_logs (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `tenant_id` BIGINT UNSIGNED NOT NULL,
  `actor_user_id` BIGINT UNSIGNED NULL DEFAULT NULL,
  `action_name` VARCHAR(80) NOT NULL,
  `resource_kind` VARCHAR(48) NOT NULL,
  `resource_uuid` CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NULL DEFAULT NULL,
  `outcome` VARCHAR(16) NOT NULL,
  `details` JSON NOT NULL,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  PRIMARY KEY (`id`),
  KEY ix_audit_logs_1 (`tenant_id`, `created_at`, `id`),
  KEY ix_audit_logs_2 (`tenant_id`, `actor_user_id`),
  CONSTRAINT ck_audit_logs_1 CHECK (outcome IN ('allowed','denied','failed')),
  CONSTRAINT fk_audit_logs_1 FOREIGN KEY (`tenant_id`, `actor_user_id`) REFERENCES tenant_memberships (`tenant_id`, `user_id`),
  CONSTRAINT fk_audit_logs_2 FOREIGN KEY (`tenant_id`) REFERENCES tenants (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;
```

## 20. source_dependencies

Lineage · V1 · Release · Confidential · FR-026 / TEST-FR-026

Remove obsolete links after audit. Example fragment — upstream_id = 4.

```sql
CREATE TABLE source_dependencies (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `tenant_id` BIGINT UNSIGNED NOT NULL,
  `project_id` BIGINT UNSIGNED NOT NULL,
  `upstream_id` BIGINT UNSIGNED NOT NULL,
  `downstream_id` BIGINT UNSIGNED NOT NULL,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  PRIMARY KEY (`id`),
  UNIQUE KEY uq_source_dependencies_1 (`tenant_id`, `project_id`, `upstream_id`, `downstream_id`),
  KEY ix_source_dependencies_2 (`tenant_id`, `project_id`, `downstream_id`),
  CONSTRAINT ck_source_dependencies_1 CHECK (upstream_id <> downstream_id),
  CONSTRAINT fk_source_dependencies_1 FOREIGN KEY (`tenant_id`, `project_id`, `downstream_id`) REFERENCES data_sources (`tenant_id`, `project_id`, `id`),
  CONSTRAINT fk_source_dependencies_2 FOREIGN KEY (`tenant_id`, `project_id`, `upstream_id`) REFERENCES data_sources (`tenant_id`, `project_id`, `id`),
  CONSTRAINT fk_source_dependencies_3 FOREIGN KEY (`tenant_id`) REFERENCES tenants (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;
```

## 21. outbox_events

Dispatch · V1 · Release · Restricted · FR-016 / TEST-FR-016

Keep through marker expiry. Example fragment — topic = batch.validate.

```sql
CREATE TABLE outbox_events (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `tenant_id` BIGINT UNSIGNED NOT NULL,
  `message_id` CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
  `job_key` BINARY(32) NOT NULL,
  `topic` VARCHAR(80) NOT NULL,
  `body` JSON NOT NULL,
  `confirmed_at` DATETIME(6) NULL DEFAULT NULL,
  `claim_token` CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NULL DEFAULT NULL,
  `lease_until` DATETIME(6) NULL DEFAULT NULL,
  `attempt_count` INT UNSIGNED NOT NULL,
  `next_attempt_at` DATETIME(6) NOT NULL,
  `last_error_code` VARCHAR(64) NULL DEFAULT NULL,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  `status` VARCHAR(24) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY uq_outbox_events_1 (`message_id`),
  UNIQUE KEY uq_outbox_events_2 (`tenant_id`, `message_id`),
  KEY ix_outbox_events_3 (`status`, `next_attempt_at`, `id`),
  KEY ix_outbox_events_4 (`status`, `lease_until`, `id`),
  CONSTRAINT ck_outbox_events_1 CHECK (status IN ('pending','publishing','confirmed','failed')),
  CONSTRAINT ck_outbox_events_2 CHECK ((status = 'confirmed') = (confirmed_at IS NOT NULL)),
  CONSTRAINT ck_outbox_events_3 CHECK ((status = 'publishing' AND claim_token IS NOT NULL AND lease_until IS NOT NULL) OR (status <> 'publishing' AND claim_token IS NULL AND lease_until IS NULL)),
  CONSTRAINT fk_outbox_events_1 FOREIGN KEY (`tenant_id`) REFERENCES tenants (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;
```

## 22. processed_messages

Dispatch · V1 · Release · Confidential · FR-016 / TEST-FR-016

Keep through replay horizon. Example fragment — consumer_name = validation.

```sql
CREATE TABLE processed_messages (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `tenant_id` BIGINT UNSIGNED NOT NULL,
  `consumer_name` VARCHAR(80) NOT NULL,
  `message_id` CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  PRIMARY KEY (`id`),
  UNIQUE KEY uq_processed_messages_1 (`tenant_id`, `consumer_name`, `message_id`),
  KEY ix_processed_messages_2 (`tenant_id`, `message_id`),
  CONSTRAINT fk_processed_messages_1 FOREIGN KEY (`tenant_id`, `message_id`) REFERENCES outbox_events (`tenant_id`, `message_id`),
  CONSTRAINT fk_processed_messages_2 FOREIGN KEY (`tenant_id`) REFERENCES tenants (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;
```

## 23. knowledge_documents

Knowledge · V1 · Release · Restricted · FR-028 / TEST-FR-028

Tombstone before purge. Example fragment — title = Order guide.

```sql
CREATE TABLE knowledge_documents (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `public_id` CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
  `tenant_id` BIGINT UNSIGNED NOT NULL,
  `project_id` BIGINT UNSIGNED NOT NULL,
  `title` VARCHAR(180) NOT NULL,
  `active_version_id` BIGINT UNSIGNED NULL DEFAULT NULL,
  `deleted_at` DATETIME(6) NULL DEFAULT NULL,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  `status` VARCHAR(24) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY uq_knowledge_documents_1 (`public_id`),
  UNIQUE KEY uq_knowledge_documents_2 (`tenant_id`, `id`),
  UNIQUE KEY uq_knowledge_documents_3 (`tenant_id`, `project_id`, `id`),
  KEY ix_knowledge_documents_4 (`tenant_id`, `id`, `active_version_id`),
  CONSTRAINT ck_knowledge_documents_1 CHECK (status IN ('active','deleted')),
  CONSTRAINT ck_knowledge_documents_2 CHECK ((status = 'active' AND deleted_at IS NULL) OR (status = 'deleted' AND deleted_at IS NOT NULL AND active_version_id IS NULL)),
  CONSTRAINT fk_knowledge_documents_2 FOREIGN KEY (`tenant_id`, `project_id`) REFERENCES projects (`tenant_id`, `id`),
  CONSTRAINT fk_knowledge_documents_3 FOREIGN KEY (`tenant_id`) REFERENCES tenants (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;
```

## 24. document_versions

Knowledge · V1 · Release · Restricted · FR-028 / TEST-FR-028

Retire visibility then purge content. Example fragment — version_no = 3.

```sql
CREATE TABLE document_versions (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `public_id` CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
  `tenant_id` BIGINT UNSIGNED NOT NULL,
  `document_id` BIGINT UNSIGNED NOT NULL,
  `version_no` INT UNSIGNED NOT NULL,
  `content_ref` VARCHAR(512) NOT NULL,
  `content_hash` BINARY(32) NOT NULL,
  `embedding_model` VARCHAR(120) NOT NULL,
  `dimensions` INT UNSIGNED NOT NULL,
  `chunk_config` JSON NOT NULL,
  `chunk_count` INT UNSIGNED NOT NULL,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  `status` VARCHAR(24) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY uq_document_versions_1 (`public_id`),
  UNIQUE KEY uq_document_versions_2 (`tenant_id`, `document_id`, `id`),
  UNIQUE KEY uq_document_versions_3 (`tenant_id`, `document_id`, `version_no`),
  UNIQUE KEY uq_document_versions_4 (`tenant_id`, `id`),
  CONSTRAINT ck_document_versions_1 CHECK (status IN ('pending','indexing','ready','failed','purged')),
  CONSTRAINT ck_document_versions_2 CHECK (version_no > 0 AND dimensions > 0),
  CONSTRAINT fk_document_versions_1 FOREIGN KEY (`tenant_id`, `document_id`) REFERENCES knowledge_documents (`tenant_id`, `id`),
  CONSTRAINT fk_document_versions_2 FOREIGN KEY (`tenant_id`) REFERENCES tenants (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;

ALTER TABLE knowledge_documents ADD CONSTRAINT fk_knowledge_documents_1 FOREIGN KEY (`tenant_id`, `id`, `active_version_id`) REFERENCES document_versions (`tenant_id`, `document_id`, `id`);
```

## 25. knowledge_chunks

Knowledge · V1 · Release · Restricted · FR-029 / TEST-FR-029

Remove after vector purge. Example fragment — chunk_no = 0.

```sql
CREATE TABLE knowledge_chunks (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `tenant_id` BIGINT UNSIGNED NOT NULL,
  `document_version_id` BIGINT UNSIGNED NOT NULL,
  `chunk_no` INT UNSIGNED NOT NULL,
  `vector_id` CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
  `chunk_hash` BINARY(32) NOT NULL,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  PRIMARY KEY (`id`),
  UNIQUE KEY uq_knowledge_chunks_1 (`tenant_id`, `document_version_id`, `chunk_no`),
  UNIQUE KEY uq_knowledge_chunks_2 (`vector_id`),
  CONSTRAINT fk_knowledge_chunks_1 FOREIGN KEY (`tenant_id`, `document_version_id`) REFERENCES document_versions (`tenant_id`, `id`),
  CONSTRAINT fk_knowledge_chunks_2 FOREIGN KEY (`tenant_id`) REFERENCES tenants (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;
```

## 26. ai_investigations

Investigations · V1 · Release · Restricted · FR-030 / TEST-FR-030

Finish independently of incident. Example fragment — prompt_revision = review1.

```sql
CREATE TABLE ai_investigations (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `public_id` CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
  `tenant_id` BIGINT UNSIGNED NOT NULL,
  `project_id` BIGINT UNSIGNED NOT NULL,
  `incident_id` BIGINT UNSIGNED NOT NULL,
  `requested_by` BIGINT UNSIGNED NOT NULL,
  `idempotency_key` VARBINARY(128) NOT NULL,
  `request_hash` BINARY(32) NOT NULL,
  `model_name` VARCHAR(120) NULL DEFAULT NULL,
  `prompt_revision` VARCHAR(64) NOT NULL,
  `input_tokens` BIGINT UNSIGNED NULL DEFAULT NULL,
  `output_tokens` BIGINT UNSIGNED NULL DEFAULT NULL,
  `estimated_usd` DECIMAL(18,6) NULL DEFAULT NULL,
  `report` JSON NULL DEFAULT NULL,
  `completed_at` DATETIME(6) NULL DEFAULT NULL,
  `claim_token` CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NULL DEFAULT NULL,
  `lease_until` DATETIME(6) NULL DEFAULT NULL,
  `attempt_count` INT UNSIGNED NOT NULL,
  `next_attempt_at` DATETIME(6) NOT NULL,
  `last_error_code` VARCHAR(64) NULL DEFAULT NULL,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  `status` VARCHAR(24) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY uq_ai_investigations_1 (`public_id`),
  UNIQUE KEY uq_ai_investigations_2 (`tenant_id`, `requested_by`, `idempotency_key`),
  UNIQUE KEY uq_ai_investigations_3 (`tenant_id`, `id`),
  KEY ix_ai_investigations_4 (`status`, `next_attempt_at`, `id`),
  KEY ix_ai_investigations_5 (`status`, `lease_until`, `id`),
  KEY ix_ai_investigations_6 (`tenant_id`, `project_id`, `incident_id`),
  CONSTRAINT ck_ai_investigations_1 CHECK (status IN ('pending','running','succeeded','failed')),
  CONSTRAINT ck_ai_investigations_2 CHECK (estimated_usd IS NULL OR estimated_usd >= 0),
  CONSTRAINT ck_ai_investigations_3 CHECK ((status = 'running' AND claim_token IS NOT NULL AND lease_until IS NOT NULL) OR (status <> 'running' AND claim_token IS NULL AND lease_until IS NULL)),
  CONSTRAINT fk_ai_investigations_1 FOREIGN KEY (`tenant_id`, `project_id`, `incident_id`) REFERENCES incidents (`tenant_id`, `project_id`, `id`),
  CONSTRAINT fk_ai_investigations_2 FOREIGN KEY (`tenant_id`, `requested_by`) REFERENCES tenant_memberships (`tenant_id`, `user_id`),
  CONSTRAINT fk_ai_investigations_3 FOREIGN KEY (`tenant_id`) REFERENCES tenants (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;
```

## 27. investigation_evidence

Investigations · V1 · Release · Restricted · FR-031 / TEST-FR-031

Expire or redact after loss of authority. Example fragment — citation_no = 1.

```sql
CREATE TABLE investigation_evidence (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `tenant_id` BIGINT UNSIGNED NOT NULL,
  `investigation_id` BIGINT UNSIGNED NOT NULL,
  `citation_no` INT UNSIGNED NOT NULL,
  `evidence_kind` VARCHAR(40) NOT NULL,
  `origin_uuid` CHAR(36) CHARACTER SET ascii COLLATE ascii_bin NOT NULL,
  `snapshot` JSON NOT NULL,
  `expires_at` DATETIME(6) NOT NULL,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  PRIMARY KEY (`id`),
  UNIQUE KEY uq_investigation_evidence_1 (`tenant_id`, `investigation_id`, `citation_no`),
  KEY ix_investigation_evidence_2 (`expires_at`),
  CONSTRAINT fk_investigation_evidence_1 FOREIGN KEY (`tenant_id`, `investigation_id`) REFERENCES ai_investigations (`tenant_id`, `id`),
  CONSTRAINT fk_investigation_evidence_2 FOREIGN KEY (`tenant_id`) REFERENCES tenants (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;
```

## 28. notification_deliveries

Notifications · Later · optional · Later · Restricted · FR-036 / TEST-FR-036

Reconcile before expiry. Example fragment — status = pending.

```sql
CREATE TABLE notification_deliveries (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `tenant_id` BIGINT UNSIGNED NOT NULL,
  `incident_id` BIGINT UNSIGNED NOT NULL,
  `delivery_key` BINARY(32) NOT NULL,
  `destination_ref` VARCHAR(120) NOT NULL,
  `attempt_count` INT UNSIGNED NOT NULL,
  `next_attempt_at` DATETIME(6) NOT NULL,
  `provider_ref` VARCHAR(180) NULL DEFAULT NULL,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  `status` VARCHAR(24) NOT NULL,
  PRIMARY KEY (`id`),
  UNIQUE KEY uq_notification_deliveries_1 (`tenant_id`, `delivery_key`),
  KEY ix_notification_deliveries_2 (`status`, `next_attempt_at`, `id`),
  KEY ix_notification_deliveries_3 (`tenant_id`, `incident_id`),
  CONSTRAINT ck_notification_deliveries_1 CHECK (status IN ('pending','sent','failed')),
  CONSTRAINT fk_notification_deliveries_1 FOREIGN KEY (`tenant_id`, `incident_id`) REFERENCES incidents (`tenant_id`, `id`),
  CONSTRAINT fk_notification_deliveries_2 FOREIGN KEY (`tenant_id`) REFERENCES tenants (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;
```

## 29. tenant_usage_windows

Usage · V2 · Release · Confidential · FR-030 / TEST-FR-030

Close window before archival. Example fragment — usage_kind = investigations.

```sql
CREATE TABLE tenant_usage_windows (
  `id` BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  `tenant_id` BIGINT UNSIGNED NOT NULL,
  `usage_kind` VARCHAR(48) NOT NULL,
  `starts_at` DATETIME(6) NOT NULL,
  `ends_at` DATETIME(6) NOT NULL,
  `used_count` BIGINT UNSIGNED NOT NULL,
  `created_at` DATETIME(6) NOT NULL DEFAULT CURRENT_TIMESTAMP(6),
  PRIMARY KEY (`id`),
  UNIQUE KEY uq_tenant_usage_windows_1 (`tenant_id`, `usage_kind`, `starts_at`, `ends_at`),
  CONSTRAINT ck_tenant_usage_windows_1 CHECK (ends_at > starts_at),
  CONSTRAINT fk_tenant_usage_windows_1 FOREIGN KEY (`tenant_id`) REFERENCES tenants (`id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;
```
