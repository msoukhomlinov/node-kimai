---
type: architecture
title: Resource Clients, Paging, Dry-Run and Helpers
description: How the per-resource clients are structured, how Kimai's bare-array paging is handled, the dry-run mutation envelope, bounded helper limits, and the timesheet resolve, search and getContext helpers.
tags: [resources, paging, dry-run, helpers, resolve]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-08T16:10:40.660Z
sources:
  - id: openwiki-source-70e4b2761b73c09c7ad31136
    resource: repo://src/client.ts
  - id: openwiki-source-57654feffcadb412ceb349ac
    resource: repo://src/operations/invoke.ts
  - id: openwiki-source-79962e9f34fcc677c99e5e9c
    resource: repo://src/resources/ActionsClient.ts
  - id: openwiki-source-77bd11c58038f91e7a76b901
    resource: repo://src/resources/ActivityClient.ts
  - id: openwiki-source-ec27b69dbfc5b869c3aa7a34
    resource: repo://src/resources/CustomerClient.ts
  - id: openwiki-source-9e0b87e93c3e5a77d4cf7feb
    resource: repo://src/resources/paging.ts
  - id: openwiki-source-341395b96da8d3175efebe9a
    resource: repo://src/resources/ProjectClient.ts
  - id: openwiki-source-37942753b1cd26836a55ae95
    resource: repo://src/resources/TagClient.ts
  - id: openwiki-source-8103f98673a59f87b466d1ca
    resource: repo://src/resources/TeamClient.ts
  - id: openwiki-source-bf48a8902a38b2ea421ffd0f
    resource: repo://src/resources/TimesheetClient.ts
  - id: openwiki-source-b3579fe03e4d25a1af5223af
    resource: repo://src/resources/UserClient.ts
  - id: openwiki-source-795e1a7dc3ec1be94d67ae7d
    resource: repo://src/types/common.ts
  - id: openwiki-source-401aa8b389f1d4f1cad114ec
    resource: repo://test/resources/actions.test.ts
  - id: openwiki-source-12d212f31e14006e72eb5f18
    resource: repo://test/resources/timesheet.test.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-08T16:10:40.660Z" }
---

# Resource Clients, Paging, Dry-Run and Helpers

Each Kimai resource has a client class in `src/resources/`: activities, customers, projects, timesheets, users, tags, teams, invoices, approval bundle, config, system, export and actions, re-exported from the `src/resources/index.ts` barrel. `ApiClient` instantiates each one in its constructor and exposes it as a property ([client-and-transport.md](client-and-transport.md)). A client receives the `ApiClient` and issues requests through its `get`, `post`, `patch` and `delete` verbs. Path segments are built with `pathId` and `pathToken`, whose rules are owned by [client-and-transport.md](client-and-transport.md). Failures are the typed errors in [errors.md](errors.md).

Each method corresponds to a registry record ([capability-registry.md](capability-registry.md)). `invokeOperation` calls these methods by name ([operations-invoke.md](operations-invoke.md)). `TimesheetClient` is the richest client and is used below as the reference: alongside the plain resource methods it carries the shared paging reads, the `{ dryRun: true }` mutation envelope and the `resolve`, `search` and `getContext` helpers.

## Small clients: `ActionsClient`

`ActionsClient.getActions(resource, id, view, locale)` validates `resource` against the closed set `activity`, `customer`, `project` and `timesheet`, throwing `KimaiConfigError` for anything else, before any request. It builds the path with `pathId(id)`, `pathToken(view)` and `pathToken(locale)`.

## Paging

Kimai list endpoints return a bare array with no totals, so `src/resources/paging.ts` derives continuation from the page size:

- `pageParams` defaults `page` to 1 and `size` to 100. A `page` or `size` that is not a positive integer throws `KimaiConfigError`. It is never clamped.
- `streamPages` yields `{ items, page, size, hasMore }` where `hasMore` is true when the page was full (`items.length === size`). It stops after the first short page. It throws `KimaiConfigError` if it would walk past 100,000 pages, as a runaway-loop guard. A non-array payload is treated as an empty page.
- `streamItems` flattens pages into records, `collectPages` collects them into an array, and `streamOnce` serves non-paginated resources, which send no page or size.
- `TimesheetClient.list` returns an async iterable of records. `listPages` returns an async iterable of pages. `listAll` collects every record into an array. When neither `user` nor `users` is given, the list sends `user=all`.

Because `list` and `listPages` return iterables, the invoke layer refuses them. See [operations-invoke.md](operations-invoke.md).

```mermaid
flowchart LR
  L["list(params)"] --> P["pagePlan: user=all default, pageParams"]
  P --> SI["streamItems: flatten pages"]
  LA["listAll(params)"] --> CP["collectPages: gather array"]
  LP["listPages(params)"] --> SP["streamPages"]
  SI --> SP
  CP --> SI
  SP --> G{"page full?"}
  G -->|"items.length === size"| N["next page"]
  N --> SP
  G -->|short page| E["stop, hasMore: false"]
```

## Dry-run mutations

Every `TimesheetClient` mutation (`create`, `update`, `delete`, `updateMeta`, `stop`, `restart`, `duplicate`, `toggleExport`) accepts `{ dryRun: true }` and then issues no wire call. It returns a `DryRunResult` (`src/types/common.ts`) with these fields:

- `operation`, `wouldApply: true`, `target { resource, ids }` and `request { method, path }`.
- `checks`, a list of named pass or fail entries such as a valid positive target id.
- `impact { affected, scope, reversible }`, `simulated: true`, `warnings`, and `data` (the input that would be applied) when there is one.

`mutationDryRun` always adds two warnings: referenced resources are not verified, and impact is a best-effort estimate. The `update` dry run adds a third warning: the current record is not fetched, so no diff is computed. The `delete` dry run adds a warning that the delete is irreversible. For example, a create dry run checks that `project` and `activity` are valid ids and warns when `begin` is missing.

## Bounded helpers

- **Limit.** `helperLimit` defaults a helper `limit` to 25. The maximum is `MAX_HELPER_LIMIT` (100), and a non-integer or out-of-range value throws `KimaiConfigError` instead of being clamped.
- **Compact shapes.** Helpers return `TimesheetSummary` by default (`toTimesheetSummary` keeps id, begin, end, duration, break, user, project, activity, description, rate, exported, billable and tags). `expand: true` returns full records.
- **`search`.** It makes one bounded request with the spec's filters and `size` equal to the limit. It sends `user=all` unless `user` or `users` is given. Without `user` it relies on the vendor's permission to view other users' timesheets, so it needs that permission. The result is sliced to the limit.
- **`getContext(id)`.** It fetches the timesheet, then the user, activity and project in parallel (only for references that are numeric ids), then the project's customer. At most three requests are in flight, then the dependent customer read.
- **`getActive`.** It is caller-scoped: it serves the API key's own running timesheets and takes no user parameter.

## Resolution

`timesheets.resolve(identifier)` accepts `{ id }`, `{ begin }`, a bare number, a numeric string or a begin-timestamp string. An empty string, or an object without a numeric `id` or a string `begin`, throws `KimaiConfigError`.

- An id is a direct fetch. A miss throws `NOT_FOUND` and never returns `null`.
- A begin value is one server-filtered read (`begin=<value>&user=all`) with a single page of `RESOLVE_SCAN_PAGE_SIZE` (500) records. Zero hits give `null`, one hit gives the record, and more than one throws `RESOLUTION_AMBIGUOUS` with the candidate ids ([errors.md](errors.md)). The vendor's begin filter means "at or after", so a stale timestamp commonly matches several records and is ambiguous.

<!-- openwiki: mermaid parse failed and this diagram was converted to a text fence so it does not break rendering. Fix the diagram source and restore the mermaid fence. Parser error: Heuristic: a semicolon inside a label breaks rendering; rephrase the label. -->
```text
flowchart TD
  I["resolve(identifier)"] --> T{"identifier kind"}
  T -->|"number / numeric string / { id }"| D["GET /api/timesheets/{id}"]
  D -->|"404"| NF["throw NOT_FOUND, never null"]
  D -->|hit| V["value, resolutionCost: direct"]
  T -->|"begin string / { begin }"| S["one read: begin=&lt;value&gt;&amp;user=all&amp;size=500"]
  S -->|0 hits| N["null"]
  S -->|1 hit| U["value, resolutionCost: server-filter"]
  S -->|"&gt; 1 hits"| A["throw RESOLUTION_AMBIGUOUS with candidate ids"]
```

## Output shapes and tests

By default `resolve` returns a compact `TimesheetSummary`. `expand: true` returns the full record, and `resolutionDetails: true` returns a `Resolution` wrapper (`src/types/common.ts`) with `value`, `resolutionCost` (`direct`, `server-filter` or `client-scan`), `scanned`, `scanTruncated` and optional `candidates`; both modifiers compose, so `expand` with `resolutionDetails` fills the wrapper with the full record.

Focused tests: `test/resources/paging-validation.test.ts` pins the `pageParams` refusal branches and the traversal guard behaviour of `streamPages`, `streamItems`, `collectPages` and `streamOnce`. `test/resources/timesheet.test.ts` pins the `user=all` list defaults, the pagination walk, the resolve branches (`direct`, `server-filter`, ambiguity with candidate ids, `NOT_FOUND` on a miss), the search limit bounds and `getContext` request budget.
