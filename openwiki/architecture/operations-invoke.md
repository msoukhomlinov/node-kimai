---
type: architecture
title: Registry-Validated Invoke (node-kimai/operations)
description: How invokeOperation and planInvoke resolve a registry key, validate input against a closed contract, apply dry-run-first and confirmation governance, and dispatch to the typed resource client method.
tags: [operations, invoke, governance, dry-run]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-08T16:10:40.660Z
sources:
  - id: openwiki-source-2bb161f694b382fe3394e16a
    resource: repo://src/mcp/dispatch.ts
  - id: openwiki-source-57654feffcadb412ceb349ac
    resource: repo://src/operations/invoke.ts
  - id: openwiki-source-c284548ce20368a96d52f416
    resource: repo://test/operations/invoke.test.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-08T16:10:40.660Z" }
---

# Registry-Validated Invoke

`src/operations/invoke.ts`, exported from `node-kimai/operations`, is the one generic call path from a canonical registry key (for example `timesheets.search`) to the typed method on `ApiClient`. It has no MCP types and owns no transport, retries or pagination. The MCP dispatcher ([mcp-catalog-and-dispatch.md](mcp-catalog-and-dispatch.md)) only adds an effect check and delegates here. Validation and write governance live in exactly one place — this module; a second write governor would be a second chance to be wrong.

The data it reads comes from the registry ([capability-registry.md](capability-registry.md)) and from the generated catalog's `INPUT_CONTRACTS` and `REFUSALS`. The methods it ends up calling, including their `{ dryRun }` behaviour, are described in [resource-clients.md](resource-clients.md).

```ts
const kimai = new ApiClient({ baseUrl, token });

await invokeOperation(kimai, 'timesheets.search', { params: { active: 1 } });                          // read
await invokeOperation(kimai, 'timesheets.create', { input: { project: 1, activity: 1, begin } });      // DRY RUN
await invokeOperation(kimai, 'timesheets.create', { input: {...} }, { dryRun: false });                // executes
await invokeOperation(kimai, 'timesheets.delete', { id: 7 }, { confirm: 'timesheets.delete', dryRun: false });
```

## Order of operations

`invokeOperation(client, operation, input = {}, options = {})`:

1. **Resolve.** `resolveOperation` requires a non-empty string and an exact `getCapability` hit. Otherwise it throws `UNKNOWN_OPERATION` naming the five nearest keys (`nearestKeys` from the generated catalog). Keys are never fuzzy-matched and are never method names.
2. **Refusals.** If the key is in the catalog's `REFUSALS`, it throws `UNREACHABLE_OPERATION` with the reason and any alternative (today that entry is `invoices.download`, refused because it returns bytes).
3. **Plan.** `planInvoke` runs the remaining steps with no request.
4. **Dispatch.** It calls the resolved method with the plan's positional arguments.
5. **Backstop.** If the result is an async iterable, it refuses (see below).

`planInvoke` is exported on its own and returns an `InvokePlan`: operation, effect, `execute`, `dryRunSupported`, `dryRun`, target `{ resource, method }`, `args`, `checks` and an `impact` summary. Its internal order is:

1. Resolve the target method, so registry-versus-implementation drift is a refusal even when only planning.
2. Refuse streaming operations.
3. Validate input.
4. Check `confirm`, then governance by effect.

```mermaid
flowchart TD
  A["invokeOperation(client, op, input, options)"] --> B["resolveOperation: exact registry key"]
  B -->|miss| R1["refuse UNKNOWN_OPERATION, names nearest keys"]
  B --> C{"key in catalog REFUSALS?"}
  C -->|yes| R2["refuse UNREACHABLE_OPERATION"]
  C -->|no| D["planInvoke: resolve target method, refuse streaming ops, validate closed contract, confirm + dry-run governance"]
  D -->|any refusal| R3["KimaiConfigError, no request built"]
  D --> E["call the typed resource client method with plan args"]
  E --> F{"result is an async iterable?"}
  F -->|yes| R4["refuse with the streaming CONFIG_ERROR"]
  F -->|no| G["return the result"]
```

The invoke path and its refusal points; every refusal is raised before, or right after the call, and never lets a refusal message carry a payload value.

## Refusal codes

`REFUSAL_CODES` has four entries: `UNKNOWN_OPERATION`, `UNREACHABLE_OPERATION`, `INVALID_INPUT` (whose value is `CONFIG_ERROR`) and `DISPATCHER_EFFECT`. Every refusal is a `KimaiConfigError` ([errors.md](errors.md)) carrying `operation`, `code` and usually a `suggestedAction`, thrown before any request. The one exception is the async-iterable backstop, which runs after the method call (see below). Input-validation messages name keys and paths, never input values. The one exception is the `confirm` mismatch message, which quotes the supplied `confirm` string.

## Input validation

`validateInvokeInput` checks the caller's input against the operation's closed contract:

- No contract for the operation means a refusal, not a pass.
- Input must be an object, `null` or `undefined`.
- Unknown keys are refused. The message lists the valid keys and, where a close match exists, suggests one (exact, prefix or substring match, case-insensitive). `unknownKeysRefusal` is exported for reuse and returns `null` (an error-or-null helper, never a throw) for a clean or non-object input.
- Every key in the contract's `required` list must be present.
- Any key matching `id`, `*Id` or `*_id` must be a safe positive integer. An `identifier` that is a number, or an object with an `id`, must be a positive integer too.
- Value types are not enforced. The contract's `type` keyword renders a named TypeScript type as `object`, so enforcing it would wrongly refuse legitimate string unions (measured against `actions.getActions`' `resource` argument). Typing is left to the typed method.
- Keys such as `dry_run` and `confirm` are not part of the contract and are refused. They belong in `InvokeOptions`; accepting a second spelling would let a caller believe a write was acknowledged when it was not.

## Governance

- **Confirmation.** `needsConfirmation` is true for a `destructive` effect or a `requiresApproval` flag. If `confirm` is present it must equal the operation key exactly, and a mismatch is refused for any effect. A write or destructive operation that needs confirmation is refused without a matching `confirm`.
- **Reads.** `dryRun: true` is refused, because a read has no dry run.
- **Writes and destructive operations.** These are dry-run-first. Only an explicit `dryRun: false` executes. Otherwise the typed method is called with `{ dryRun: true }`, which returns a `DryRunResult` and issues no wire call. A write whose registry record has `dryRun !== true` or whose `inputSchema` exposes no `opts` argument is refused as not invocable, because this dispatcher cannot force it through a dry-run path.
- **Arguments.** `buildArgs` follows the registry `inputSchema` key order and maps the contract fields to positional arguments. For reads, the `opts` argument carries only `limit`, `expand` and `resolution_details` (as `resolutionDetails`) when declared and supplied. For writes it is `{ dryRun }`.
- **`impact`.** `reversible` is false only for destructive operations.

## Streaming refusal

Operations named `list` or `listPages` return async iterables. The invoke path refuses them with a request-free `CONFIG_ERROR`, because it is request-scoped and owns no pagination, and a serialised iterator would be `{}`. The message points at the resource's `search` operation (naming its dedicated tool when the catalog exposes one), or at `listAll` if there is none. An async iterable returned by any other method is refused the same way after the call.

## Target resolution

`resolveInvokeTarget` maps the registry `resource` to the client property (`approval_bundle` becomes `approvalBundle`) and the `operation` to a method, returned bound to the resource object. A missing resource or method is a `CONFIG_ERROR` that names the drift. It is never a `TypeError` at the call site. This is the named unsound corner of the design: the closed key set comes from the served `INPUT_CONTRACTS` while the positional parameter order comes from the registry `inputSchema` — the generator emitted both from the same parameter resolution, and drift between them fails loudly instead of silently.

## Tests

`test/operations/invoke.test.ts` covers the flow: reads dispatch to the typed method, writes default to the no-wire dry-run path, destructive operations execute only with the exact `confirm`, every refusal is zero-wire, streaming operations and registry drift are refused in both the call and planning paths, and the small exported helpers (`resolveOperation`, `resolveInvokeTarget`, `validateInvokeInput`, `unknownKeysRefusal`, `inputContractKeys`, `needsConfirmation`, `REFUSAL_CODES`) behave as documented. `test/mcp-dispatch.test.ts` pins that the dispatcher adds no second validation path — its refusals are byte-identical to `invokeOperation`'s and none touches the network.
