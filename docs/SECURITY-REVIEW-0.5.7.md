# KellzLite 0.5.7 — focused authentication and sync review

**State: DEVELOPMENT / RELEASE BLOCKED.** This is a source-review record, not a security certification.

## Scope

Reviewed the extracted v0.5.6 source package, focusing on `server/app.py`, `web/app.js`, API tests, and existing security/sync status documents. RuneLite integration remains paused.

## Confirmed implementation

- Managed pairing codes are generated with a cryptographically secure random generator, persisted only as SHA-256 digests, expire, are consumed once, and rotate prior unused codes for the same player.
- Device bearer tokens are persisted as SHA-256 digests; renewal replaces the previous token, and revocation invalidates device access.
- Production startup refuses plaintext SQLite fallback when SQLCipher is unavailable and requires configured encryption/admin secrets plus explicit HTTPS CORS origins.
- Sync event IDs are player-scoped; repeated identical events are idempotent, and differing payloads are preserved as conflicts for explicit resolution.
- Browser account data and the durable sync outbox are encrypted before persistence in IndexedDB with AES-GCM and a PBKDF2-derived key.

## Changes made in the extracted working copy

- Extended the existing process-local IP rate limiter to device token renewal, device revocation, audit history, sync event ingestion, conflict listing, and conflict resolution. Pairing and account/snapshot routes already used the limiter.
- Added regression tests for rate limiting on sync ingestion and token renewal.
- Corrected stale README wording that incorrectly said pairing-code rotation and expiry were not implemented.
- Updated the local sync status report and added this focused review.

**Important:** The Python source, tests, and README edits described above are verified in the extracted working copy. They have not yet been committed to this repository branch because the repository currently stores the project as a ZIP archive rather than an extracted source tree.

## Verification

- `pytest -q -W error`: **34 passed**.
- `python -m compileall -q server tests`: passed.
- `node --check web/app.js`: passed.
- `node --check web/sw.js`: passed.
- Ruff, Bandit, and pip-audit were unavailable in the execution environment and were not run.
- SQLCipher encrypted database create/reopen/wrong-key/restore behavior was not verified.
- Browser integration tests, multi-process rate-limit behavior, and independent security review were not performed.

## Remaining release blockers

1. Replace the in-memory rate limiter with a shared store for multi-worker deployments and test trusted-proxy IP handling.
2. Complete SQLCipher installation and prove encryption, wrong-key rejection, migration, and encrypted backup/restore.
3. Add a short-lived access-token plus separately rotated refresh-token lifecycle; current device bearer tokens have a configurable long TTL and renewal uses the existing bearer token.
4. Test browser sync queue crash/restart, acknowledgement loss, retry exhaustion, and cross-browser behavior.
5. Run dependency, SAST, secret, container, malware, and browser scans with fresh tooling and archive the results.
6. Complete hardened deployment, backup/restore drills, signed release pipeline, and independent third-party review.

**Do not deploy publicly or represent this project as production-secure.**
