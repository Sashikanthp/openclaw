# Gateway PR #221746 — WIP notes

Date: 2026-12-14 (IST)
Branch: `wip/221746-fallback-retry`
Held commit: `50e8733dd38b8cd7c0675bb45faf0742ea83562e`
Status: stopped for tonight; nothing pushed or deployed.

## Verification state

The focused `src/infra/gateway-lock.namespace.test.ts` run reached 9 failures:

1. preserves ownership regardless of heartbeat age when namespace observation is unreadable
2. preserves ownership regardless of heartbeat age when namespace observation is malformed
3. preserves ownership regardless of heartbeat age when namespace observation is boot unavailable
4. preserves ownership regardless of heartbeat age when namespace observation is boot method mismatch
5. does not reclaim an expired owner with a missing namespace record
6. does not reclaim an expired owner with a null namespace record
7. does not reclaim an expired owner with a malformed namespace record
8. bounds startup waiting for a crashed foreign-namespace owner by its heartbeat expiry
9. bounds startup waiting for a renewing foreign-namespace owner by its heartbeat expiry

The temporary follow-up edit made during diagnosis was reverted. The worktree is clean at the held commit. No PR was pushed.

## Root-cause hypothesis (unconfirmed)

The state-owner path and Gateway lock path do not consistently preserve the original `GatewayLockNamespaceError`: the fs-safe state-owner acquisition path appears to convert namespace-proof refusal into generic `GatewayStateOwnerContentionError` / `failed to acquire gateway state ownership`. Separately, the Windows fallback PID/start-time identity is cached across mocked platform/boot-probe transitions in the namespace tests, and the retry branch treats some live foreign-heartbeat cases as retryable instead of failing fast. The temporary-directory fixture may also exercise a different canonical state-owner path than the file written by the test.

These are hypotheses only; assertions must not be relaxed until reproduced with a minimal test.

## Weekend next steps

1. Reproduce one failure with a single test and log only resolved owner path, lock path, namespace classification, and error class.
2. Trace `acquireGatewayStateOwnerFile` through `@openclaw/fs-safe/file-lock` to preserve typed namespace errors without bypassing stale-lock safety.
3. Separate live foreign namespace = fail fast; stale foreign namespace = bounded retry/reclaim; unknown identity = bounded Windows back-off only.
4. Make the fixture use the exact canonical owner path returned by the acquisition path, then add a regression for the undefined/temp-path case.
5. Run the focused namespace suite, `gateway-lock.test.ts`, supervised-lock tests, typecheck, and lint. Only then create/push the PR.
