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

- Extended the existing per-IP limiter to device token renewal, device revocation, audit history, sync event ingestion, conflict listing, and conflict resolution.
- Hardened the limiter with monotonic time, periodic stale-client cleanup, a configurable client-state cap (`ORKELTOS_RATE_LIMIT_MAX_CLIENTS`, default 10,000), and fail-closed HTTP 503 behavior at capacity rather than evicting active quotas.
- Added regression tests for sync ingestion, token renewal, stale-client cleanup, capacity behavior, and a deterministic 100-cycle quota/expiry stress test.
- Corrected stale README wording about pairing-code expiry and rotation.
- Updated the local sync status report.

**Important:** The code and tests are verified in the extracted working copy and updated source ZIP. They are not yet committed as a normal source tree in this GitHub repository; the repository's main branch still contains the source archive.

## Verification

- Baseline before this pass: `pytest -q -W error` — **34 passed**.
- After changes: `pytest -q -W error` — **37 passed**.
- The deterministic 100-cycle rate-limit stress test passed all 100 quota/expiry cycles.
- A separate attempt to repeat the entire suite 100 times hit the execution time limit after 6 complete successful runs; it did not complete 100 full-suite repetitions.
- `python -m compileall -q server tests`: passed.
- `node --check web/app.js`: passed.
- `node --check web/sw.js`: passed.
- Ruff, Bandit, and pip-audit were unavailable and were not run.
- SQLCipher encrypted database create/reopen/wrong-key/restore behavior was not verified.
- Browser integration tests, multi-process rate-limit behavior, and independent security review were not performed.

## Remaining release blockers

1. Replace the bounded in-memory rate limiter with a shared store for multi-worker deployments and validate client IP handling behind the actual trusted proxy.
2. Complete SQLCipher installation and prove encryption, wrong-key rejection, migration, and encrypted backup/restore.
3. Add a short-lived access-token plus separately rotated refresh-token lifecycle; current device bearer tokens have a configurable long TTL and renewal uses the existing bearer token.
4. Test browser sync queue crash/restart, acknowledgement loss, retry exhaustion, and cross-browser behavior.
5. Run dependency, SAST, secret, container, malware, and browser scans with fresh tooling and archive the results.
6. Complete hardened deployment, backup/restore drills, signed release pipeline, and independent third-party review.

**Do not deploy publicly or represent this project as production-secure.**
