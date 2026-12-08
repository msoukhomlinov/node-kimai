---
type: architecture
title: Typed Error Contract
description: The ApiError hierarchy, the closed category vocabulary, how HTTP status maps to class, code, category, retryability and suggested action, and the local KimaiConfigError and ResolutionError types.
tags: [errors, api-error, categories, retry]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-08T16:10:40.660Z
sources:
  - id: openwiki-source-70e4b2761b73c09c7ad31136
    resource: repo://src/client.ts
  - id: openwiki-source-198604e930e645fde95804c1
    resource: repo://src/errors.ts
  - id: openwiki-source-6a3b5e8588b45fe998d20819
    resource: repo://src/guards.ts
  - id: openwiki-source-d1fbef09192ffbab6eff0bc2
    resource: repo://src/index.ts
  - id: openwiki-source-2bb161f694b382fe3394e16a
    resource: repo://src/mcp/dispatch.ts
  - id: openwiki-source-57654feffcadb412ceb349ac
    resource: repo://src/operations/invoke.ts
  - id: openwiki-source-ae685eb13b181745a41c0cef
    resource: repo://test/errors-identity.test.ts
  - id: openwiki-source-74c6b0267a12bbfb67847a09
    resource: repo://tsup.config.ts
  - id: openwiki-source-fbadcd8591b65031efaaedce
    resource: repo://vitest.config.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-08T16:10:40.660Z" }
---

# Typed Error Contract

Failures the SDK raises deliberately are an `ApiError` or a subclass (`src/errors.ts`); a success body that cannot be read passes through as the underlying error (see [client-and-transport.md](client-and-transport.md)). The root entry (`src/index.ts`) and the `./errors` subpath export the very same classes — see [Single class identity](#single-class-identity) below. `isKimaiError(err)` in `src/guards.ts` is an `instanceof ApiError` check that narrows `err` to `ApiError`, so `err.code`, `err.category`, `err.retryable`, `err.suggestedAction` and `err.httpStatus` are readable after the guard. Where errors are produced from the wire is described in [client-and-transport.md](client-and-transport.md).

## Fields

`ApiError` extends `Error` and carries:

- `status`, `httpStatus` (defaults to `status`), `data`, `request` (empty string if absent) and `code`. `status: 0` is the convention for errors raised without any wire activity or without a response (transport aborts and network failures included).
- `category`, `retryable`, `operation`, `vendorError`, `resourceIds`, `suggestedAction`, `correlationId` and `retryAfter`.

When `category` or `retryable` is omitted, the constructor derives them from `status` via `categoryForStatus` and `retryableForStatus`.

## Categories

`ErrorCategory` is a closed set: `auth`, `not_found`, `validation`, `conflict`, `rate_limit`, `server`, `network`, `timeout`, `resolution`, `policy`.

## Status mapping

`createApiError({ status, ... })` in `src/errors.ts` is the factory for wire-shaped errors; the table is what its helpers (`categoryForStatus`, `defaultCodeForStatus`, `suggestedActionForStatus`) produce:

| Status | Category | Default code | Class |
| --- | --- | --- | --- |
| 400 | validation | `BAD_REQUEST` | `BadRequestError` |
| 401 | auth | `UNAUTHORIZED` | `UnauthorizedError` |
| 403 | auth | `FORBIDDEN` | `ForbiddenError` |
| 404 | not_found | `NOT_FOUND` | `NotFoundError` |
| 409, 412 | conflict | `CONFLICT` | base `ApiError` |
| 422 | validation | `VALIDATION_FAILED` | `UnprocessableEntityError` |
| 429 | rate_limit | `RATE_LIMITED` | `RateLimitError` |
| 5xx | server | `SERVER_ERROR` | `ServerError` |
| other | server | `HTTP_<status>` | base `ApiError` |

Each named subclass pins its status and default SCREAMING_SNAKE code, and accepts an explicit `code` override; `ServerError` requires `status` and nothing else is fixed.

- A request that never got a response uses `status: 0`. Such a status falls through to category `server` unless the category is set explicitly. The transport sets `timeout` or `network` explicitly (below).
- `retryable` is true only for 429 and for status 500 and above (`retryableForStatus`). `TIMEOUT` and `NETWORK` errors set it true explicitly, and the local error types below set it false.
- `createApiError` fills `code`, `vendorError` (falling back to `data`), `retryable` and `suggestedAction` before choosing the class by status; explicitly structured options always win.
- `suggestedAction` is a fixed sentence per status: fix the payload for 400 and 422, check the token for 401, verify permissions for 403, verify the id for 404, re-read and retry for 409 and 412, back off and honour `retryAfter` for 429, and retry with backoff for 5xx. Other statuses have none.

## Transport-origin errors

A request abort becomes category `timeout`, code `TIMEOUT`. A fetch failure with no response becomes category `network`, code `NETWORK`, with the original error under `data`. Both are retryable, carry `status: 0`, and get the per-request `correlationId`. The transport also raises `createApiError` for a non-2xx response, filling `vendorError` from the error body and `retryAfter` from the `Retry-After` header (both delta-seconds and HTTP-date forms are accepted, via `parseRetryAfter` in `src/client.ts`); the message prefers the body's `message` or `title` field. The mechanics, including the deadline versus caller-abort message, are in [client-and-transport.md](client-and-transport.md).

## Local errors (no wire activity)

- `KimaiConfigError` is raised for an argument or configuration the SDK refuses locally, before any wire activity. It has status 0, category `validation`, default code `CONFIG_ERROR` and `retryable: false`. Its constructor accepts `operation`, `code` and `suggestedAction`, which the invoke layer uses for its refusal codes: `REFUSAL_CODES` in `src/operations/invoke.ts` maps `INVALID_INPUT` to `CONFIG_ERROR` and adds `UNKNOWN_OPERATION`, `UNREACHABLE_OPERATION` and `DISPATCHER_EFFECT` (the last used by the MCP effect dispatcher in `src/mcp/dispatch.ts`), all raised as `KimaiConfigError` (see [operations-invoke.md](operations-invoke.md)). The root guards use it too: `pathId`, `pathToken` and `assertSafeRequestPath` in `src/guards.ts` throw it before a request is built.
- `ResolutionError` has category `resolution` and `retryable: false`. It has two codes. `ResolutionError.ambiguous` sets `RESOLUTION_AMBIGUOUS`, with candidate ids on `resourceIds` and a default action to retry with one of them. `ResolutionError.truncated` sets `RESOLUTION_TRUNCATED` for a bounded scan that stopped at its cap, and its default action is to narrow the identifier. Resolution behaviour itself is covered in [resource-clients.md](resource-clients.md).

## Single class identity

Consumers must be able to treat an error raised by the root entry and one raised via the `./errors` subpath as the same class. Every source file therefore imports the errors module by the package's own name — `from 'node-kimai/errors'` (a self-reference), visible in `src/index.ts`, `src/guards.ts`, `src/client.ts` and the resource clients — and the build keeps that specifier external so each emitted bundle re-exports the single physical `dist/errors.{js,cjs}` instead of inlining its own copy of `ApiError`. The tsup `external` setting, the matching vitest alias of `node-kimai/errors` to `src/errors.ts` in the test graph, and the enforcement of this guarantee are described in [build-verify-release.md](../operations/build-verify-release.md).

Tests: `test/errors-identity.test.ts` (the issue #11 regression suite) rebuilds `dist` if it is stale, spawns node against the built package in both ESM and CJS, and checks that the root entry and the `./errors` subpath share one `ApiError` (and one `RateLimitError`) class identity, so `instanceof` and `isKimaiError` accept instances from either copy. `test/guards.test.ts` covers the guards.
