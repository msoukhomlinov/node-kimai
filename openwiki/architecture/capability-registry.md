---
type: architecture
title: Capability Registry and Generation Pipeline
description: How the machine-readable capability registry (capabilities.json and src/capabilities.ts) is derived from the API spec and plan, what each record contains, and which scripts gate drift.
tags: [capabilities, registry, codegen, drift-gate]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-08T16:10:40.660Z
sources:
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-3383a16d78dafb1db01162a3
    resource: repo://scripts/check-capabilities.mjs
  - id: openwiki-source-0843d00131b708e8c127a8c9
    resource: repo://scripts/check-negative-fixture.mjs
  - id: openwiki-source-583800b7070d5c4b3a3b786c
    resource: repo://scripts/derive-plan.mjs
  - id: openwiki-source-f98a78ef91839fd28ee0944e
    resource: repo://scripts/generate-capabilities.mjs
  - id: openwiki-source-5f756d8f8026524d463c79db
    resource: repo://src/capabilities.ts
  - id: openwiki-source-2bb161f694b382fe3394e16a
    resource: repo://src/mcp/dispatch.ts
  - id: openwiki-source-57654feffcadb412ceb349ac
    resource: repo://src/operations/invoke.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-08T16:10:40.660Z" }
---

# Capability Registry and Generation Pipeline

The registry describes every SDK operation (for example `timesheets.stop`) as data: its effect, flags, dry-run support, input schema, pagination, retry and error metadata. It is the single source that the invoke layer ([operations-invoke.md](operations-invoke.md)) and the MCP catalog ([mcp-catalog-and-dispatch.md](mcp-catalog-and-dispatch.md)) read from. The typed methods it describes live in [resource-clients.md](resource-clients.md).

## Pipeline

<!-- openwiki: mermaid parse failed and this diagram was converted to a text fence so it does not break rendering. Fix the diagram source and restore the mermaid fence. Parser error: Heuristic: an unescaped angle bracket inside a label breaks rendering; rephrase the label. -->
```text
flowchart LR
  spec[api-docs.json] --> derive["derive-plan.mjs<br/>(npm run plan:derive)"]
  src["src/resources/*.ts"] --> derive
  derive --> plan[capabilities.plan.json]
  plan --> generate["generate-capabilities.mjs<br/>(npm run capabilities:build)"]
  src --> generate
  types["src/types/timesheet.ts"] --> generate
  generate --> caps[capabilities.json]
  generate --> ts["src/capabilities.ts<br/>(zero imports)"]
  generate --> schema[capabilities.schema.json]
  plan --> check["check-capabilities.mjs<br/>(npm run capabilities:check)"]
  caps --> check
  ts --> check
```

1. `scripts/derive-plan.mjs` derives `capabilities.plan.json` from `api-docs.json` plus the source tree. It fills only the derivable columns; judgement columns such as helper, flags, metadata, compact, resolution, staleCheck, redaction, errors and tests are preserved verbatim on every re-run. The script is idempotent: `generatedAt` only advances when the derived content actually changes, so an unchanged re-run is a no-op in git. It also derives each resource's pagination fact (a `list` endpoint paginates only when the spec declares `page`/`size` query params) and never rewrites an authored helper row (one with `endpoint: null`). Status only moves forward on a re-run — a re-derivation cannot downgrade a row from `tested` to a lower rank.
2. `scripts/generate-capabilities.mjs` (`npm run capabilities:build`) turns plan rows whose status is `implemented` or `tested` into records; planned-but-unbuilt rows stay out of the registry and are reported as coverage gaps. A record's `inputSchema` and the compact shape's dropped fields are derived at build time from the TypeScript sources — the method signature in `src/resources/<Client>.ts` and the `TimesheetEntity`/`TimesheetSummary` interface pair in `src/types/timesheet.ts` — never hand-maintained twice. The script writes the `capabilities.json` group sections, regenerates `src/capabilities.ts` and writes `capabilities.schema.json`. `--group <name>` limits the rebuild to one group's section and preserves the other groups' sections verbatim (batch mode); a full run rebuilds the file whole.
3. `scripts/check-capabilities.mjs` (`npm run capabilities:check`) is the gate. `scripts/check-negative-fixture.mjs` (`npm run capabilities:check:fixture`) proves the gate fails on drifted input.

`src/capabilities.ts` has zero imports so the `./capabilities` subpath entry stands alone. Everything between its `[GENERATED:CAPABILITIES:START]` and `[GENERATED:CAPABILITIES:END]` markers is generated and must not be hand-edited; the generator is re-runnable because the module is a plain-literal render (`renderCapabilitiesTs`) of the group sections.

## Record shape

A `CapabilityRecord` (`src/capabilities.ts`) carries:

- `id` (`resource.operation`), `resource`, `operation`, `kind` (`primitive` for endpoint methods, `helper` for the agent layer) and `endpoint`.
- `effect`: `read`, `write` or `destructive`. `flags` is a list drawn from sensitive, idempotent and requiresApproval. `dryRun` says whether the operation supports a dry run.
- `inputSchema`: a map of argument name to `{ type, required, description }`. Key order is the typed method's positional order, which the invoke layer relies on (`buildArgs` in `src/operations/invoke.ts` iterates `Object.keys(record.inputSchema)`).
- `outputSchema` (`{ type, drops }` — the primitive's return type, or the helper's compact shape with the fields it drops named honestly), `examples` (≥1 deterministic synthesized call; mutations carry the `{ dryRun: true }` bag), `permissions` (always `unknown` — the Kimai API documents no per-operation scopes), `pagination` (either `page` with vendor default and maximum page size, or `none`), `resolution` (helpers only), `retry`, `errors`, `metadata`, `compact`, `status` and `tests`.
- `staleCheck`: the plan hash, source file and hash, and test files and hash pinned at build time.

Derived exports are `CAPABILITY_GROUPS`, `CAPABILITIES` (the flat record list), `CAPABILITY_PLAN_HASHES`, `getCapability(id)`, `CAPABILITY_NAMES`, and the `READ_OPERATIONS`, `WRITE_OPERATIONS` and `DESTRUCTIVE_OPERATIONS` lists. All are computed from the records, never hand-maintained.

Consumers read through `getCapability` and never keep their own copy of the table: `dispatchOperation` in `src/mcp/dispatch.ts` refuses a call whose dispatcher effect differs from the record's, and the invoke path resolves records the same way (see [mcp-catalog-and-dispatch.md](mcp-catalog-and-dispatch.md) and [operations-invoke.md](operations-invoke.md)).

The retry metadata only states which statuses a caller may safely re-issue (`[429, 500, 502, 503, 504]` for reads and idempotent-flagged operations; none for other mutations). The transport itself does not retry (see [client-and-transport.md](client-and-transport.md)).

## Drift gating

`runCheck` in `scripts/check-capabilities.mjs` runs rule groups tagged `[registry-section]`, `[row-coverage]`, `[mutation-safety]`, `[judgement]`, `[metadata]`, `[test-rows]`, `[staleness]` and `[ship]`, and returns `{ failures, passed, checks }` — failures are rule-tagged strings, never a crash:

- A mutation must declare an effect and `dryRun: true`.
- Every plan row must carry every key in `ROW_KEYS`; `null` means "explicitly none", a missing key is a defect. Effects, statuses, helper bases and redaction values are checked against closed sets, and a helper row must carry a rationale.
- Row coverage is bidirectional: every in-scope implemented/tested row has a status-matched record, and every record matches a non-planned plan row.
- For a `tested` row, every `tests[]` title must appear verbatim (in either quote style) inside the named test file.

The staleness gate has three parts:

- Each group section's `planHash` must equal the SHA-256 of the plan file bytes as read by the checker.
- Each record's `staleCheck` pins the build-time SHA-256 of its client source file and, where test files are declared, the SHA-256 of those file hashes joined with `\n`; a mismatch or a missing test file fails.
- The committed `src/capabilities.ts` must equal a fresh re-render of the current `capabilities.json` sections after `builtAt` timestamps are normalised via `normalizeBuiltAt` (git does not preserve mtime, so a re-render must be a no-op in git). A hand-edited registry therefore fails.

`--ship` additionally fails if any row remains planned or only implemented.

`runCheck` takes injectable file reads. `check-negative-fixture.mjs` spawns the checker with the `--plan` and `--registry` overrides, once against `test/__fixtures__/capabilities.plan.drifted.json` — the committed plan plus six pinned defects (a mutation with `dryRun: false`, a mutation without a staleCheck answer, a helper without a rationale, an out-of-set redaction, an implemented row downgraded to planned, and a ghost test title) — and once against a temporary copy of `src/capabilities.ts` with one `"dryRun": true` literal flipped. It exits non-zero if the gate passes on either, so a toothless gate is itself a failure. The drifted plan must also produce at least 5 failures across at least 4 distinct rules, and the tampered registry must trip a `[staleness]` rule specifically. Before either proof runs, the script checks that the fixture's row ids still match `capabilities.plan.json` and fails with a "fixture is stale" message otherwise, so the fixture cannot silently rot.

The catalog derived from the registry is built by a separate script, described in [mcp-catalog-and-dispatch.md](mcp-catalog-and-dispatch.md). The order of these gates in the full verify run is owned by [../operations/build-verify-release.md](../operations/build-verify-release.md).
