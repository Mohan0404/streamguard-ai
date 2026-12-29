# Idempotency and concurrency

## Durable producer retries

1. Authenticate the source, enforce scope and bound input before processing. Require one Idempotency-Key of 1–128 case-sensitive ASCII characters matching the OpenAPI pattern. Never log it. A request ID traces one attempt only.
2. Propose SHA-256 over a version-tagged, length-delimited tuple of operation, public source UUID and exact validated UTF-8 JSON bytes. Reject ambiguous duplicate object keys. Headers for credentials, tracing and current defaults do not enter the digest. Preserve the original bytes, including whitespace, across retries. An explicit versions array is part of the payload.
3. Use [T4](../database/TRANSACTION_DESIGN.md) and the persistent unique tuple (tenant_id, source_id, idempotency_key) on ingestion_batches. Recheck credentials and look up an existing identity before resolving new publications. Concurrent contenders serialize at the source and unique insert. On duplicate roll back the losing insert, read the winner under current scope and compare request_hash. Never overwrite it. If waiting exceeds the budget, return 503 and require a same-key retry.
4. Same key and hash returns 200 with the existing status and Location, including pending, processing, completed or failed. Do not refresh last_received_at, reserve capacity again, enqueue a duplicate, repeat evaluation or increment counters. An expired or revoked credential still fails. Changed content returns 409 idempotency_conflict regardless of active version changes.
5. For new work resolve one publication per type and commit header, payload, pins, source receipt and applicable V1 intent together. Do not consume a key on definite pre-acceptance rejection. An uncertain commit never warrants fresh identity. Reconcile the existing key after recovery. Uploaded objects outside MySQL require orphan checks.
6. Proposed supported retry window is at least 30 days from acceptance. Keep identity with metadata through all active work and the [longer retention gates](../database/RETENTION_STRATEGY.md). After purge no deduplication promise survives. A failed job stays failed on retry. A new key denotes intentional new work and may count the events again.

requestInvestigation follows the same comparison discipline using (tenant_id, requested_by, idempotency_key). Bind project, incident, operation and include_knowledge bytes to the digest. Check authorization before replay. Replays neither spend another quota reservation nor make another model request. Provider cost may still recur during worker retry. Other POST operations have no generic automatic retry promise.

## Strong validators

GET the exact incident or activation resource. Save its quoted ETag, for example `"r8D4eRk7sAMNQ2V9"`. Send that exact strong tag as If-Match on transitionIncident or activateVersion. Reject missing preconditions with 428, invalid application syntax with 400 and stale tags with 412. This API profile accepts a single strong tag. Wildcard, weak and multiple validators are outside the write profile. After failure refresh and reconcile human intent. Never automatically overwrite a concurrent responder.

Generate an opaque strong validator from the scoped identity, monotonic revision and canonical representation variant. Require deterministic serialization and distinct tags for different representation bytes. Return the post-commit tag on success. Recheck the current tag while holding the authoritative lock. If a response is lost, read the state and timeline before considering another command.

| Resource | Guard and allowed changes | Storage alignment |
| --- | --- | --- |
| Incident | Match row_version and state. Permit open → investigating → resolved with reason. Increment on every response-affecting mutation including new findings. Distinct recurrence starts another incident. | Existing incidents.row_version and T10. Use the guarded transition and timeline insert together. No client-supplied effect ID required. |
| Activation | Lock data_contracts, compare tag and verify selected version belongs to that exact contract. Change pointer and revision together. Same target with current tag is a no-op. | **Proposed addition** data_contracts.activation_revision, monotonic unsigned value initialized at creation. Existing active_version_id alone cannot detect A → B → A. No schema edit made. |

A hash of pointer content alone could identify identical representations but misses intervening activations. The proposed revision provides stronger stale-edit protection. Never reuse an HTTP tag as a database lease token. A worker checks its own job identity, live claim token and expiry, independent of client headers.

## Remaining storage decisions

The proposed source provisioning handle has no current durable binding. The key listing may need a new index. Evidence has only a composite citation_no. Derive a stable opaque public citation UUID from the investigation UUID and citation coordinate under a versioned namespace, or approve a persisted identifier. Never expose the internal coordinate as an access capability. Current document chunk vector IDs can use deterministic UUIDs. Before promising strict pre-V2 byte budgets or global security history, approve the accounting and pre-tenant audit policy. No proposed column, index, counter or handle is implemented.
