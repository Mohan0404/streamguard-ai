# Problem Details and error codes

Use [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457.html) application/problem+json. The HTTP status and body status must agree. Stable type is urn:streamguard:problem: followed by the lowercase code. title describes the class. detail is safe guidance. instance identifies this occurrence as a UUID URN. request_id matches X-Request-ID. Optional errors contain request JSON pointers and short reasons, capped at 20. Clients branch on HTTP status and code, never title or message. Never echo a failed value, token, stack trace or another tenant's identifier.

| HTTP | Stable codes | Meaning and next step |
| --- | --- | --- |
| 400 | invalid_request, invalid_cursor, invalid_filter | Fix malformed JSON, required headers, query syntax or cursor binding |
| 401 | invalid_credentials, session_expired | Authenticate again. Send WWW-Authenticate for the applicable scheme. Keep account failures generic |
| 403 | forbidden, origin_denied | Known scope lacks permission or trusted origin. Do not retry automatically |
| 404 | not_found | Missing or inaccessible object. Return the same shape for a foreign object |
| 409 | idempotency_conflict, duplicate_identity, invalid_transition, last_owner, revision_conflict, capacity_limit | Reconcile content or business state. Permanent count caps require configuration changes |
| 412 | stale_version | Supplied strong validator differs. Reload and review intent |
| 413 | payload_too_large | Reduce bytes or event count before resubmission |
| 415 | unsupported_media | Supply an allowed content type or file format |
| 422 | contract_unregistered, invalid_selection, invalid_schema, invalid_rule, invalid_input | Correct a well-formed but unacceptable command. No accepted batch on missing configuration |
| 428 | precondition_required | Obtain current ETag and send If-Match |
| 429 | request_limited, event_budget, byte_budget, ai_budget | Requester exhausted allowance. Observe Retry-After |
| 500 | internal_error | Unexpected failure at the application boundary. Reconcile uncertain writes |
| 502 | invalid_provider_output | Private adapter rejects malformed or unsupported upstream report |
| 503 | overloaded, dependency_unavailable | Temporary inability to serve or verify authority. Observe Retry-After |
| 504 | provider_timeout | Private dependency exceeded deadline. Worker owns bounded retry |

Per-operation expected responses appear in OpenAPI. An unexpected 500 is common to all operations. Access errors take precedence over business diagnostics. Never cache challenges or precondition failures. For a protected challenge use the configured bearer or source authentication challenge without embedding any credential. After SSE begins, close on failure and reauthorize on reconnect.

## Changed retry

```json
{
  "type":"urn:streamguard:problem:idempotency_conflict",
  "title":"Request identity conflict",
  "status":409,
  "detail":"This key is already bound to different request content.",
  "instance":"urn:uuid:5a139ac1-498c-47dc-8c83-236420269fb8",
  "code":"idempotency_conflict",
  "request_id":"5a139ac1-498c-47dc-8c83-236420269fb8"
}
```

## Missing configuration

```json
{
  "type":"urn:streamguard:problem:contract_unregistered",
  "title":"No applicable publication",
  "status":422,
  "detail":"Register and activate the event type before resubmission.",
  "instance":"urn:uuid:35947b6d-27f2-42ce-a032-1ce58931187f",
  "code":"contract_unregistered",
  "request_id":"35947b6d-27f2-42ce-a032-1ce58931187f",
  "errors":[{"pointer":"/events/0/event_type","reason":"No publication in this source."}]
}
```

A valid envelope containing an invalid business amount instead yields a successful resource response. A terminal job failure is a readable resource with failed status. This separates transport errors from monitoring evidence and asynchronous processing outcomes. See [additional HTTP status codes](https://www.rfc-editor.org/rfc/rfc6585.html).
