---
type: architecture
title: MCP Catalog, Dispatcher and Untrusted Content
description: The generated node-kimai/mcp catalog (CORE and META tools, per-operation rows, refusals, bounded catalog paging), the effect-checking dispatchOperation, and the untrusted-content wrapping helpers a host applies to tool results.
tags: [mcp, catalog, dispatch, untrusted-content]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-08T16:10:40.660Z
sources:
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-624810923dc7b93d871b0100
    resource: repo://scripts/build-tool-catalog.mjs
  - id: openwiki-source-ba07b8a77b02fcee6813cf41
    resource: repo://scripts/project-mcp-tools.mjs
  - id: openwiki-source-597d7a9224b67175b07a381d
    resource: repo://src/mcp/catalog.generated.ts
  - id: openwiki-source-2bb161f694b382fe3394e16a
    resource: repo://src/mcp/dispatch.ts
  - id: openwiki-source-55cdb8797078963448305728
    resource: repo://src/mcp/index.ts
  - id: openwiki-source-dea860c46d1e849461146036
    resource: repo://src/untrusted.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-08T16:10:40.660Z" }
---

# MCP Catalog, Dispatcher and Untrusted Content

The SDK does not ship an MCP server. It ships the data and helpers a host needs to build one, as the `node-kimai/mcp` and `node-kimai/untrusted` subpaths (`package.json` exports `./mcp` and `./untrusted`; neither has an MCP runtime dependency).

## Generated catalog

`src/mcp/catalog.generated.ts` is written by `scripts/build-tool-catalog.mjs` from `capabilities.json` and `MCP_TOOL_OVERRIDES.json` (see [capability-registry.md](capability-registry.md)). It also writes the machine-readable mirror `MCP_TOOL_CATALOG.json`, which carries the same counts the generated module exports. The projection rules live in `scripts/project-mcp-tools.mjs`. Do not hand-edit the generated file. `npm run catalog:check` (and `npm run verify`) fails when either artifact on disk differs from what the script would write, or when a reachability invariant breaks — for example a registry operation with no catalog row, a reachable operation that is neither exposed as a tool nor explained, or a reachable operation absent from its effect's dispatch enum. `CATALOG_PLAN_HASH` records the registry plan hash it was built from.

Contents:

- `CATALOG` has one row per registry operation, including operations with no dedicated tool, so a capability is discoverable rather than indistinguishable from a missing one. A row carries `op`, `tool` (the dedicated tool, or `null`), summary, `when` guidance, `effect`, `requires`, `dry_run`, `confirm_required`, `reachable`, and — for a refused operation — `reason`. An operation without a tool is still callable through the dispatch tools.
- `CORE_TOOLS` is the always-present profile: `kimai_catalog`, `kimai_describe`, `kimai_read`, `kimai_write`, `kimai_delete`, `kimai_get_current_user`, `kimai_search_timesheets`, `kimai_search_customers`, `kimai_search_projects` and `kimai_get_week_status`. The core is computed by the projection from `CORE_RULE` (requirements R1–R5, with R5 stating that writes are not in the core); `scripts/check-mcp-surface.mjs` asserts the module cannot drift from the projection. Writes are reached through `kimai_write` and `kimai_delete`.
- `META_TOOLS` are the meta tools (catalog, describe, read, write, delete), with descriptions owned by the projection and the read/write/delete `operation` enums filled from the registry. `TOOL_DESCRIPTIONS` and `TOOL_TEXT_OVERRIDES` carry the served text, and `SERVED_TEXT_RULE` states how it is composed. `test/mcp-served-text-single-source.test.ts` runs the real generator to assert an overridden tool's text appears once, with no re-appended bounds line.
- `EXPOSED` maps an operation to its dedicated tool. `DISPATCH_OPERATIONS` lists, per effect, the operations each dispatch tool accepts (the generator fails the build when any reachable operation is missing from its effect's list). `CONFIRM_REQUIRED_OPERATIONS` lists every destructive operation plus every write the registry flags `requiresApproval`.
- `REFUSALS` lists operations the dispatch tools will not serve, derived from the projection's binary/download exclusion rule (`data.excluded`). The only entry is `invoices.download`, refused because the SDK returns bytes, which are not an MCP tool result.
- `INPUT_CONTRACTS` holds one closed JSON-schema contract per reachable operation, built from the registry's declared fields and the vendored `api-docs.json` spec: where the vendor declares a request body, the served body field carries the vendor's field list and required set, and the generator fails the build if the served contract omits a vendor-required write field. `dry_run` and `confirm` are the tool's own top-level arguments and are never part of the contract. `kimaiDispatchInputSchema(effect)` builds the `kimai_read`, `kimai_write` or `kimai_delete` input schema from them, with a `oneOf` branch per operation; a confirm-required branch requires `confirm` to equal the operation key. The contract is a served claim, not a second validator: enforcement stays in [operations-invoke.md](operations-invoke.md).

### Catalog paging

`catalogPage` returns totals (total, reachable, unexposed and unreachable operations) plus a filtered, offset-based page. Filters are ANDed: `effect`, `resource`, and `unexposed_only`, which keeps only reachable operations with no dedicated tool. The default `limit` is `DEFAULT_CATALOG_LIMIT` (40) and the hard maximum is `MAX_CATALOG_LIMIT` (100). A `limit` that is not an integer from 1 to the maximum, or an `offset` that is negative or not an integer, throws rather than being clamped. The error comes from the generated module's `configError`, a plain `Error` named `ConfigError`, not a `KimaiConfigError`. Lookup helpers `catalogRow`, `requireCatalogRow` and `nearestKeys` use exact keys. An unknown key is refused with the nearest keys named, with no fuzzy matching. `describeOperation` and `inputFields` build the describe view from a registry record the host passes in.

## dispatchOperation

`dispatchOperation(client, effect, operation, input, options)` in `src/mcp/dispatch.ts` takes the SDK's `ApiClient` directly — there is no host-supplied invoker — and adds only an effect boundary. It throws `KimaiConfigError` with code `DISPATCHER_EFFECT` before any request when:

- `effect` is not `read`, `write` or `destructive`, or
- the operation's registry effect differs from the dispatcher's `effect` (or the record is a dispatcher record); the `suggestedAction` names the dispatcher the operation does belong to.

An unknown operation key passes this check and is refused later by the invoke layer (`UNKNOWN_OPERATION`); a refused operation is rejected there as `UNREACHABLE_OPERATION`. Everything else, namely exact-key lookup, the `REFUSALS` check, closed-input validation, dry-run-first writes and the confirm gate, is delegated to `invokeOperation` and is owned by [operations-invoke.md](operations-invoke.md). The code states the design rule: never add a second write governor. `test/mcp-dispatch.test.ts` pins that a refusal is byte-identical to `invokeOperation`'s, that matching effects pass through to the typed method, and that no refusal touches the network.

## Untrusted content

`src/untrusted.ts` has zero imports and is a pure helper applied only in the projection layer. SDK methods keep returning raw values.

- `wrapUntrusted` wraps a string in `<untrusted_content>...</untrusted_content>`. It first neutralises literal open and close tags inside the text with a literal (not interpreted) escaped spelling: `<` becomes a backslash followed by `u003C`, `>` becomes a backslash followed by `u003E`, and the `/` of the close tag becomes a backslash followed by `/`, so a value cannot forge the boundary. It returns `undefined` (leave alone) for non-strings, the empty string and the `[REDACTED]` marker. An exactly wrapped value is returned as is, so wrapping is idempotent.
- `markUntrusted` wraps named fields of one plain record and returns a copy. `deepMarkUntrusted` does this recursively through arrays and plain objects, for paged envelopes and dry-run envelopes that echo a body. Neither mutates the input.
- `stripUntrustedWrapper` and `stripUntrustedDeep` remove one exact outer wrapper from strings, for echoed values on writes and filter arguments, and leave the inner text untouched.
- The module never truncates. The caller truncates before wrapping.
