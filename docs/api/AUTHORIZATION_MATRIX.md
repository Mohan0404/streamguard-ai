# Authorization matrix

The [catalogue](ENDPOINT_CATALOGUE.md) assigns one profile per operation. Verify authentication before fetching private data. A path selects a resource, never the caller's authority.

| Profile | Credential | Exact permission |
| --- | --- | --- |
| Guest | None | Registration and login only |
| User | Human bearer JWT | Own profile, discover current memberships and create a tenant as initial Owner |
| View | Human bearer JWT | Current Owner, Admin, Engineer or Viewer may read authorized workspace data |
| Edit | Human bearer JWT | Owner, Admin or Engineer may edit sources, contracts, rules, lineage and knowledge, transition incidents and request investigation |
| Admin | Human bearer JWT | Owner or Admin for project changes, membership administration, keys and audit reads |
| Owner | Human bearer JWT | Owner alone for organization settings and ownership changes |
| Refresh | Secure sg_refresh cookie and checked Origin | Renew or terminate that session family |
| Producer | X-Source-Key | Submit copies and poll sanitized results for that one source |
| Probe | Restricted operations bearer token | Liveness and readiness only |
| Index | Private Service bearer | Write or clean scoped vector data only |
| Retrieve | Private Service bearer | Search permitted revisions only |
| Generate | Private Service bearer | Generate a structured draft from supplied context only |

Human, producer, probe and private service issuers and audiences must not be interchangeable. A Viewer cannot request an investigation. An Admin cannot change or remove an Owner or grant ownership. Recheck the target's current role under lock. Serialize owner changes and global disablement to preserve the last enabled Owner. Membership creation by normalized email assumes an existing user and owner-approved enrollment policy. Avoid account enumeration through uniform denials and constrained lookup. Removed memberships cannot refresh workspace authority.

## Human sessions

Use generic login failures, per-account and network throttling, password hashing per the [stack](../TECH_STACK.md) and no credential logging. Verify allowed signing algorithms, issuer, audience, expiry, subject and session validity. Short-lived access and persistent refresh rotation are separate. Proposed access lifetime is 15 minutes with a seven-day refresh horizon. Set Secure, HttpOnly, host-only and appropriate SameSite controls. Restrict cookie path to the auth family. Require exact trusted Origin on login and cookie operations. Deny missing, null or untrusted origins and wildcard credentialed CORS. Review CSRF tokens and exact cookie deployment in Phase 0.8.

Store only refresh digests. Lock and consume once. Refresh reuse commits family revocation. Clients serialize refresh calls and reauthenticate on uncertain rotation. Logout revokes renewal, expires the cookie and clears cached queries, pending responses and subscriptions. For immediate access invalidation bind the access token to a current session family and recheck it. Final token claims await Phase 0.8.

## Object access and redaction

For every lookup join authenticated membership to tenant, then verify project, source, contract, version, incident, document and any supplied body identifiers along the actual parent chain. UUID knowledge or a valid membership elsewhere grants no access. Use 404 for missing, foreign or hidden resources. Use 403 for a known in-scope action lacking role authority. Check scoped write outcomes and reauthorize after locks, before AI disclosure and on stream reconnection. Clear browser data on tenant or authority changes. Cache keys include identity, tenant, project, filters and permission revision.

Return only the fields listed in response schemas. Exclude SQL IDs, password and token digests, secrets, storage locators, prompts, unapproved evidence, provider diagnostics and internal traces. Access tokens and protected refresh cookies are delivered only by their designated session operations. Redact before serialization and logging. Historical references are public UUIDs with no implied navigation rights.

## Source key issuance requires approval

The earlier one-time display plan is unresolved. Proposed Provision accepts a short-lived opaque provisioning_id tied to the authorized admin, source, purpose and expiry. A protected local provisioning workflow would generate a high-entropy key and deliver it directly to the producer. Only its prefix and verifier would reach the credential store. No REST response or log includes the source secret or digest. Never derive a credential from the handle. Consume approval once with the mutation, deny replay and retire the old key atomically on rotation. Require secure handoff confirmation and recovery for a lost recipient before enabling this operation.

Phase 0.6 has no provisioning-handle record. This proposal needs an approved binding and replay mechanism or a revised issuance contract. No new service or persistence has been implemented. Until resolved, production issuance and rotation are blocked. Reject disabled sources, archived projects, suspended tenants and revoked or expired keys even for replays.

Review against [OWASP API Security Top 10](https://owasp.org/API-Security/editions/2023/en/0x11-t10/) and [OWASP CSRF guidance](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html).
