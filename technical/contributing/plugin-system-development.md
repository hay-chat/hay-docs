---
layout: docs.njk
title: Plugin System
description: Internals of the plugin loader, worker runtime, and database entities
section: technical
navGroup: Contributing
navOrder: 3
---

# Plugin System Internals

> **How Hay Core discovers, loads, and runs plugins**

This document is for developers working on the plugin system infrastructure itself — the loader, the worker runtime, the database entities, and the hook dispatch. If you're building a plugin, see [Getting Started with Plugins](/docs/technical/plugins/getting-started/) instead.

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Plugin Discovery and Registration](#plugin-discovery-and-registration)
- [The Worker Runtime](#the-worker-runtime)
- [Instance Lifecycle Management](#instance-lifecycle-management)
- [Database Entities](#database-entities)
- [Lifecycle Hooks](#lifecycle-hooks)
- [Cron Scheduling](#cron-scheduling)
- [Webhook Routing and Channel Delivery](#webhook-routing-and-channel-delivery)
- [The Plugin API (Worker → Core)](#the-plugin-api-worker--core)
- [Dashboard-Facing tRPC Surface](#dashboard-facing-trpc-surface)
- [Known Gaps and Legacy Paths](#known-gaps-and-legacy-paths)

---

## Architecture Overview

The core model in one paragraph: a plugin is a directory under `plugins/core/<name>/` (or `plugins/custom/{organizationId}/<name>/`) whose `package.json` contains a `hay-plugin` block. The plugin ID **is** the npm package `name` (e.g. `hay-plugin-klaviyo`, `hay-channel-instagram-meta`). Plugins do **not** run inside the core process — for each `(organizationId, pluginId)` pair, core lazily spawns a separate Node.js HTTP worker via the SDK runner, talks to it over localhost HTTP, and kills it after 5 minutes of inactivity.

> **There is no `manifest.json`.** The plugin system was migrated to a TypeScript-first model where all metadata lives in `package.json` → `hay-plugin` and in the code itself (via `defineHayPlugin` from `@hay/plugin-sdk`). Nothing in core reads a `manifest.json` file. Older docs and comments that mention one are stale.

### Key services

| Service                 | File                                                 | Responsibility                                                                   |
| ----------------------- | ---------------------------------------------------- | -------------------------------------------------------------------------------- |
| Plugin Manager          | `server/services/plugin-manager.service.ts`          | Filesystem discovery, registry (DB + in-memory), build/install orchestration     |
| Plugin Runner           | `server/services/plugin-runner.service.ts`           | Spawning/stopping workers, env injection, worker JWT, metadata readiness         |
| Plugin Cron             | `server/services/plugin-cron.service.ts`             | Core-side scheduling of plugin-declared cron jobs                                |
| Webhook Router          | `server/services/webhook-router.service.ts`          | Shared-webhook fan-out for URLs that carry no org identifier                     |
| Channel Delivery        | `server/services/channel-delivery.service.ts`        | Outbound message delivery to channel plugins via `/deliver`                      |
| OAuth                   | `server/services/oauth.service.ts`                   | The entire OAuth dance (authorize, token exchange, refresh) on behalf of plugins |

The SDK itself lives at `packages/plugin-sdk/` — types under `packages/plugin-sdk/types/`, the worker runner under `packages/plugin-sdk/runner/`.

---

## Plugin Discovery and Registration

**File**: `server/services/plugin-manager.service.ts` (`PluginManagerService`)

### Initialization flow (`initialize()`)

1. `discoverPlugins()` — scan `plugins/core/` and every `plugins/custom/{organizationId}/` directory.
2. For each subdirectory, `registerPlugin(pluginPath, sourceType, organizationId)`:
   - Read `package.json`. **If there is no `hay-plugin` key, the directory is silently skipped** — this is the sole discovery criterion.
   - Plugin ID = `package.json.name`. Display name = `hay-plugin.displayName` or a Title-Cased version of the package name with the `hay-plugin-` prefix stripped (`parseDisplayName`).
   - Build a manifest from the `hay-plugin` block and persist it as the `manifest` jsonb column. The primary `type` comes from `hay-plugin.category`, plus extra types inferred from capabilities (`inferTypeFromCapabilities`: `mcp` → `mcp-connector`, `routes`/`messages` → `channel`, `sources` → `retriever`, `products` → `products`; if nothing matches, the inferred list defaults to `["mcp-connector"]`) and `documentImporter: true` → `document_importer`. The `hay-plugin.env` allow-list is stored on the manifest as `permissions.env`, and `capabilities` is mirrored into `permissions.api`.
   - Load i18n JSON files from the plugin's `i18n/` directory into `manifest.i18n`.
   - Calculate a checksum combining two SHA-256 hashes — one over the plugin's `.ts`/`.js` source files (excluding `node_modules` and `dist`) and one over the dependency fields in `package.json` — packed via `packPluginChecksum(sourceHash, depsHash)` for change detection.
   - Upsert into `plugin_registry` via `pluginRegistryRepository.upsertPlugin()` and the in-memory `registry` map.
3. `loadRegistryFromDatabase()` — merge DB rows into the in-memory map.
4. `validateExistingPlugins()` — plugins present in the DB but not found on disk are marked `status = "not_found"`.
5. `restorePluginsFromZip()` — custom/git plugins with a stored ZIP upload get re-extracted if their directory is missing.
6. `initializeAutoActivatedPlugins()` — legacy path for `autoActivate: true` plugins (document importers) that register a tRPC router at boot.

### The `hay-plugin` block

The fields core actually reads (interface `HayPluginBlock` in `plugin-manager.service.ts`):

```typescript
interface HayPluginBlock {
  displayName?: string;
  category?: PluginType;        // mcp-connector | channel | retriever | playbook | document_importer | system | products
  entry?: string;               // e.g. "./dist/index.js"
  capabilities?: string[];      // routes | mcp | auth | config | ui | messages | customers | sources | products | disputes | tickets | privacy | email | webchat | cron | state | credentials
  config?: ...;                 // config schema (usually declared in code instead)
  env?: string[];               // allow-list of host env vars the worker may inherit → manifest.permissions.env
  auth?: ...;
  channel?: string;             // channel plugins: the channel slug, e.g. "instagram"
  defaultEnabled?: boolean;     // auto-enable for all orgs on discovery
  oauthHosts?: string[];        // allowed OAuth redirect hosts
  rendering?: object;           // webchat rendering config (e.g. product cards)
  inactivity?: object;          // channel-specific inactivity timing overrides
  network?: object;             // network requirements (e.g. static IP)
  setup?: object;               // setup checklist hints (business types, group, handles)
  marketplaceCategory?: unknown; // marketplace filter category (validated against MARKETPLACE_CATEGORIES during registration)
  oauthProviderInstall?: boolean; // flag that the provider's app store can start installs
  credentials?: unknown;        // array declaring secrets core delivers on request (typed as CredentialDeclaration[] in HayPluginManifest)
  autoActivate?: boolean;       // legacy (document importers)
  trpcRouter?: string;          // legacy (document importers)
  documentImporter?: boolean;   // legacy (document importers)
}
```

Capabilities are declarative: they drive marketplace classification, type inference, and the scope of the worker's JWT. They are not hard-enforced against what the plugin actually implements.

The manifest stored in the registry is `RegistryManifest` — identical to `HayPluginManifest` (`server/types/plugin.types.ts`) except `capabilities` is the flat string array from `package.json`. Consumers branch on `Array.isArray(manifest.capabilities)`.

---

## The Worker Runtime

**File**: `server/services/plugin-runner.service.ts` (`PluginRunnerService`, singleton via `getPluginRunnerService()`)

There is no in-process plugin loading and no generic "process manager" service — the runner service is the single source of truth for worker processes, keyed by `"orgId:pluginId"` in an in-memory `Map<string, WorkerInfo>`.

### `startWorker(orgId, pluginId)`

1. Load the `PluginRegistry` row and the org's `PluginInstance` row; refuse to start if the instance doesn't exist or isn't `enabled`.
2. If `authMethod === "oauth"` and the stored token expires within 5 minutes, refresh it via `oauthService.refreshToken()` **before** spawning.
3. Allocate a port (`server/services/port-allocator.service.ts`) and resolve the org's config with `resolveConfigForWorker` (`server/lib/config-resolver.ts`), which merges DB config, `env:` fallbacks, and auth credentials. The config schema used for env fallbacks comes from the cached worker metadata (`plugin_registry.metadata.configSchema`).
4. Spawn the SDK runner as a child process:

   ```
   node packages/plugin-sdk/dist/runner/index.js \
     --plugin-path=<abs path> --org-id=<orgId> --port=<port> --mode=production
   ```

   (In development, if the compiled runner doesn't exist, it falls back to `npx tsx packages/plugin-sdk/runner/index.ts`.)

   **Isolation mode**: `pluginIsolationMode()` (`server/lib/plugin-isolation.ts`) supports three modes — `off` (child process, the default for development), `strict` (spawns in a separate plugin-host container with egress policy enforcement via `launchInPluginHost`; refuses custom/uploaded plugins when the host cannot fully sandbox them from each other), and `degraded` (spawns in the plugin-host container like strict, but runs custom/uploaded plugins even when the host cannot fully sandbox them). When not `off`, the worker runs in an isolated container rather than as a direct child process.

5. Environment injection (`buildSDKEnv`):
   - `HAY_ORG_ID`, `HAY_PLUGIN_ID`, `HAY_WORKER_PORT`
   - `HAY_ORG_SETTINGS` — JSON: `{ org: { id }, config: <resolved config>, authMethodId: <string|null> }`
   - `HAY_WORKER_SECRET` — shared secret for worker ↔ core authentication
   - `HAY_API_URL` + `HAY_API_TOKEN` — a JWT (`generatePluginJWT`) scoped to `{ organizationId, pluginId, scope: "plugin-api", capabilities }`, expiring in 24h, so the worker can call back into core
   - `HAY_PUBLIC_URL` — the public-facing base URL of the core server
   - `NODE_OPTIONS` — set to `--max-old-space-size=1024`
   - Secrets are **not** injected via environment. Workers pull credentials from core at startup using the `credentials.get` plugin API procedure.
   - Host env vars from the plugin's allow-list (`manifest.permissions.env`, i.e. `hay-plugin.env`) are resolved **server-side** by `resolveConfigForWorker` to populate config defaults — the resolved values appear inside `HAY_ORG_SETTINGS.config`, not as separate env vars in the worker process. The deny-pattern list (`SECRET`, `PASSWORD`, `TOKEN`, `/PRIVATE.?KEY/i`, `CREDENTIAL`, `API.?KEY`, `ACCESS.?KEY`, `SIGNING`, `^DB_`, `^DATABASE`, `^REDIS`, `^RABBITMQ`, `^AWS_`, `^OPENAI`, `^ANTHROPIC`, `^LLM_`, `^JWT`, `^SMTP`, `^GITHUB`, `^NPM`, `^PLUGIN_ENCRYPTION`, `^HAY_`, `^ENCRYPTION`, `^INTERNAL_API`, `^VAPID_PRIVATE`, `^STRIPE_SECRET_KEY$`, `^STRIPE_WEBHOOK_SECRET$`, `^RESEND_EVENTS_WEBHOOK_SECRET$`, `^RESEND_API_KEY$`, `^OTEL_`) blocks secret-looking names from resolution. Core plugins use a narrower deny list (`isCoreReservedEnv` only, no `SECRET_ENV_PATTERNS`) since they are trusted code; the core-reserved patterns additionally include `^JEV_`, `^S3_`, `^AUDIT_SINK`, `^POSTHOG`, `^CLAMAV`, and `^CHROME_`.
6. Wait for the worker's **`GET /metadata`** endpoint to respond (up to 20 attempts × 500ms) — not `/health`.
7. Update the `PluginInstance` row: `runtimeState = "ready"`, `running = true`, `processId`, health `"healthy"`. On failure: `runtimeState = "error"` + `lastError`.
8. Kick off MCP tool discovery in the background (`fetchAndStoreTools` in `server/services/plugin-tools.service.ts`, which caches the worker's `GET /mcp/list-tools` result).

### `stopWorker(orgId, pluginId)`

`POST /disable` on the worker (5s timeout, best-effort), then `SIGTERM`, then `SIGKILL` after 5 seconds if it hasn't exited. The port is released, the worker removed from the map, and the instance row updated (`runtimeState = "stopped"`, `running = false`); the process `exit` handler also updates state/health when a worker dies on its own.

### Worker HTTP surface

The SDK runner's HTTP server (`packages/plugin-sdk/runner/http-server.ts`) exposes exactly:

| Route                                        | Purpose                                                                                                                                                                                  |
| -------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `GET /health`                                | Liveness                                                                                                                                                                                 |
| `GET /metadata`                              | Descriptors registered in `onInitialize` (config schema, auth methods, routes, crons, UI pages, webhook routing) — core's readiness signal and metadata cache source                     |
| `POST /validate-auth`                        | Runs the plugin's `onValidateAuth` hook                                                                                                                                                  |
| `POST /on-connected`                         | Runs `onConnected` after OAuth tokens are stored                                                                                                                                         |
| `POST /config-update`                        | Runs `onConfigUpdate`                                                                                                                                                                    |
| `POST /disable`                              | Runs `onDisable`                                                                                                                                                                         |
| `POST /cron/:name`                           | Runs a registered cron handler                                                                                                                                                           |
| `POST /setup/status`                         | Returns the plugin's setup checklist status                                                                                                                                              |
| `POST /webchat/gate/:event`                  | Runs the plugin's webchat gate handler for the given event                                                                                                                               |
| `POST /mcp/call-tool`, `GET /mcp/list-tools` | MCP tool invocation / discovery                                                                                                                                                          |
| _(dynamic)_                                  | Any route the plugin declared via `register.route(method, path, handler)` — mounted verbatim on the Express app (this is how channel plugins expose `/webhook`, `/deliver`, `/escalate`) |

All dashboard/webhook traffic to a worker goes through the core proxy: `ALL /v1/plugins/:pluginId/*` (`server/routes/v1/plugins/proxy.ts`). The proxy resolves the organization **only** from the `organizationId` query param or the `x-organization-id` header (`extractorganizationId`) — both are validated as a UUID and checked against the DB before use. There is no subdomain-based resolution. A third path, resolving the org from an auth token (JWT) for authenticated webhook endpoints, is marked `// TODO` in the code and not implemented. Once resolved, the proxy starts the worker on demand, bumps its activity timestamp, strips credential-bearing headers (`authorization`, `cookie`, `proxy-authorization`, etc.), and forwards the request.

---

## Instance Lifecycle Management

**Files**: `server/services/plugin-manager.service.ts` (`getOrStartWorker`, `startPluginWorker`) and `server/services/plugin-runner.service.ts` (`PluginRunnerService`)

- `pluginManagerService.getOrStartWorker(organizationId, pluginId)` is the on-demand entry point (chat turns, tools, the plugin proxy, webhooks, product sync). Concurrent callers for the same org and plugin share one in-flight start (`startWorker`), so a burst of turns spawns one worker.
- **Activity**: every call bumps the worker's in-memory `lastActivity`.
- **Idle cleanup**: the `plugin-worker-cleanup` job runs every 5 minutes and stops workers idle for more than 5 minutes, so an idle worker lives 5-10 minutes.
- **Token-lifetime recycling**: workers are also recycled based on their API token lifetime — once idle after half the token lifetime (`MAX_WORKER_AGE_MS`, 12h) a soft recycle is triggered, and at `HARD_MAX_WORKER_AGE_MS` (20h) the worker is force-killed regardless of activity.
- **Pool limits**: each plugin's `plugin_registry.max_concurrent_instances` (default 10) caps concurrent workers across orgs. When the pool is full, the least recently active worker of that plugin is stopped first (`makeRoomInPool`).
- A worker start runs the plugin's `onStart` again (for Shopify, a catalog push), so cold starts are not free.

Implication for plugin behavior: **workers are ephemeral**. Anything a plugin needs long-lived (schedules, webhook subscriptions) must be delegated to core (`register.cron`, `register.webhookRouting`) rather than held in worker memory.

---

## Database Entities

All three entities live in `server/entities/` and follow the project's snake_case-in-DB / camelCase-in-TS convention (see `server/database/DATABASE_CONVENTIONS.md`). The field lists below reflect the entity classes — do not trust older docs showing raw SQL with `SERIAL` primary keys; IDs are UUIDs.

### `plugin_registry` (`plugin-registry.entity.ts`)

One row per discovered plugin (global, not per-org). Unique index on `pluginId`.

| Field                                                                                                  | Type                          | Notes                                                                                             |
| ------------------------------------------------------------------------------------------------------ | ----------------------------- | ------------------------------------------------------------------------------------------------- |
| `id`                                                                                                   | uuid PK                       |                                                                                                   |
| `pluginId`                                                                                             | varchar(255)                  | npm package name; unique                                                                          |
| `name`, `version`                                                                                      | varchar                       | display name / package version                                                                    |
| `pluginPath`                                                                                           | varchar(255)                  | relative to the `plugins/` root, e.g. `core/stripe`                                               |
| `manifest`                                                                                             | jsonb                         | the `RegistryManifest` built from `package.json`                                                  |
| `installed`, `built`                                                                                   | boolean                       | build/install state                                                                               |
| `lastInstallError`, `lastBuildError`                                                                   | text                          |                                                                                                   |
| `installedAt`, `builtAt`                                                                               | timestamptz                   |                                                                                                   |
| `checksum`                                                                                             | varchar(64)                   | SHA-256 for change detection                                                                      |
| `maxConcurrentInstances`                                                                               | integer, default 10           | worker pool cap                                                                                   |
| `metadata`, `metadataFetchedAt`, `metadataState`                                                       | jsonb / timestamptz / varchar | plugin-global cache of the worker's `/metadata` response; `metadataState` defaults to `"missing"` |
| `status`                                                                                               | varchar                       | `available` \| `not_found` \| `disabled` (`PluginStatus` enum)                                    |
| `sourceType`                                                                                           | varchar                       | `core` \| `custom` \| `git`                                                                       |
| `organizationId`                                                                                       | uuid, nullable                | set for custom plugins                                                                            |
| `zipFilePath`, `zipUploadId`, `uploadedById`, `uploadedAt`                                             |                               | custom-plugin upload provenance                                                                   |
| `gitConnectionId`, `gitRepoFullName`, `gitBranch`, `gitLastCommitSha`, `gitAvailableCommitSha`, `gitLastSyncAt`, `gitSyncError` |                               | git-sourced plugin fields; `gitAvailableCommitSha` is a newer branch commit found by the scheduled check, applied only by an admin sync |

### `plugin_instances` (`plugin-instance.entity.ts`)

One row per `(organizationId, pluginId)` — the org's enablement, config, auth, and runtime state. Unique index on `(organizationId, pluginId)`. Note `pluginId` here is a **uuid FK to `plugin_registry.id`**, not the string plugin ID.

| Field                                                                                 | Type                        | Notes                                                                                                                                 |
| ------------------------------------------------------------------------------------- | --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `pluginId`                                                                            | uuid FK → `plugin_registry` |                                                                                                                                       |
| `enabled`                                                                             | boolean                     |                                                                                                                                       |
| `config`                                                                              | jsonb                       | org config values                                                                                                                     |
| `authState`                                                                           | jsonb                       | `AuthState` — **all credential fields encrypted at rest** via `AuthStateEncryptedTransformer` (`server/lib/auth/utils/encryption.ts`) |
| `authValidatedAt`                                                                     | timestamptz                 |                                                                                                                                       |
| `authMethod`                                                                          | varchar                     | `api_key` \| `oauth`                                                                                                                  |
| `running`, `processId`, `lastStartedAt`, `lastStoppedAt`, `lastError`, `restartCount` |                             | worker process bookkeeping                                                                                                            |
| `lastHealthCheck`, `healthStatus`                                                     |                             | `healthy` \| `unhealthy` \| `unknown`                                                                                                 |
| `status`                                                                              | varchar                     | legacy field (`stopped`/`starting`/`running`/`stopping`/`error`), kept for backwards compatibility                                    |
| `runtimeState`                                                                        | varchar                     | the current state machine field (`PluginInstanceRuntimeState`)                                                                        |
| `lastActivityAt`                                                                      | timestamptz                 | idle-kill input                                                                                                                       |
| `channelHealth`                                                                       | jsonb, nullable             | channel health signals reported by the plugin (`ChannelHealth` interface)                                                             |
| `priority`                                                                            | integer                     |                                                                                                                                       |

### `plugin_webhook_routes` (`plugin-webhook-route.entity.ts`)

Plugin-agnostic index mapping `(pluginId, routingKey)` → `(organizationId, pluginInstanceId)`, with a unique index on the pair. Populated from the routing keys a plugin returns from its `onConnected` hook, or set at runtime via the `webhooks.setRoutingKeys` plugin API procedure; consumed by the webhook router to resolve which org a shared-webhook payload belongs to. Cascade-deleted with the plugin instance.

---

## Lifecycle Hooks

A plugin's entry module default-exports `defineHayPlugin(factory)`; the factory returns a `HayPluginDefinition` (`packages/plugin-sdk/types/plugin.ts` — the only required field is `name`). Core drives the hooks over the worker HTTP surface:

| Hook             | Triggered by                                                                       | Contract                                                                                                                                                                                          |
| ---------------- | ---------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `onInitialize`   | Runner boot, before the HTTP server starts                                         | Descriptor-only: `register.*` calls. No network, no org data.                                                                                                                                     |
| `onStart`        | Every worker start/restart for an org                                              | Read `ctx.config` / `ctx.auth`, gate on credentials, start MCP servers. Must not crash the worker.                                                                                                |
| `onConnected`    | Core `POST /on-connected` right after OAuth tokens are stored (`oauth.service.ts`) | May return `{ routingKeys }`, which core persists in `plugin_webhook_routes`. Throwing never fails the OAuth flow.                                                                                |
| `onValidateAuth` | Core `POST /validate-auth` when credentials change                                 | Return `true`/`false`; a thrown error is caught by the runner and treated as invalid. If absent, auth is assumed valid.                                                                           |
| `onConfigUpdate` | **Never (currently).**                                                             | The runner exposes `POST /config-update`, but core never calls it — `plugins.configure` saves the config and restarts the running worker instead, so config changes arrive via a fresh `onStart`. |
| `onDisable`      | Core `POST /disable` on disable/uninstall and before SIGTERM                       | Tear down resources. `ctx.reason` is `"disabled"` only on a real disable (core sends `{ reason: "disabled" }`); every restart or eviction is `"stopped"`, so keep provider-side webhooks then. |
| `onEnable`       | **Never.**                                                                         | Typed in the SDK (`types/plugin.ts`, marked "CORE-ONLY, not called by runner") — but nothing in core calls it either. Reserved for a future core-side path; do not build on it.                   |

The `register.*` API available in `onInitialize` (`packages/plugin-sdk/types/register.ts`): `register.config(schema)`, `register.auth.apiKey(...)` / `register.auth.oauth2(...)`, `register.route(method, path, handler)`, `register.ui.page(...)`, `register.cron(options)`, `register.webhookRouting(descriptor)`, `register.webchat(options)` (webchat gate handlers), `register.setup(options)` (setup checklist). Everything registered surfaces as data in `GET /metadata`, which core caches on `plugin_registry.metadata`.

**OAuth is entirely core-side.** `server/services/oauth.service.ts` runs authorization, token exchange, and refresh — including non-standard flows a plugin declares via `tokenExchange`/`tokenRefresh` descriptors (`packages/plugin-sdk/types/auth.ts`), executed declaratively by core (used by the Instagram plugin's `ig_exchange_token`/`ig_refresh_token`). Plugins never call OAuth endpoints themselves; the runner also refreshes expiring tokens before worker start (see [The Worker Runtime](#the-worker-runtime)).

---

## Cron Scheduling

**File**: `server/services/plugin-cron.service.ts`

Because workers are idle-killed, plugins must not self-schedule with `setInterval`/`node-cron`. Instead, `register.cron` declares the schedule as data, and core:

1. Reads cron descriptors from the plugin's cached `/metadata`.
2. Registers one platform-scheduler job per enabled org per declared cron, named `plugin-cron:<pluginId>:<orgId>:<cronName>` (via `schedulerService.registerJob`).
3. When a job fires: ensure the worker is running (waking it if needed), then `POST /cron/:name` so the handler executes in the worker.
4. If the handler called `ctx.auth.update(...)`, the updated credentials come back in the response and core persists them (encrypted) and restarts the worker.

Jobs are unregistered when the plugin is disabled for the org.

---

## Webhook Routing and Channel Delivery

### Inbound: shared-webhook fan-out

Some providers (e.g. Meta) deliver all events for all customers to **one** webhook URL that carries no org identifier. A plugin can declare a `WebhookRoutingDescriptor` via `register.webhookRouting` (`packages/plugin-sdk/types/webhook-routing.ts`) — pure data, no code: an HMAC-SHA256 signature spec (`header`, `format: "sha256-hmac"`, secret source), an optional GET verification-challenge spec, dot-path extraction rules (`routeKeyPath: { itemsPath, keyPath, nested? }` — `nested: { itemsPath, keyPath }` names a sub-array inside each item whose elements carry their own routing key, e.g. WhatsApp `changes[]` under `entry[]`), plus optional `deauthorization` (a signed-request callback for provider deauth/data-deletion served by core at `/deauthorize` and `/data-deletion`), `dedupe` (opt-in replay deduplication via header, body-path, or raw-body digest), and `ack` (`"immediate"` or `"after-forward"` — controls whether core answers the provider immediately or after forwarding to org workers).

The dispatch point is in the proxy (`server/routes/v1/plugins/proxy.ts`): a request to `.../webhook` with **no** org identifier, for a plugin that declared a routing descriptor, is diverted to `webhookRouterService.handle()` (`server/services/webhook-router.service.ts`), which:

1. Answers the provider's GET verification handshake if declared (echoes the challenge param after checking the verify token).
2. For POSTs, verifies the HMAC over the raw body bytes (`verifyHmacSha256` from `server/lib/hmac-signature.ts`).
3. Extracts a routing key per payload entry (`routeKeyPath`), resolves key → org via `plugin_webhook_routes`, and fans each entry out to the right org's worker `POST /webhook` (with credential-bearing headers stripped). With `nested`, each entry's sub-array is filtered per org first: sub-items route by their own key, keyless sub-items go to the entry owner, unknown nested keys are dropped, and each org gets a clone of the entry with only its sub-items.

Core never learns which provider it's routing for — all provider knowledge is in the plugin's declaration.

### Inbound: normal per-org webhooks and message ingestion

Webhooks that do identify the org go straight through the proxy to the worker's registered `/webhook` route. The plugin verifies/filters the event and then calls **back into core** with `messages.receive` (see next section). Inbound dedupe is core-side: if the plugin passes `metadata.mid`, core claims it atomically via Redis `SET ... NX EX` and drops duplicates (`server/routes/v1/plugin-api/trpc.ts`); channels that don't pass a `mid` get no dedupe.

### Outbound: channel delivery

**File**: `server/services/channel-delivery.service.ts`

Uses a durable RabbitMQ delivery queue (`channel.deliver`) via `ChannelDeliveryQueueService`. When a bot/human-agent or product-recommendation message is created, `ConversationEventsService` enqueues a delivery row in the `message_deliveries` table and publishes it to RabbitMQ. `ChannelDeliveryService` consumes from the queue:

- For outbound messages (BotAgent, HumanAgent, ProductRecommendation; web channel skipped unless a human is writing) → resolve the plugin by channel slug via `pluginManagerService.findPluginIdByChannel(organizationId, channel)` (matching `hay-plugin.channel`), ensure the org's worker is up, and `POST /deliver` with `{ to, content, messageId, messageType, conversationId, language, attachments, ... }`. The plugin returns `{ success, providerMessageId?, error? }`; on success core stores the provider message ID. Convention: non-retryable provider errors return **HTTP 200 with `success: false`** to avoid retry storms. Failed deliveries are retried with backoff; dead-lettered after exhaustion.
- Escalation → `pending-human` → `POST /escalate` on the worker (web channel skipped), also enqueued via `channelDeliveryQueueService.enqueueEscalation()`. This is best-effort: a 404 from plugins that don't implement `/escalate` is silently tolerated.

A sweep fallback runs periodically to catch any `message_deliveries` rows that were persisted but not published to RabbitMQ (e.g. during a broker outage).

See [Channel Architecture](/docs/technical/plugins/channel-architecture/) for the plugin-author view.

---

## The Plugin API (Worker → Core)

**File**: `server/routes/v1/plugin-api/trpc.ts`

Workers call back into core over tRPC-HTTP using the `HAY_API_URL`/`HAY_API_TOKEN` env vars. Every procedure is a `pluginProcedure` gated by the worker's JWT (org + plugin + capabilities; `server/trpc/middleware/plugin-auth.ts`). Current surface:

The surface is grouped by capability area (non-exhaustive — check `server/routes/v1/plugin-api/trpc.ts` for the full list):

- **messages**: `receive` (input `{ from, content, channel, metadata?, senderType?, externalConversationId?, conversationId?, title?, replyWindowExpiresAt?, holdForHuman?, attachments? }` — finds/creates the Customer and conversation, adds the message), `send`, `getByConversation`, `updateStatus`
- **media**: `upload`
- **conversations**: `updateStatusByExternalId`
- **customers**: `get`, `findByExternalId`, `upsert`
- **sources**: `register`
- **mcp**: `registerLocal`, `registerRemote`
- **products**: `upsertMany`, `delete`, `prune` (source is the authenticated plugin ID — a plugin can only touch its own products)
- **disputes**: `report`
- **state**: `get`, `set`, `delete` (persisted key/value store per plugin instance)
- **connection**: `revoke`
- **channel**: `reportHealth`
- **credentials**: `get` (pull secrets the manifest declares)
- **email**: `sendingDomain`, `receivedMessage`, `receivedAttachments`
- **webhooks**: `setRoutingKeys`
- **privacy**: `eraseCustomer`, `exportCustomer`

---

## Dashboard-Facing tRPC Surface

**Files**: `server/routes/v1/plugins/index.ts` (router), `server/routes/v1/plugins/plugins.handler.ts` (implementations), `server/routes/v1/plugins/setup-status.handler.ts` (setupStatus). All procedures are `authenticatedProcedure`.

- **Queries**: `plugins.getAll`, `plugins.get`, `plugins.getInstances`, `plugins.connectionStates`, `plugins.setupStatus`, `plugins.getUITemplate`, `plugins.getMCPTools`, `plugins.getMenuItems`, `plugins.testConnection`, `plugins.getPluginTranslations`, `plugins.getUiAssetUrls`, `plugins.oauth.isAvailable`, `plugins.oauth.status`
- **Mutations**: `plugins.enable`, `plugins.disable`, `plugins.restart`, `plugins.configure`, `plugins.refreshMCPTools`, `plugins.validateAuth`, `plugins.callUiRoute`, `plugins.oauth.initiate`, `plugins.oauth.revoke`, `plugins.oauth.completeWithCode`

There is **no** generic `plugins.invokeTool` mutation — MCP tool invocation happens inside the orchestrator via the worker's `POST /mcp/call-tool`.

**Transport dispatch**: the orchestrator doesn't call the worker directly — it goes through `MCPClientFactory.createClient(organizationId, pluginId)` (`server/services/mcp-client-factory.service.ts`), which picks one of two `MCPClient` implementations based on the plugin's manifest:

- `LocalHTTPMCPClient` (`server/services/local-http-mcp-client.service.ts`) — the default and only path any current plugin actually takes; this is the documented worker `POST /mcp/call-tool` / `GET /mcp/list-tools` HTTP surface above.
- `RemoteMCPClient` (`server/services/remote-mcp-client.service.ts`) — talks to an external MCP server directly over JSON-RPC 2.0 via HTTP with SSE-stream support, bypassing the worker entirely.

See [Known Gaps and Legacy Paths](#known-gaps-and-legacy-paths) for why the `RemoteMCPClient` branch is currently unreachable.

Non-tRPC HTTP: the catch-all worker proxy `ALL /v1/plugins/:pluginId/*` (`proxy.ts`), and plugin UI assets served at `/plugins/ui/:pluginName/:assetPath`.

---

## Known Gaps and Legacy Paths

Things a contributor should know exist (or don't) before building on them:

- **`onEnable` is dead code** — typed in the SDK but invoked by neither the runner nor core.
- **Document importers bypass the worker model.** Plugins with `autoActivate: true` + `trpcRouter` (e.g. `plugins/core/atlassian`) load a tRPC router in-process at boot via `server/services/plugin-router-registry.service.ts`, coupled to `@server/*` internals. This is the legacy special case, not the pattern to extend.
- **`onConfigUpdate` is also uncalled** — the runner exposes `POST /config-update`, but core applies config changes by restarting the worker (see the hooks table).
- **`PluginApiClient` is duplicated per channel plugin** (`plugins/core/instagram/src/plugin-api.ts`, and likewise in `chatwoot`, `email-channel`, `whatsapp`, `messenger`, `tiktok`, `telegram`, `twilio-sms`) instead of being an SDK export.
- **Webhook signature format** supports `sha256-hmac`, `sha256-hmac-base64`, `sha256-hmac-timestamped` (Stripe/TikTok `t=<unix>,<key>=<hex>` scheme), and `svix` (Standard Webhooks / Svix scheme) in `WebhookRoutingDescriptor`.
- **Pool eviction is LRU, not queued** — when a plugin's pool is full, `makeRoomInPool` stops the least recently active worker to free a slot. There is no queuing mechanism.
- The `plugin_instances.status` column is legacy; `runtimeState` is the field the runner actually maintains.
- **`MCPClientFactory`'s remote-MCP branch is effectively unreachable.** It selects `RemoteMCPClient` by checking `manifest.capabilities.mcp.connection.type === "remote"` — a shape from the old `manifest.json` model. The current package.json-driven registry manifest (`RegistryManifest`, built by `plugin-manager.service.ts`) never produces a `capabilities.mcp.connection` object, so this branch never fires and every plugin resolves to `LocalHTTPMCPClient`.

When contributing to any of the above: follow existing patterns in the neighboring services, keep the core plugin-agnostic (never hardcode plugin IDs — resolve behavior from the manifest/metadata), and remove legacy paths outright rather than layering compatibility shims (this codebase is in alpha; breaking changes are preferred over dead code).
