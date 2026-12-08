---
type: operations guide
title: Build, Verify and Release
description: How node-kimai is bundled with tsup, which package subpaths it exports, the npm scripts and the ordered verify gate, the pack and public-surface checks, the MCP surface check, and the test layout.
tags: [build, tsup, verify, release, npm, testing]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-08T16:10:40.660Z
sources:
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-01b67765554b723f0127ac16
    resource: repo://scripts/check-mcp-surface.mjs
  - id: openwiki-source-0843d00131b708e8c127a8c9
    resource: repo://scripts/check-negative-fixture.mjs
  - id: openwiki-source-66dbab57a1140165f0142539
    resource: repo://scripts/public-surface.mjs
  - id: openwiki-source-0d0fb4e283de16529338ded7
    resource: repo://scripts/verify-pack.mjs
  - id: openwiki-source-74c6b0267a12bbfb67847a09
    resource: repo://tsup.config.ts
  - id: openwiki-source-fbadcd8591b65031efaaedce
    resource: repo://vitest.config.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-08T16:10:40.660Z" }
---

# Build, Verify and Release

This page owns the package's subpath exports, npm script names, engine requirement and the verify gate order. For the registry that several gates read, see [capability registry](../architecture/capability-registry.md); for the MCP module the surface check inspects, see [MCP catalog and dispatch](../architecture/mcp-catalog-and-dispatch.md).

## Package shape

The package is ESM-first (`"type": "module"`), `sideEffects: false`, requires Node `>=24.0.0` (`engines`), and declares no runtime `dependencies` (the public-surface gate fails if any appear). Each code subpath maps to a tsup entry and has `import` and `require` conditions, each with `types` and `default` targets (`package.json`). `./package.json` is exported as a plain path with no tsup entry.

Subpaths: `.`, `./resources`, `./types`, `./errors`, `./capabilities`, `./untrusted`, `./mcp`, `./operations`, plus `./package.json`.

The `files` list ships `dist`, `examples`, `README.md`, `LICENSE`, `CHANGELOG.md`, `ARCHITECTURE.md`, `docs/API.md`, `capabilities.json`, `capabilities.schema.json`, `MCP_TOOL_CATALOG.json`, `MCP_TOOL_MANIFEST.md` and `MCP_TOOL_OVERRIDES.json`; `src/` is not shipped.

## Build (tsup)

`tsup.config.ts` builds one entry per subpath, in `esm` (`.js`/`.d.ts`) and `cjs` (`.cjs`/`.d.cts`), with declarations and sourcemaps, `clean: true`, target `node24`, no minification, no code splitting, bundling enabled.

Single `ApiError` identity: sources import the errors module by the package's own name, and `node-kimai/errors` is marked `external`. Every emitted bundle therefore re-exports the one physical `dist/errors.*` file rather than inlining its own copy of the class (`splitting: false` would otherwise give each entry its own class). `vitest.config.ts` aliases `node-kimai/errors` to `src/errors.ts` so tests resolve the same module instance as their relative imports. See [errors](../architecture/errors.md).

## npm scripts

- Build and dev: `build` (`tsup`), `dev` (`tsup --watch`), `clean` (`rimraf dist coverage`).
- Static checks: `typecheck` (three `tsc --noEmit` runs: the main config, `tsconfig.test.json` and `tsconfig.examples.json`), `lint` (eslint over `src` and `test`), `lint:fix`.
- Tests: `test` (`vitest run`), `test:watch`, `coverage` (`vitest run --coverage`).
- Generated artifacts: `capabilities:build`, `capabilities:check`, `capabilities:check:fixture`, `capabilities:check:ship`, `plan:derive`, `mcp:project`, `mcp:project:check`, `catalog:build`, `catalog:check`.
- Surface and packaging: `public-surface`, `mcp:check-surface`, `verify:pack`.

## The verify gate

```mermaid
flowchart TD
    V["npm run verify"] --> T["typecheck"] --> L["lint"] --> B["build"]
    B --> PS["public-surface"] --> CC["capabilities:check"]
    CC --> CF["capabilities:check:fixture"]
    CF --> MP["mcp:project:check"] --> CAT["catalog:check"]
    CAT --> MS["mcp:check-surface"] --> COV["coverage"]
    P["prepublishOnly"] --> C["clean"] --> V
    V --> SHIP["capabilities:check:ship"] --> VP["verify:pack"]
```

`npm run verify` runs, in order and stopping at the first failure: `typecheck`, `lint`, `build`, `public-surface`, `capabilities:check`, `capabilities:check:fixture`, `mcp:project:check`, `catalog:check`, `mcp:check-surface`, `coverage`.

`prepublishOnly` runs `clean`, then `verify`, then `capabilities:check:ship` (the `--ship` mode of the capability checker, where no registry row may remain `planned` or `implemented`), then `verify:pack`. `prepack` runs `build`, so `npm pack` always ships freshly compiled bytes.

### public-surface (`scripts/public-surface.mjs`)

Runs against the built `dist/`, not the sources. It checks that:
1. the `exports` subpaths and the tsup entry keys are the same set; the expected set is derived by parsing `tsup.config.ts` and `package.json`, never hardcoded, so adding an entry point or an export is picked up automatically;
2. every declared export target is a file the build actually emitted;
3. the deep subpaths actually load: `require()` of the CJS target and `import()` of the ESM target for every declared condition;
4. there are no runtime dependencies (`dependencies` must be empty), and no bare specifiers in `dist` other than Node builtins and self-references to the package's own name and its export subpaths (the Node self-referencing that carries the errors design above).

### verify-pack (`scripts/verify-pack.mjs`)

Builds, then runs `npm pack` into a temp directory (clearing `npm_config_dry_run` so a parent `npm publish --dry-run` cannot suppress the tarball) and reads the tarball's file list via `tar -tzf`. It then asserts that:
- every entry in `main`, `module`, `types` and every export target is inside the tarball, and the five data artifacts (`capabilities.json`, `capabilities.schema.json`, `MCP_TOOL_CATALOG.json`, `MCP_TOOL_MANIFEST.md`, `MCP_TOOL_OVERRIDES.json`) are present;
- `src/` is absent;
- every plan hash in the packed `capabilities.json` appears somewhere in the packed `dist` JS — the whole `dist`, since the bundler may hoist the registry into a shared chunk. This catches a stale compiled registry;
- a clean consumer project can install the tarball and `import` every value subpath in ESM and `require` them in CJS; `./types` is type-only (its runtime module is an empty `export {}`) and is only checked to resolve;
- the installed `CAPABILITY_PLAN_HASHES` export equals the hashes in `capabilities.json` (compared as deduplicated sorted sets), read from the installed package rather than the tarball text.

### MCP surface (`scripts/check-mcp-surface.mjs`)

Imports the built `dist/mcp/index.js` and reads `MCP_TOOL_CATALOG.json`, `capabilities.json` and `MCP_TOOL_MANIFEST.md`; it fails if `dist` is missing or the module does not load. node-kimai ships no reference MCP server in this repository, so there is no process to spawn and all checks are static over the generated surface a server is built from. Rules (exit 1 on any violation, `--json` for a machine-readable report):
- **dispatch-tools**: `kimai_read`, `kimai_write` and `kimai_delete` exist in both META and core tool lists, there are exactly three effect-split dispatch tools, and `DISPATCH_OPERATIONS` has exactly the read, write and destructive effects.
- **reachability / dispatch-coverage**: every registry operation has a catalog row, there are no orphan rows, and refused or tool-less rows carry a reason. The module and artifact row counts match. Every reachable operation appears in the dispatcher enum for its registry effect, and every enum member belongs to that effect and is a registry operation.
- **core-size**: the core tool count, the registry-record count and the catalog-entry count (registry operations minus core registry operations) must equal the numbers stated in `MCP_TOOL_MANIFEST.md`, and the artifact's `coreTools` count must equal the module's `CORE_TOOLS`. There must be exactly five META tools.
- **meta-descriptions**: each META tool description appears verbatim in the manifest (whitespace and escaped pipes normalised) and is at least 40 characters.
- **credential-leak**: regex scans of `src/mcp/catalog.generated.ts`, the catalog JSON and the manifest for bearer headers, `api_token` assignments, credential-shaped literals and long hex strings. Every input contract must be closed (`closed: true`, `additionalProperties: false`), declare no credential-shaped field and no top-level `dry_run` or `confirm` property, and every dispatchable operation must have a contract.

### capabilities:check:fixture (`scripts/check-negative-fixture.mjs`)

A checker that has never failed is an untested checker. This script drives `check-capabilities.mjs` against deliberately drifted inputs and fails if the gate passes: Proof 1 uses the committed fixture `test/__fixtures__/capabilities.plan.drifted.json` (six pinned defects) and requires at least 5 failures across at least 4 distinct rules; Proof 2 flips one record's `dryRun` in a copy of `src/capabilities.ts` and requires the `[staleness]` re-render rule to fire.

## Tests and coverage

Tests live under `test/` as `test/**/*.test.ts` (`vitest.config.ts` include), with globals enabled and the node environment. The layout has top-level suites for the client, timeouts, errors identity, guards, request paths, untrusted handling and the MCP catalog, dispatch and served text. `test/operations/` covers the operations invoke path, `test/resources/` has per-resource suites, and `test/__fixtures__/` holds the drifted-plan fixture the negative-fixture proof feeds to the capability checker. Coverage uses v8; thresholds are 90 lines, 90 functions, 80 branches and 90 statements, enforced by `npm run coverage` as the last verify step. `src/index.ts`, `src/types/**` and `src/resources/index.ts` are excluded from coverage.
