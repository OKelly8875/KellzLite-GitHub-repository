# Authentication and Secure Sync Remediation Plan

## Status and scope

This document is a remediation plan, not evidence that the current application already implements these controls. The repository currently contains a packaged source ZIP rather than an extracted, reviewable source tree. Therefore, implementation-specific claims and code changes are deferred until the archive is extracted and inspected.

RuneLite integration remains paused while authentication and synchronization are reviewed.

## Required security outcomes

1. **Credentials**
   - Never store passwords in plaintext or reversible application configuration.
   - If KellzLite owns user passwords, store only salted, adaptive password hashes using a maintained password-hashing library (prefer Argon2id; use an approved alternative when platform constraints require it).
   - Never log passwords, authorization headers, access tokens, refresh tokens, API keys, or session cookies.
   - Do not commit secrets, local credential files, signing keys, or production configuration.

2. **Token lifecycle**
   - Keep access tokens short-lived and scoped to the minimum permissions required.
   - Store refresh tokens only in an OS-protected credential store (for example, Windows Credential Manager / DPAPI or an equivalent platform facility), not in plaintext files or source control.
   - Rotate refresh tokens when the service supports rotation; invalidate the previous token after successful rotation.
   - Handle expiry and refresh failures explicitly. On revoked/invalid credentials, clear the local session and require re-authentication rather than retrying indefinitely.
   - Logout must revoke server-side refresh/session credentials when supported and clear local tokens and cached authenticated state.

3. **Authenticated API requests**
   - Require HTTPS with normal certificate validation; do not disable TLS verification.
   - Centralize authorization-header creation in one authenticated HTTP client.
   - Do not put bearer tokens in URLs, query strings, exception messages, telemetry, or crash reports.
   - Apply bounded timeouts, safe retry rules, and response validation. Never automatically retry non-idempotent operations unless the API provides an idempotency mechanism.

4. **Secure synchronization**
   - Authenticate every sync operation and authorize access to the specific account/resource on the server.
   - Treat local sync data as untrusted input; validate schema, size, identifiers, and version/conflict metadata.
   - Use explicit sync states and distinguish authentication failure, authorization failure, network failure, and data conflict.
   - Avoid overwriting newer remote data silently. Use versioning/ETags or an equivalent conflict strategy.
   - Do not include secrets or sensitive account data in sync diagnostics.

5. **Testing and release gates**
   - Add tests for missing, malformed, expired, revoked, and rotated tokens.
   - Test logout/session clearing, refresh races, offline behavior, and failed sync authorization.
   - Add checks that logs and error output redact credentials.
   - Run the full existing test suite plus security-focused tests before release.
   - Do not describe authentication or sync as secure until the implementation and tests have been inspected and the release gates pass.

## Required source review

After extracting the ZIP into a normal source tree, locate and trace:

- Login / account UI and authentication entry points
- Credential persistence and platform secure-storage adapters
- Token issuance, refresh, expiry, rotation, and revocation
- The shared HTTP/API client and request interceptors
- Sync upload/download handlers and server-side authorization assumptions
- Logout, account switching, and local cache cleanup
- Tests, configuration defaults, logging, telemetry, and packaging

For each path, document the concrete file and symbol names, data flow, storage location, and failure behavior. Replace this plan with verified implementation details only after that review.

## Completion checklist

- [ ] Extract the committed source archive and commit the source tree.
- [ ] Map the actual authentication and sync request flow.
- [ ] Verify credential storage and remove any plaintext secret persistence.
- [ ] Verify token expiry, refresh, rotation, revocation, and logout behavior.
- [ ] Verify HTTPS and centralized authenticated request handling.
- [ ] Verify sync authorization, validation, and conflict handling.
- [ ] Add and pass security-focused tests.
- [ ] Review logs, diagnostics, packaging, and repository history for exposed secrets.
- [ ] Publish an evidence-based security review before resuming RuneLite integration.
