---
type: quickstart
title: Quickstart
description: Entry point for node-kimai, a TypeScript client SDK for the Kimai time-tracking API. Shows how to construct a client and routes common tasks to the right wiki page.
tags: [quickstart, overview, sdk, kimai]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-08T16:10:40.660Z
sources:
  - id: openwiki-source-6a83ce77327c8f7dc294c306
    resource: repo://examples/quickstart.ts
  - id: openwiki-source-5b54a58d1b51cd490b0e7162
    resource: repo://package.json
  - id: openwiki-source-70e4b2761b73c09c7ad31136
    resource: repo://src/client.ts
  - id: openwiki-source-d1fbef09192ffbab6eff0bc2
    resource: repo://src/index.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-08T16:10:40.660Z" }
---

# Quickstart

node-kimai is a TypeScript client SDK for the Kimai time-tracking API. It uses native `fetch` and declares no runtime dependencies; the `package.json` carries only `devDependencies` and `engines` (`>=24.0.0`). Build and package details are on [build, verify and release](operations/build-verify-release.md).

The fastest path is three steps: construct an `ApiClient`, call a resource client method, and catch typed errors. Everything below then routes each common task to the page that owns the details.

## Constructing a client

`ApiClient` is constructed with a single options object: `baseUrl` and `token` are required, `transport` and `timeoutMs` are optional (`src/client.ts`). If you omit `transport`, the client builds a `FetchTransport` (native `fetch`, no runtime dependencies) for you. Trailing slashes on `baseUrl` are stripped. A non-positive or non-finite `timeoutMs` makes the constructor throw a `KimaiConfigError` before any request is made.

Resource clients hang off the constructed client as read-only properties — `client.activities`, `client.customers`, `client.projects`, `client.timesheets`, `client.users`, `client.tags`, `client.teams`, `client.invoices`, `client.approvalBundle`, `client.config`, `client.system`, `client.export` and `client.actions`. A condensed version of `examples/quickstart.ts`, which falls back to placeholder values when the env vars are unset:

```ts
import { ApiClient, ApiError, NotFoundError } from 'node-kimai';

const client = new ApiClient({
  baseUrl: process.env.KIMAI_URL ?? 'https://kimai.example.com',
  token: process.env.KIMAI_TOKEN ?? 'your-api-token',
});

const alive = await client.system.ping();          // boolean health check
const version = await client.system.getVersion();  // Kimai version info
const activities = await client.activities.listAll();
const timesheets = await client.timesheets.listAll({ begin: today });
const me = await client.users.getMe();

try {
  await client.activities.get(999999);
} catch (err) {
  if (err instanceof NotFoundError) {
    console.log('Activity not found (expected)');
  } else if (err instanceof ApiError) {
    console.error('API error:', err.status, err.message);
  } else {
    throw err;
  }
}
```

Typed errors (`ApiError`, `NotFoundError`, …) and helper predicates are re-exported from the package root (`src/index.ts`). Constructor options, timeouts, transport injection and request behaviour are covered in [client and transport](architecture/client-and-transport.md); the error hierarchy in [errors](architecture/errors.md).

## What a request looks like

```mermaid
sequenceDiagram
    participant App as Your code
    participant AC as ApiClient
    participant RC as Resource client
    participant TR as HttpTransport
    participant K as Kimai API

    App->>AC: new ApiClient, options with baseUrl and token
    AC->>RC: construct resource clients
    App->>RC: activities.listAll()
    RC->>AC: get(path, options)
    Note over AC: path guard and signal composition
    AC->>TR: request with method, path, query and signal
    TR->>K: fetch with bearer token
    K-->>TR: JSON response
    TR-->>RC: parsed result or typed ApiError
    RC-->>App: domain object
```

The request path and its guards are detailed in [client and transport](architecture/client-and-transport.md).

## Where to go for what

| Task | Page |
| --- | --- |
| Change how requests are sent, timed out or authenticated | [client and transport](architecture/client-and-transport.md) |
| Add or change an endpoint wrapper | [resource clients](architecture/resource-clients.md) |
| Understand or catch failures | [errors](architecture/errors.md) |
| Look up what operations exist, their effects and metadata | [capability registry](architecture/capability-registry.md) |
| Call operations by id (dry-run, confirm) | [operations invoke](architecture/operations-invoke.md) |
| Expose the SDK as MCP tools | [MCP catalog and dispatch](architecture/mcp-catalog-and-dispatch.md) |
| Build, run verify gates, pack or publish | [build, verify and release](operations/build-verify-release.md) |

## Importing

The package has several subpath entry points; the authoritative list lives on [build, verify and release](operations/build-verify-release.md).
