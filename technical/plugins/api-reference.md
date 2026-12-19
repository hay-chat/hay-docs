---
templateEngineOverride: md
layout: docs.njk
title: API Reference
description: Complete reference for the Hay plugin SDK and plugin API endpoints
section: technical
navGroup: Plugin Development
navOrder: 2
---

# Hay Plugin API Reference

> **The complete reference for the `@hay/plugin-sdk` surface, the plugin worker contract, and the plugin-related API endpoints**

Hay plugins are **code-first**: a plugin is an npm package whose `package.json` carries a `hay-plugin` block and whose entry module default-exports the result of `defineHayPlugin(...)`. There is **no `manifest.json`** — if you find docs or examples referencing one, they describe the old system and are stale.

## Table of Contents

- [Plugin Model](#plugin-model)
- [The `hay-plugin` Package Block](#the-hay-plugin-package-block)
- [defineHayPlugin and Lifecycle Hooks](#definehayplugin-and-lifecycle-hooks)
- [Hook Contexts](#hook-contexts)
- [The register API](#the-register-api)
  - [register.config](#registerconfig)
  - [register.auth](#registerauth)
  - [register.route](#registerroute)
  - [register.ui.page](#registeruipage)
  - [register.cron](#registercron)
  - [register.webhookRouting](#registerwebhookrouting)
  - [register.webchat](#registerwebchat)
- [Runtime APIs](#runtime-apis)
  - [ctx.config](#ctxconfig)
  - [ctx.auth](#ctxauth)
  - [ctx.mcp](#ctxmcp)
  - [Tool progress labels](#tool-progress-labels)
  - [Values core fills in](#values-core-fills-in)
  - [ctx.productSource](#ctxproductsource)
- [Worker HTTP Contract](#worker-http-contract)
- [Plugin → Core Callback API](#plugin--core-callback-api)
- [Channel Delivery Contract](#channel-delivery-contract)
- [Dashboard tRPC Endpoints](#dashboard-trpc-endpoints)
- [Internationalization (i18n)](#internationalization-i18n)
- [Migrating from the Old Manifest System](#migrating-from-the-old-manifest-system)

---

## Plugin Model

### Discovery

A directory under `plugins/core/<name>/` (or `plugins/custom/{orgId}/<name>/`) is recognized as a plugin **if and only if its `package.json` contains a `hay-plugin` key**. Discovery lives in `server/services/plugin-manager.service.ts` (`scanPluginDirectory` → `registerPlugin`); directories without the block are skipped.

- **Plugin ID** = the npm package `name` (e.g. `hay-plugin-klaviyo`, `hay-channel-instagram-meta`).
- **Entry point** = `hay-plugin.entry` (e.g. `./dist/index.js`), which must default-export `defineHayPlugin(factory)`.
- Packages must be **ESM** (`"type": "module"`) — the loader dynamically `import()`s them.
- The SDK is always referenced as `"@hay/plugin-sdk": "file:../../../packages/plugin-sdk"` (note the `packages/` segment).

### Execution: one worker per org per plugin

Plugins do **not** run inside the core process. For each `(organizationId, pluginId)` pair, core lazily spawns a separate HTTP worker process:

```
node packages/plugin-sdk/dist/runner/index.js --plugin-path=… --org-id=… --port=…
```

(`server/services/plugin-runner.service.ts`). Key facts about workers:

- **Non-secret org settings are injected as env JSON** (`HAY_ORG_SETTINGS`, a single blob containing `{ org, config, authMethodId }`) — never as raw provider env vars. Secrets declared in the manifest's `credentials` block are pulled at runtime by the credential store via `HAY_API_URL` / `HAY_API_TOKEN`, not injected as env. Read resolved values through `ctx.config` / `ctx.auth`.
- Each worker receives `HAY_API_URL` and a scoped JWT in `HAY_API_TOKEN` (generated with the plugin's declared capabilities) for calling back into core.
- Core waits for the worker's `GET /metadata` endpoint before considering it started.
- Workers are **idle-killed after 5 minutes** of inactivity (checked every 5 minutes, `server/services/plugin-runner.service.ts`). When the pool is full, the least recently active worker is evicted via `makeRoomInPool` in `server/services/plugin-runner.service.ts`. Never rely on the process staying alive — this is why crons are scheduled by core, not the worker.

### Canonical directory layout

```
plugins/core/<name>/
├── package.json          # name = plugin ID; "type": "module"; hay-plugin block
├── tsconfig.json         # ESM, strict, exclude ["node_modules", "dist", "mcp"]
├── thumbnail.svg         # plugin icon, served at /plugins/thumbnails/:pluginId (svg > png > jpg)
├── src/index.ts          # default export = defineHayPlugin(...)   [REQUIRED]
├── mcp/                  # local stdio MCP server (optional)
│   ├── index.js
│   └── package.json
├── components/           # Vue UI (capability "ui")
├── vite.config.ui.ts     # builds components → dist/ui.js (UMD, vue externalized)
├── i18n/                 # en.json (+ other locales)
└── dist/                 # build output (gitignored)
```

Build from the repo root with `npm --workspace=plugins/core/<name> run build`; `scripts/build-plugins.sh` batch-builds all plugins.

---

## The `hay-plugin` Package Block

The fields core actually reads from `package.json → "hay-plugin"` (interface `HayPluginBlock` in `server/services/plugin-manager.service.ts`):

| Field                 | Type       | Description                                                                                                                                                   |
| --------------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `entry`               | `string`   | Path to the compiled entry module (e.g. `"./dist/index.js"`)                                                                                                  |
| `displayName`         | `string`   | Human-readable name shown in the marketplace                                                                                                                  |
| `category`            | `string`   | One of `integration \| channel \| tool \| analytics \| products` (SDK `PluginCategory`); document importers are marked via `documentImporter`, not a category |
| `marketplaceCategory` | `string`   | Marketplace section: one of `channels \| commerce \| payments \| shipping \| crm \| knowledge \| booking \| security`. Plugins without one are listed under "Other"                  |
| `capabilities`        | `string[]` | Declared capabilities: `routes`, `mcp`, `auth`, `config`, `ui`, `messages`, `customers`, `sources`, `products`, `disputes`, `tickets`, `privacy`, `cron`, `email`, `webchat`, `state`, `credentials` |
| `env`                 | `string[]` | Allow-list of host env var names that config fields may fall back to via their `env:` property                                                                |
| `channel`             | `string`   | Channel plugins only: the channel slug (e.g. `"instagram"`); matched by `pluginManagerService.findPluginIdByChannel()` for outbound delivery                  |
| `defaultEnabled`      | `boolean`  | If `true`, the plugin is enabled for every org automatically on discovery (default `false`)                                                                    |
| `oauthHosts`          | `string[]` | Allowed OAuth redirect hosts (for providers that validate against a strict list)                                                                                |
| `rendering`           | `object`   | Widget rendering hints (e.g. product card layout preferences)                                                                                                  |
| `inactivity`          | `object`   | Channel-specific inactivity timing: `{ warningMinutes, closeMinutes }` — overrides the global default for conversations on this channel                        |
| `network`             | `object`   | Network constraints for the worker (e.g. allowed outbound hosts)                                                                                               |
| `oauthProviderInstall`| `boolean`  | If `true`, the provider's app store can start the install flow (the plugin's own callback URL is sent as `redirect_uri`)                                        |
| `credentials`         | `array`    | Array of `CredentialDeclaration` objects (`{ name, source: "config" \| "auth", capability, hosts?, allowEnv? }`). `name` is a config field key or `"auth"` for the connected-account credentials; `source` says whether the secret comes from config or auth state; `capability` gates which workers can pull it; `hosts` documents where the credential is sent; `allowEnv` controls whether the field's server-wide env fallback is accepted. The worker pulls values at runtime via the `credentials.get` plugin API procedure |
| `setup`               | `object`   | `HayPluginSetupHints`: declares setup checklist items, business types, group, and handles for guided onboarding                                                |
| `autoActivate`        | `boolean`  | Legacy (document importers)                                                                                                                                    |
| `trpcRouter`          | `string`   | Legacy (document importers): path to a tRPC router loaded in-process                                                                                          |
| `documentImporter`    | `boolean`  | Legacy: marks a document importer plugin                                                                                                                      |
| `config`              | `object`   | Legacy: manifest-style config schema, copied into the registry manifest's `configSchema` (new plugins use `register.config` instead)                          |
| `auth`                | `object`   | Legacy: manifest-style auth config, copied into the registry manifest (new plugins use `register.auth.*` instead)                                             |

Two more things feed the marketplace: the top-level `package.json` `homepage` (an `https` URL, shown as the plugin's setup guide link) and a `summary` string in each `i18n/<locale>.json` (one short sentence for the marketplace card; falls back to `description`).

Capabilities are **declarative**: they drive marketplace classification, plugin type inference, and the scope of the worker's callback JWT — they are not hard-enforced against your implementation.

### Example (channel plugin)

```json
{
  "name": "hay-channel-instagram-meta",
  "type": "module",
  "hay-plugin": {
    "entry": "./dist/index.js",
    "displayName": "Instagram",
    "category": "channel",
    "channel": "instagram",
    "capabilities": ["messages", "credentials"],
    "env": ["META_APP_ID", "META_APP_SECRET", "META_VERIFY_TOKEN"]
  }
}
```

### Example (integration plugin)

```json
{
  "name": "hay-plugin-klaviyo",
  "type": "module",
  "hay-plugin": {
    "entry": "./dist/index.js",
    "displayName": "Klaviyo",
    "category": "integration",
    "capabilities": ["mcp", "auth", "credentials"]
  }
}
```

---

## defineHayPlugin and Lifecycle Hooks

The only factory is `defineHayPlugin` from `@hay/plugin-sdk` (not `createPlugin` or `definePlugin`). It takes a `HayPluginFactory`:

```typescript
import { defineHayPlugin } from "@hay/plugin-sdk";

export default defineHayPlugin((globalCtx) => ({
  name: "My Plugin", // the ONLY required field

  onInitialize() {
    globalCtx.register.config({
      /* ... */
    });
    globalCtx.register.auth.apiKey({
      /* ... */
    });
  },

  async onStart(ctx) {
    const apiKey = ctx.config.getOptional<string>("apiKey");
    if (!apiKey) {
      ctx.logger.warn("Not configured yet — skipping startup");
      return;
    }
    await ctx.mcp.startLocalStdio({
      /* ... */
    });
  },
}));
```

`HayPluginDefinition` (`packages/plugin-sdk/types/plugin.ts`) — `name` is required, every hook is optional:

| Hook             | Signature                                                                                         | When it runs                                                                                                                                                                                                                      |
| ---------------- | ------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `onInitialize`   | `(ctx: HayGlobalContext) => void \| Promise<void>`                                                | Once per worker process, before the HTTP server starts. **Descriptor-only**: make `register.*` calls; no network requests, no org data.                                                                                           |
| `onStart`        | `(ctx: HayStartContext) => void \| Promise<void>`                                                 | Every org runtime start/restart (first config save, config/auth updates). Read config/auth, gate on missing credentials, start MCP servers. Must never crash the worker — log errors instead.                                     |
| `onConnected`    | `(ctx: HayConnectedContext, extras?: Record<string, unknown>) => OnConnectedResult \| Promise<OnConnectedResult>` | Called by core (`POST /on-connected`) right after OAuth tokens are stored. Return opaque **routing keys** that core persists for shared-webhook fan-out, an optional `account` (`{ label, avatarUrl }`) shown on the connection card, and optional `credentials` to persist alongside the OAuth tokens. Throwing never fails the OAuth flow — core logs a warning and continues. |
| `onValidateAuth` | `(ctx: HayAuthValidationContext) => boolean \| Promise<boolean>`                                  | When auth credentials are saved/updated (`POST /validate-auth`). Return `true` for valid, or throw an `Error` with a user-facing message. If not implemented, auth is assumed valid.                                              |
| `onConfigUpdate` | `(ctx: HayConfigUpdateContext) => void \| Promise<void>`                                          | After settings are saved (`POST /config-update`). Most plugins can omit this — the platform restarts registered MCP servers itself.                                                                                               |
| `onDisable`      | `(ctx: HayDisableContext) => void \| Promise<void>`                                               | On disable/uninstall, and on every other worker stop (restart, settings change, full worker pool, SIGTERM). Tear down pollers, sockets and clients; remove external subscriptions (a webhook registered at the provider) only when `ctx.reason === "disabled"`. |
| `onEnable`       | —                                                                                                 | **Typed but never called by the runner.** Reserved for future use by core. Do not rely on it.                                                                                                                                     |

---

## Hook Contexts

All context interfaces live in `packages/plugin-sdk/types/contexts.ts`.

| Context                                         | Fields                                                                                                                                                                                         |
| ----------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `HayGlobalContext` (onInitialize + factory arg) | `register: HayRegisterAPI`, `config: HayConfigDescriptorAPI` (field references only — `config.field(name)`), `logger: HayLogger`, `state?: HayPluginStateAPI` (persisted key/value store) |
| `HayStartContext` (onStart)                     | `org: HayOrg`, `config: HayConfigRuntimeAPI`, `auth: HayAuthRuntimeAPI`, `mcp: HayMcpRuntimeAPI`, `productSource?: HayProductSourceRuntimeAPI` (only with the `products` capability), `disputes?: HayDisputeSourceRuntimeAPI` (only with the `disputes` capability), `logger` |
| `HayConnectedContext` (onConnected)             | `org`, `config`, `auth` (fresh tokens), `logger`                                                                                                                                               |
| `HayAuthValidationContext` (onValidateAuth)     | `org`, `config`, `auth`, `logger`                                                                                                                                                              |
| `HayConfigUpdateContext` (onConfigUpdate)       | `org`, `config`, `logger`                                                                                                                                                                      |
| `HayDisableContext` (onDisable)                 | `org`, `reason` (`"disabled"` when the org disabled the plugin, `"stopped"` for any other stop), `logger`                                                                                    |
| `HayCronContext` (cron handlers)                | `org`, `config`, `auth: HayCronAuthAPI` (adds `update()`), `logger` — no `mcp`                                                                                                                 |

The key rule: **`onInitialize` is declarative** (register schemas and descriptors), **org runtime hooks are operational** (read resolved values, start things).

---

## The register API

Available as `ctx.register` inside `onInitialize` (types in `packages/plugin-sdk/types/register.ts`). Registered metadata is exposed via the worker's `/metadata` endpoint.

### register.config

```typescript
register.config(schema: Record<string, ConfigFieldDescriptor>): void
```

Defines configuration fields; the dashboard generates the settings form from this schema. `ConfigFieldDescriptor` (`packages/plugin-sdk/types/config.ts`):

| Property      | Type                                                | Description                                                                                 |
| ------------- | --------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| `type`        | `"string" \| "number" \| "boolean" \| "json"`       | Field type (required)                                                                       |
| `label`       | `string`                                            | UI label                                                                                    |
| `description` | `string`                                            | UI help text                                                                                |
| `placeholder` | `string`                                            | Input placeholder                                                                           |
| `required`    | `boolean`                                           | Show a configuration error if missing (default `false`)                                     |
| `encrypted`   | `boolean`                                           | Encrypt at rest, mask in UI and logs. **Mandatory for secrets.**                            |
| `default`     | `T`                                                 | Default value                                                                               |
| `env`         | `string`                                            | Host env var fallback. **Must be listed in `hay-plugin.env`** — validated at load time.     |
| `options`     | `Array<{ label: string; value: string \| number }>` | Renders a dropdown instead of free text                                                     |
| `showWhen`    | `ShowWhen`                                          | Declarative visibility: `{ field, equals? \| in? \| notEquals? }` referencing another field |
| `serverOnly`  | `boolean`                                           | Field is resolved only server-side, never delivered to the worker (default `false`)          |
| `advanced`    | `boolean`                                           | Show in the Advanced tab of the settings form (default `false`)                              |

```typescript
register.config({
  apiKey: {
    type: "string",
    label: "API Key",
    description: "Your Klaviyo private API key",
    required: true,
    encrypted: true,
  },
  maxRetries: { type: "number", label: "Max Retries", default: 3 },
});
```

Resolution order at runtime for `ctx.config.get(key)`: org-stored value → `process.env[env]` fallback (if allow-listed) → `default`.

### register.auth

The **platform runs the entire OAuth dance** — authorization, token exchange, storage, and automatic refresh. Plugins never touch OAuth endpoints themselves.

#### register.auth.apiKey

```typescript
register.auth.apiKey(options: ApiKeyAuthOptions): void

interface ApiKeyAuthOptions {
  id: string;          // auth method id (appears as AuthState.methodId)
  label: string;       // UI label
  configField: string; // name of the register.config field holding the key
}
```

#### register.auth.oauth2

```typescript
register.auth.oauth2(options: OAuth2AuthOptions): void
```

`OAuth2AuthOptions` (`packages/plugin-sdk/types/auth.ts`):

| Property              | Type                     | Description                                                                                                                                                                |
| --------------------- | ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`                  | `string`                 | Auth method id                                                                                                                                                             |
| `label`               | `string`                 | UI label                                                                                                                                                                   |
| `authorizationUrl`    | `string`                 | Provider authorize URL                                                                                                                                                     |
| `tokenUrl`            | `string`                 | Provider token URL                                                                                                                                                         |
| `scopes`              | `string[]`               | Requested scopes (optional)                                                                                                                                                |
| `clientId`            | `ConfigFieldReference`   | Created with `ctx.config.field("clientId")`                                                                                                                                |
| `clientSecret`        | `ConfigFieldReference`   | Created with `ctx.config.field("clientSecret")`                                                                                                                            |
| `authorizationParams` | `Record<string, string>` | Extra static authorize-URL params. Reserved params (`client_id`, `redirect_uri`, `response_type`, `state`, `scope`, etc.) cannot be overridden.                            |
| `scopeSeparator`      | `string`                 | Scope join delimiter; defaults to a space. Instagram needs `","`.                                                                                                          |
| `tokenExchange`       | `OAuthTokenOp`           | Declarative one-time token transform run by core right after the code exchange (e.g. Instagram `ig_exchange_token` short→long-lived swap). If it fails, the connect fails. |
| `tokenRefresh`        | `OAuthTokenOp`           | Declarative custom refresh strategy for providers without a standard `refresh_token` grant (e.g. Instagram `ig_refresh_token`)                                             |
| `connectFlow`         | `"redirect" \| "client"` | `"redirect"` (default) for a standard server-side redirect; `"client"` for providers that use a client-side code exchange (e.g. Meta Embedded Signup)                       |
| `tokenRequestFormat`  | `"form" \| "json"`       | Body encoding of the code exchange and the `refresh_token` grant; defaults to `"form"` (URL-encoded). `"json"` sends the same fields as JSON. |
| `codeGrantType` | `string` | `grant_type` sent when the authorization code is exchanged at `tokenUrl`; defaults to `"authorization_code"`. For providers whose code exchange takes another grant type (e.g. `"urn:ietf:params:oauth:grant-type:api-key"`, a code swapped for a permanent API key). The response must still carry `access_token`; without `expires_in` and `refresh_token` the credential is stored without an expiry and never refreshed. Refresh is not affected. |
| `clientIdParam`       | `string`                 | Name of the authorize-URL parameter carrying the client id; defaults to `"client_id"` (TikTok: `"client_key"`). Token requests always send `client_id`. |
| `redirectUriTrailingSlash` | `boolean`           | Send the redirect URI with a trailing slash (`…/oauth/callback/`), on the authorize URL and in the code exchange, for providers that require one. Defaults to `false`. |
| `codeParam`           | `string`                 | Name of the code-exchange field carrying the authorization code; defaults to `"code"` (TikTok: `"auth_code"`). |
| `tokenResponse`       | `{ dataPath, errorCodePath? }` | For providers that wrap the token response: tokens are read from the object at `dataPath`; a value other than `0` at `errorCodePath` fails the request even on HTTP 200. Applies to the exchange and the refresh. |
| `refreshTokenUrl`     | `string`                 | Endpoint of the `refresh_token` grant when it is not `tokenUrl`. Takes the same `{shop}` / `{client_id}` placeholders. |
| `tokenEndpointAuth`   | `"body" \| "basic" \| { type: "headers", idHeader, secretHeader }` | How the client credentials reach the token endpoint: `client_id` / `client_secret` body fields (default), an `Authorization: Basic` header, or two named headers (e.g. `X_CLIENT_ID` / `X_CLIENT_SECRET`). With `"basic"` and `"headers"` neither field is in the body. |
| `tokenRequestHeaders` | `Record<string, string>` | Extra static headers on the code exchange and the refresh. `Authorization`, `Content-Type`, `Content-Length`, `Accept`, `Host` and `Cookie` cannot be declared. |
| `tokenRequestEnvHeaders` | `Record<string, { env, prefix? }>` | Token-request headers whose value core reads from a server environment variable (e.g. an app-owner token: `{ Authorization: { env: "MY_PLUGIN_OWNER_TOKEN", prefix: "Bearer " } }`). The value never reaches the plugin. The variable must be in `hay-plugin.env` and the token host in `hay-plugin.oauthHosts`; otherwise, or when the variable is unset, the connect fails without calling the provider. `Authorization` is allowed here unless `tokenEndpointAuth` is `"basic"`. |
| `tokenHostFromCallbackParam` | `string`          | Name of a callback query parameter in which the provider names the accounts server that issued the code (Zoho: `"accounts-server"`). When present, the code exchange and every refresh go to that origin, on the path of `tokenUrl` / `refreshTokenUrl`. The value must be a bare `https://host` whose host is in `hay-plugin.oauthHosts`; anything else fails the connect. `tokenExchange` / `tokenRefresh` URLs are not changed. |

```typescript
interface OAuthTokenOp {
  url: string; // endpoint to GET
  grantType: string; // value for the grant_type query param
  tokenParam: string; // query-param name carrying the current access token
  includeClientSecret?: boolean; // append client_secret (needed by token exchange)
  includeClientId?: boolean;     // append client_id without reading it from env
}
```

Both token ops are executed server-side by core (`server/services/oauth.service.ts`) as a single GET request whose JSON response must include `access_token`.

```typescript
register.auth.oauth2({
  id: "oauth",
  label: "Connect with Instagram",
  authorizationUrl: "https://www.instagram.com/oauth/authorize",
  tokenUrl: "https://api.instagram.com/oauth/access_token",
  scopes: ["instagram_business_basic", "instagram_business_manage_messages"],
  scopeSeparator: ",",
  clientId: globalCtx.config.field("clientId"),
  clientSecret: globalCtx.config.field("clientSecret"),
  tokenExchange: {
    url: "https://graph.instagram.com/access_token",
    grantType: "ig_exchange_token",
    tokenParam: "access_token",
    includeClientSecret: true,
  },
  tokenRefresh: {
    url: "https://graph.instagram.com/refresh_access_token",
    grantType: "ig_refresh_token",
    tokenParam: "access_token",
  },
});
```

Scalar fields of the token response other than the standard ones (an account or store id) are kept in the stored credentials under the provider's name. An `expires_in` sent as a string of digits (`"3600"`) is read as a number.

A provider that departs from OAuth 2.0 in other ways declares each difference; every option defaults to the standard behaviour:

```typescript
register.auth.oauth2({
  id: "oauth",
  label: "Connect",
  authorizationUrl: "https://provider.example/authorize",
  tokenUrl: "https://accounts.provider.example/oauth/v2/token",
  clientIdParam: "client_key",
  redirectUriTrailingSlash: true,
  tokenRequestFormat: "json",
  codeParam: "auth_code",
  tokenResponse: { dataPath: "data", errorCodePath: "code" },
  refreshTokenUrl: "https://accounts.provider.example/oauth/v2/refresh_token/",
  tokenEndpointAuth: { type: "headers", idHeader: "X_CLIENT_ID", secretHeader: "X_CLIENT_SECRET" },
  tokenRequestEnvHeaders: { Authorization: { env: "MY_PLUGIN_OWNER_TOKEN", prefix: "Bearer " } },
  tokenHostFromCallbackParam: "accounts-server",
  clientId: ctx.config.field("clientId"),
  clientSecret: ctx.config.field("clientSecret"),
});
```

`tokenRequestEnvHeaders` and `tokenHostFromCallbackParam` only work against hosts the plugin's `package.json` lists in `hay-plugin.oauthHosts`. References: `plugins/core/tiktok/src/index.ts`, `plugins/core/zoho-crm/src/index.ts`.

### register.route

```typescript
register.route(method: HttpMethod, path: string, handler: RouteHandler): void
register.route(method: HttpMethod, path: string, options: RouteOptions, handler: RouteHandler): void

type HttpMethod = "GET" | "POST" | "PUT" | "PATCH" | "DELETE";
type RouteHandler = (req, res) => void | Promise<void>; // Express-compatible
interface RouteOptions { public?: boolean } // public: true exposes the route on the unauthenticated public plugin URL
```

Routes are mounted on the plugin's worker HTTP server. Common uses: provider webhooks (`POST /webhook`), outbound delivery (`POST /deliver`), escalation (`POST /escalate`), callbacks. External traffic reaches them through the core proxy (`ALL /v1/plugins/:pluginId/*`), which strips credential-bearing headers before forwarding.

```typescript
register.route("POST", "/webhook", async (req, res) => {
  // verify signature, filter events, then call back into core
  res.status(200).json({ received: true });
});
```

### register.ui.page

```typescript
register.ui.page(page: PluginPage): void
```

`PluginPage` (`packages/plugin-sdk/types/ui.ts`):

| Property        | Type                                                    | Description                                                                                                                   |
| --------------- | ------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `id`            | `string`                                                | Unique within the plugin                                                                                                      |
| `title`         | `string`                                                | Display title                                                                                                                 |
| `component`     | `string`                                                | Path relative to plugin root (e.g. `"./components/settings/AfterSettings.vue"`); the export name is derived from the filename |
| `slot`          | `"standalone" \| "after-settings" \| "before-settings"` | Where to render (default `"standalone"` — standalone routes are a future enhancement)                                         |
| `icon`          | `string`                                                | Optional icon identifier                                                                                                      |
| `requiresSetup` | `boolean`                                               | Only show after configuration is complete                                                                                     |

UI components are built by Vite (`vite.config.ui.ts`) into a UMD bundle at `dist/ui.js` with Vue externalized; the dashboard resolves components by export name and serves assets from `/plugins/ui/:pluginName/:assetPath`.

### register.cron

```typescript
register.cron(options: CronJobOptions): void
```

`CronJobOptions` (`packages/plugin-sdk/types/cron.ts`):

| Property      | Type                                                          | Description                                        |
| ------------- | ------------------------------------------------------------- | -------------------------------------------------- |
| `name`        | `string`                                                      | Unique within the plugin; must match `[a-z0-9_-]+` |
| `schedule`    | `string`                                                      | 5-field cron expression                            |
| `handler`     | `(ctx: HayCronContext) => void \| Promise<void>`              | Invoked when the job fires                         |
| `retryPolicy` | `{ maxRetries?: number; backoff?: "fixed" \| "exponential" }` | Optional; `backoff` is advisory                    |

**Crons are scheduled by core, not the worker** (workers are idle-killed). `server/services/plugin-cron.service.ts` registers one platform-scheduler job per enabled org per declared cron (job id `plugin-cron:<pluginId>:<orgId>:<name>`), wakes the worker when it fires, and invokes `POST /cron/:name`. Never use `setInterval` or `node-cron` inside a plugin.

Cron handlers get an extended auth API to persist refreshed credentials:

```typescript
register.cron({
  name: "refresh_token",
  schedule: "0 */20 * * *",
  handler: async (ctx) => {
    const fresh = await refreshSomehow(ctx.auth.get());
    // Buffered, returned to core, persisted encrypted; worker restarted.
    ctx.auth.update({
      accessToken: fresh.accessToken,
      expiresAt: fresh.expiresAt,
    });
  },
  retryPolicy: { maxRetries: 3, backoff: "exponential" },
});
```

### register.setup

```typescript
register.setup(options: SetupOptions): void
```

Declares a setup checklist for guided onboarding. The plugin's worker reports its setup status via `POST /setup/status`, and the dashboard shows progress on the plugin's settings page. Used by plugins that require multi-step configuration beyond a single settings form.

### register.webhookRouting

```typescript
register.webhookRouting(descriptor: WebhookRoutingDescriptor): void
```

For providers that deliver **every org's events to a single shared webhook URL with no org identifier** (e.g. Meta apps). The plugin declares — as plain data, no code execution — how core should verify, answer the handshake, and route. Core executes the strategy blindly (`server/services/webhook-router.service.ts`) and fans events out to the right per-org workers' `POST /webhook`.

`WebhookRoutingDescriptor` (`packages/plugin-sdk/types/webhook-routing.ts`):

| Field                   | Description                                                                                                                                                                                                                                                                              |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `signature`             | `{ header, format, secretEnv, signatureKey? }` — core verifies the signature over the exact raw request bytes with the secret from `process.env[secretEnv]` (must be in the `hay-plugin.env` allow-list); timing-safe compare. `format` is one of: `"sha256-hmac"` (hex digest, `sha256=` prefix stripped), `"sha256-hmac-base64"` (base64 digest), `"svix"` (Standard Webhooks / Svix verification scheme), or `"sha256-hmac-timestamped"` (the header carries `t=<unix seconds>,<signatureKey>=<hex>`, the signature being the HMAC-SHA256 of `{t}.{raw body}`; `signatureKey` defaults to `"v1"` as Stripe uses, TikTok uses `"s"`; a missing or non-integer `t`, or one more than five minutes from now, is rejected). |
| `verificationChallenge` | Optional GET handshake: `{ modeParam, verifyTokenParam, challengeParam, verifyTokenEnv? \| verifyTokenConfigField? }` — core echoes the challenge when mode is `subscribe` and the token matches.                                                                                        |
| `routeKeyPath`          | `{ itemsPath, keyPath, nested?, keyTransform? }` — dot-paths (no eval, no DSL) to the events array and the per-event routing key. `"."` as `itemsPath` means the body itself is the single event; `"."` as `keyPath` means the item itself is the key. Optional `keyTransform: "email-address"` normalizes extracted keys. Optional `nested: { itemsPath, keyPath }` names a sub-array inside each item whose elements carry their own routing key (see below). |
| `deauthorization`       | Optional `WebhookDeauthorizationDescriptor` — declares how a provider signals that a user revoked access (event type and field paths), so core can auto-revoke the connection.                                                                                                            |
| `dedupe`                | Optional `WebhookDedupeDescriptor` — declares how to extract a provider message id for inbound deduplication at the webhook-router level.                                                                                                                                                  |
| `ack`                   | Optional, `"immediate"` (default) or `"after-forward"`. By default core answers the provider 200 as soon as the delivery is verified and routed, then forwards it; a worker that fails afterwards loses the event unless the provider re-sends by itself. With `"after-forward"` core forwards first and answers 200 only when every routed org's worker accepted the delivery; if one fails or times out it answers 503 with `Retry-After` and releases the dedupe claim of the failed orgs so the provider's retry is accepted. Use it for providers that retry a non-2xx answer; keep `/webhook` fast, answer non-2xx when the event could not be taken, and declare `dedupe` when one delivery can reach several orgs. |

Routing keys are matched against the keys persisted from `onConnected` to resolve the target org.

**Nested routing** (`routeKeyPath.nested`): some providers batch several accounts' events under one item — WhatsApp puts phone-number-level `changes[]` under a WABA-level `entry[]`. Declaring `nested: { itemsPath: "changes", keyPath: "value.metadata.phone_number_id" }` makes core split each item by sub-item owner:

- a sub-item whose nested key resolves to an org goes to that org;
- a sub-item whose nested key is **unknown** is dropped — it never falls back to the item-level owner;
- a sub-item with **no** nested key (account-level events such as `account_update`) goes to the item-level (`keyPath`) owner;
- each org receives one clone of the item containing only its own sub-items; an item with no sub-items for any org is not sent.

Items whose sub-array is missing or not an array are routed whole by the item-level key, exactly as without `nested`.

```typescript
register.webhookRouting({
  signature: {
    header: "x-hub-signature-256",
    format: "sha256-hmac",
    secretEnv: "META_APP_SECRET",
  },
  verificationChallenge: {
    modeParam: "hub.mode",
    verifyTokenParam: "hub.verify_token",
    challengeParam: "hub.challenge",
    verifyTokenEnv: "META_VERIFY_TOKEN",
  },
  routeKeyPath: { itemsPath: "entry", keyPath: "id" },
});

// Nested form (WhatsApp): route each change by its phone number, falling
// back to the WABA owner for changes that carry no phone_number_id.
register.webhookRouting({
  // ...signature / verificationChallenge as above
  routeKeyPath: {
    itemsPath: "entry",
    keyPath: "id",
    nested: { itemsPath: "changes", keyPath: "value.metadata.phone_number_id" },
  },
});

// Single-event bodies with a timestamped signature, acknowledged only once the
// worker has the event (TikTok).
register.webhookRouting({
  signature: {
    header: "tiktok-signature",
    format: "sha256-hmac-timestamped",
    signatureKey: "s",
    secretEnv: "TIKTOK_CLIENT_SECRET",
  },
  routeKeyPath: { itemsPath: ".", keyPath: "user_openid" },
  dedupe: { source: "raw-body", windowSeconds: 86400 },
  ack: "after-forward",
});
```

### register.webchat

`RegisterWebchatAPI` (`packages/plugin-sdk/types/webchat.ts`) — for plugins that declare the `webchat` capability. A plugin extends the webchat widget with **data, never code**: it declares a contribution of a fixed, versioned type, Core validates the props against the schema it owns for that type, and the widget acts on it with its own built-in code. Props are literals or `config.field("name")` references.

| Type          | What it does                                                                                   |
| ------------- | ---------------------------------------------------------------------------------------------- |
| `challenge@1` | A bot check shown before a conversation starts (see `plugins/core/turnstile`).                 |
| `cart@1`      | Tells the widget how to add a product to the cart of the store it is embedded on (see below). |

#### `cart@1`: add to cart from the chat

A store plugin describes its platform's cart requests. The widget sends them from the shopper's browser, to the page's own origin only, in two cases: the shopper clicks **Add to cart** on a product card, or the AI calls the core tools `add_to_cart` / `go_to_checkout`.

```typescript
register.webchat.contribution({
  id: "cart",
  type: "cart@1",
  props: {
    enabled: config.field("cartActions"), // the org's switch, usually a boolean defaulting to true
    addPath: "/cart/add",
    addBody: '{"id":{{cartItemId}},"quantity":{{quantity}}}',
    checkoutPath: "/checkout",
  },
});
```

| Prop                                                      | Required | Notes                                                                                                                                                                             |
| --------------------------------------------------------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `enabled`                                                 | no       | Default `true`. `false` withdraws the contribution.                                                                                                                               |
| `addPath`                                                 | yes      | Path the widget POSTs to. One leading slash: it can only name the page's own origin.                                                                                              |
| `addBody`                                                 | yes      | The JSON body as text. The widget fills `{{cartItemId}}`, `{{quantity}}` and `{{conversationId}}`; quote a placeholder where the store expects a string. Must be JSON once filled. |
| `checkoutPath`                                            | yes      | Where the card's **Checkout** link and `go_to_checkout` take the shopper.                                                                                                         |
| `tokenPath`, `tokenResponseHeader`, `tokenRequestHeader` | no       | For stores that want a token on cart writes: the widget GETs `tokenPath`, reads the response header and sends it back as the request header. Set all three or none.               |
| `afterAddEvents`                                          | no       | JSON array as text of DOM events fired after a successful add so the theme refreshes its cart: `[{ "name": "…", "target": "body" \| "window", "detail": { … } }]`, at most 8.      |
| `rootPathGlobal`                                          | no       | Dotted name of a page global holding the storefront's root path (a locale folder such as `/en-ca/`), put in front of the cart paths.                                              |

#### `register.webchat.gate`

```typescript
register.webchat.gate(event: WebchatGateEvent, handler: GateHandler, options?: GateOptions): void

type WebchatGateEvent = "conversation.create" | "message.send";

interface WebchatGateResult {
  decision: "allow" | "deny" | "flag";
  reason?: string;
}
```

A synchronous server-side check that runs before certain webchat events. The handler receives the event payload and returns a `WebchatGateResult` with a `decision` (`"allow"`, `"deny"`, or `"flag"`) and an optional `reason`. Core calls the worker's `POST /webchat/gate/:event` endpoint. Used by bot-protection plugins like Turnstile to block spam before a conversation is created.

A product is offered for adding when all of these hold:

- its catalog `source` is the contributing plugin,
- the page the widget is on belongs to the same site as the product's `sourceUrl`,
- the variant carries a `cartItemId` (see [ctx.productSource](#ctxproductsource)).

The widget always fires `hay:cart-updated` on `document.body` after a successful add, so a theme can refresh its cart with one listener. If the store refuses the request, the card falls back to the variant's `buyUrl`.

---

## Runtime APIs

Available on org runtime hook contexts (never in `onInitialize`).

### ctx.config

`HayConfigRuntimeAPI` (`packages/plugin-sdk/types/config.ts`):

```typescript
config.get<T = any>(key: string): T                       // throws/errors if required + missing
config.getOptional<T = any>(key: string): T | undefined   // undefined if not configured
config.keys(): string[]                                   // all registered field names
config.toEnv(mapping: Record<string, string>): Record<string, string>
// toEnv maps config values to env-var names for child processes;
// undefined/null values are omitted.
```

### ctx.auth

`HayAuthRuntimeAPI` (`packages/plugin-sdk/types/auth.ts`):

```typescript
auth.get(): AuthState | null

interface AuthState {
  methodId: string;                      // the id used in register.auth.*
  credentials: Record<string, unknown>;
  // API key:  { apiKey: string }
  // OAuth2:   { accessToken: string, refreshToken?: string, expiresAt?: number }
}
```

Cron handlers additionally get `auth.update(credentials, methodId?)` (see [register.cron](#registercron)).

### ctx.mcp

`HayMcpRuntimeAPI` (`packages/plugin-sdk/types/mcp.ts`) — three ways to expose MCP tools. The platform restarts registered MCP servers on config change, stops them on disable, and caches tool lists via the worker's `GET /mcp/list-tools`.

```typescript
// 1. Local stdio child process — the most common pattern.
//    cwd is relative to the plugin directory; pass credentials via env.
await ctx.mcp.startLocalStdio({
  id: "klaviyo-mcp",
  command: "node",
  args: ["index.js"],
  cwd: "./mcp",
  env: { KLAVIYO_API_KEY: ctx.config.get("apiKey") },
});
// OAuth access tokens expire while the worker runs: pass a function instead. The SDK
// reads it before every call and restarts the child when the result changed.
//   env: () => ({ MY_ACCESS_TOKEN: String(ctx.auth.get()?.credentials.accessToken ?? "") }),
// Keep it synchronous and cheap, and return the same values while nothing changed.

// 2. Provider-hosted (remote) MCP server.
await ctx.mcp.startExternal({
  id: "stripe-mcp",
  url: "https://mcp.stripe.com",
  authHeaders: { Authorization: `Bearer ${apiKey}` },
  // OAuth: authHeaders: () => ({ Authorization: `Bearer ${ctx.auth.get()?.credentials.accessToken}` }),
  // is read before every call, so the refreshed token is sent.
});

// 3. In-process MCP server (advanced).
await ctx.mcp.startLocal("my-mcp", (mcpCtx) => new MyMcpServer(mcpCtx));
```

> **Known framework gap:** nothing runs `npm install` inside `mcp/` at build time (and `node_modules` is gitignored repo-wide). Plugins with a local stdio MCP server must either ensure `mcp/node_modules` exists on the host (run `npm install` inside `mcp/` manually, as `plugins/core/klaviyo` requires) or use only Node built-ins.

### Tool progress labels

While the AI runs a tool in a webchat conversation, the widget replaces its typing dots with a progress line, then keeps a short "done" line above the answer. A tool definition can name both. They are optional, under 80 characters (longer text is cut), written for the shopper, in sentence case:

| Field       | Shown                       | Example                 |
| ----------- | --------------------------- | ----------------------- |
| `label`     | while the tool runs         | `Looking up your order` |
| `doneLabel` | once it finished (with a ✓) | `Checked your order`    |

Without them the widget says "Working on it…" and "Done". Tools listed as plain objects (an in-process server's `listTools()`) set `label` / `doneLabel` on the tool. MCP SDK servers only send standard fields in `tools/list`, so they set the same in the tool's `_meta` under `chat.hay/label` and `chat.hay/doneLabel` (types `ToolActivityLabels` / `ToolActivityLabelsMeta` in `@hay/plugin-sdk/types`):

```js
server.registerTool(
  "store_get_order",
  {
    description: "…",
    inputSchema: shape,
    _meta: {
      "chat.hay/label": "Looking up your order",
      "chat.hay/doneLabel": "Checked your order",
    },
  },
  handler,
);
```

A remote server started with `startExternal` shows labels only if it sends these `_meta` keys itself. Core reads the labels from its tool cache (`server/services/plugin-tools.service.ts`, refreshed when the worker starts), so a change shows after the plugin restarts. The widget receives them in the `agent_activity` socket frame (see the [Webchat Embed Reference](/docs/technical/webchat-embed/#live-updates-in-the-widget)). Page tools registered by the merchant's website keep their own overlay.

These labels are not the `tools.<name>.label` in the plugin's [i18n bundle](#internationalization-i18n), which is the tool's display name in the dashboard.

### Values core fills in

Three keywords on a tool's input property make core fill it when the tool runs. The AI is not shown the property, and any value it sends for it is dropped.

| Keyword                             | Value                                                                                    |
| ----------------------------------- | ---------------------------------------------------------------------------------------- |
| `"x-hay-secret": "<name>"`          | A secret the customer's server set with `addSecrets`                                     |
| `"x-hay-private-context": "<name>"` | The same, or else what the page sent with `addPrivateContext`. Your API must validate it |
| `"x-hay-attachments": true`         | The files the customer sent in the chat                                                  |

The first two are described in the [Context API](/docs/technical/context-api/#using-context-in-your-playbooks-and-mcp-tools).

#### Files the customer sent (`x-hay-attachments`)

A tool that creates a bug report or a ticket can receive what the customer attached in
the chat, such as a screenshot. Mark one input property with `"x-hay-attachments": true`
and core fills it when the tool runs:

```json
{
  "type": "object",
  "required": ["title"],
  "properties": {
    "title": { "type": "string" },
    "screenshots": { "type": "array", "x-hay-attachments": true }
  }
}
```

With a Zod 4 schema in an MCP SDK server, add the keyword with `.meta`:
`screenshots: z.array(z.any()).optional().meta({ "x-hay-attachments": true })`.

The value is an array (empty when the customer sent nothing), newest file first, at most 5:

```json
[
  {
    "id": "…",
    "name": "screen.png",
    "type": "image/png",
    "size": 48213,
    "url": "https://…/v1/media/<id>?expires=…&sig=…"
  }
]
```

- Only files the **customer** sent in this conversation, stored in Hay. Images withheld
  for privacy (ID documents, payment cards), files whose analysis or virus scan has not
  finished, and anything from another conversation never appear. `type` is an image type
  or `application/pdf`: filter on it if you only want images.
- Core always sets the property; whatever the AI sends for it is discarded. The AI is
  not shown the property (it is removed from the schema, `required` included) and its
  description says the customer's files are attached automatically, so a marked property
  may be `required` and the AI never has to fill it. Say in the tool description what
  the files are used for.
- `url` is a bearer link: anyone holding it can open the file until it expires in **one
  hour**. Do not log it, store it, or return it in the tool result (core strips signatures
  from results anyway). To keep a file, download it during the call and upload it to the
  customer's system; do not store the link. An approved action that runs later gets fresh links.
- Reaching the link: if you pass `url` to the customer's API and it fetches the file,
  nothing else is needed. If your worker downloads it, an isolated worker has no route to
  Hay's public address: fetch it through `HAY_API_URL` instead, keeping the path and
  query (`${HAY_API_URL}/v1/media/<id>?expires=…&sig=…`; `attachmentSource` in
  `plugins/core/email-channel/src/deliver.ts` does this). The download is allowed only for
  that exact signed form. Your own host must be in `hay-plugin.network.egress` as usual.

### ctx.productSource

`HayProductSourceRuntimeAPI` (`packages/plugin-sdk/types/products.ts`) — present on `HayStartContext` only when the plugin declares the `products` capability. Lets an e-commerce plugin sync its catalog into Hay's canonical product store (the SDK-level wrapper over the `products.upsertMany` / `products.delete` callback procedures):

```typescript
productSource.upsert(products: CanonicalProduct[]): Promise<{ upserted: number; errors: number }>
productSource.delete(externalId: string): Promise<{ removed: boolean }>
productSource.prune(keepExternalIds: string[]): Promise<{ removed: number }>
```

`prune` is for catalog reconciliation after a full sync: pass the ids of every product still in the upstream catalog and core removes the rest.

`CanonicalProduct` (same file) is the canonical catalog shape: `externalId`, `handle`, `title`, `variants: CanonicalVariant[]` (required), plus optional `descriptionHtml`, `descriptionShortHtml` (raw HTML; core converts to sanitized markdown), `vendor`, `productType`, `status: "active" | "draft" | "archived"`, `tags`, `categories`, `options`, `images`, `currency`, `sourceUrl`, `attributes`. Variants carry `externalId`, `title`, and optional `sku`, `price`, `compareAtPrice`, `inventoryQuantity`, `availability: "in_stock" | "out_of_stock" | "backorder"`, etc. Two optional variant fields let shoppers buy from the chat: `buyUrl`, a link that puts the variant in the cart or opens checkout with it (shown as a **Buy** button on product cards and as a link on text channels), and `cartItemId`, the id the store's own cart takes for the variant, used by the plugin's [`cart@1` contribution](#cart1-add-to-cart-from-the-chat). Upserts are idempotent on `(source, externalId)`; core stamps `source` from the authenticated plugin id. See `plugins/core/shopify` for a full sync implementation (initial sync via cron + webhook-driven updates).

---

## Worker HTTP Contract

Endpoints the SDK runner mounts on every worker (`packages/plugin-sdk/runner/http-server.ts`) — core calls these; plugins do not implement them directly:

| Endpoint              | Purpose                                                                                                   |
| --------------------- | --------------------------------------------------------------------------------------------------------- |
| `GET /health`         | Liveness check                                                                                            |
| `GET /metadata`       | Registered config schema, auth methods, routes, UI pages, cron descriptors; core waits on this at startup |
| `POST /validate-auth` | Invokes `onValidateAuth`                                                                                  |
| `POST /on-connected`  | Invokes `onConnected` after OAuth tokens are stored                                                       |
| `POST /config-update` | Invokes `onConfigUpdate`                                                                                  |
| `POST /disable`       | Invokes `onDisable`                                                                                       |
| `POST /cron/:name`    | Invokes the named cron handler                                                                            |
| `POST /mcp/call-tool` | Executes an MCP tool                                                                                      |
| `GET /mcp/list-tools` | Lists MCP tools (cached by core)                                                                          |
| `POST /setup/status`  | Reports setup checklist progress (plugins with `register.setup`)                                           |
| `POST /webchat/gate/:event` | Synchronous server-side webchat gate check (plugins with `register.webchat.gate`)                    |
| _(plugin routes)_     | Anything registered via `register.route` (e.g. `/webhook`, `/deliver`, `/escalate`)                       |

External traffic reaches worker routes only through the core proxy: `ALL /v1/plugins/:pluginId/*` (`server/routes/v1/plugins/proxy.ts`). The org is resolved from the `organizationId` query param or the `x-organization-id` header (both UUID-validated against the DB) — auth-token-based org resolution is a TODO, not yet implemented — or, for a `POST /webhook` with no org identifier and a declared `webhookRouting` descriptor, the request is diverted to the shared webhook router.

---

## Plugin → Core Callback API

Workers call back into core using the injected `HAY_API_URL` + `HAY_API_TOKEN` (tRPC over HTTP). Procedures live in `server/routes/v1/plugin-api/trpc.ts` and are **capability-gated** by the worker's JWT (a plugin without the `messages` capability cannot call `messages.receive`).

| Procedure                                  | Capability  | Input (key fields)                                                                                                                                                                                                                                                                      |
| ------------------------------------------ | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `messages.receive`                         | `messages`  | `{ from, content, channel, metadata?, senderType?: "customer" \| "human_agent", externalConversationId? }` — finds/creates the customer (keyed on `external_id` per channel) and conversation, adds the message. `senderType: "human_agent"` flips the conversation to human-took-over. |
| `messages.send`                            | `messages`  | `{ to, content, channel, conversationId?, metadata? }`                                                                                                                                                                                                                                  |
| `messages.getByConversation`               | `messages`  | `{ conversationId: uuid }`                                                                                                                                                                                                                                                              |
| `conversations.updateStatusByExternalId`   | `messages`  | `{ channel, externalConversationId, status: "open" \| "pending-human" \| "human-took-over" \| "resolved" \| "closed" }`                                                                                                                                                                 |
| `customers.get`                            | `customers` | `{ customerId: uuid }`                                                                                                                                                                                                                                                                  |
| `customers.findByExternalId`               | `customers` | `{ externalId }`                                                                                                                                                                                                                                                                        |
| `customers.upsert`                         | `customers` | `{ externalId, channel, email?, phone?, name?, metadata? }`                                                                                                                                                                                                                             |
| `sources.register`                         | `sources`   | `{ id, name, category: "messaging" \| "social" \| "email" \| "helpdesk", icon?, metadata? }` — **currently a stub** (accepts input, logs, returns `{ success: true }`; persistence is a TODO in the handler)                                                                            |
| `messages.updateStatus`                    | `messages`  | `{ messageId, status: "sent" \| "delivered" \| "read" \| "failed", error? }` — report provider delivery status back to core                                                                                                                                                             |
| `credentials.get`                          | `credentials` | `{ keys?: string[] }` — pull secrets the manifest declares (from the `credentials` block in `hay-plugin`); returns `Record<string, string>`                                                                                                                                           |
| `mcp.registerLocal` / `mcp.registerRemote` | `mcp`       | Register MCP server + tool descriptors with core                                                                                                                                                                                                                                        |
| `products.upsertMany` / `products.delete`  | `products`  | Product catalog sync (e.g. Shopify); core stamps the product `source` from the authenticated plugin id                                                                                                                                                                                  |

> **This table is not exhaustive.** The full router includes additional procedures for media upload (`media.upload`), connection management (`connection.revoke`), channel health reporting (`channel.reportHealth`), email sending domains (`email.sendingDomain`), inbound email processing (`email.receivedMessage`, `email.receivedAttachments`), webhook routing key updates (`webhooks.setRoutingKeys`), persisted plugin state (`state.get/set/delete`), product pruning (`products.prune`), dispute reporting (`disputes.report`), and GDPR erasure/export (`privacy.eraseCustomer`, `privacy.exportCustomer`). See `server/routes/v1/plugin-api/trpc.ts` for the complete surface.

**Inbound message dedupe is core-side**: if `metadata.mid` is set on `messages.receive`, core claims it atomically via Redis SETNX and silently drops duplicates. Channels that don't pass `mid` get no dedupe.

> The router self-describes as a simplified initial implementation ("full conversation management coming in Phase 4"). Also note: the `PluginApiClient` helper is currently duplicated per channel plugin (e.g. `plugins/core/instagram/src/plugin-api.ts`, `plugins/core/chatwoot/src/plugin-api.ts`) rather than exported from the SDK — a known gap.

### Legacy REST callback endpoints

An older Express router still exists alongside the tRPC callback API, mounted at `/v1/plugin-api` (`server/routes/v1/plugin-api/index.ts`), authenticated with the same worker JWT: `POST /send-email` (requires an `email` capability — a legacy value outside the SDK's `PluginCapability` union, used by the Email inbox plugin, `plugins/core/email-channel`) and `GET /health`. MCP registration is handled exclusively by the tRPC procedures (`mcp.registerLocal` / `mcp.registerRemote`). New plugins should use the tRPC procedures; the REST surface is kept for the Email inbox send path.

---

## Channel Delivery Contract

For `category: "channel"` plugins (see [Channel Registration](/docs/technical/plugins/channel-registration/) and [Channel Architecture](/docs/technical/plugins/channel-architecture/) for the full guide).

**Inbound:** provider webhook → core proxy `POST /v1/plugins/:pluginId/webhook` → worker's registered `POST /webhook` route → plugin verifies/filters → plugin calls `messages.receive` on the callback API.

**Outbound:** `server/services/channel-delivery-queue.service.ts` enqueues deliverable messages (BotAgent, HumanAgent, and ProductRecommendation types with `deliveryState === "sent"`, web channel skipped unless a human took over) into a durable RabbitMQ queue (`channel.deliver`). `server/services/channel-delivery.service.ts` consumes from this queue, resolves the plugin via `hay-plugin.channel`, wakes the org's worker, and posts:

```
POST /deliver
{ to, content, messageId, messageType, conversationId, conversationMetadata, language, messageMetadata, attachments }
```

The plugin's `/deliver` route responds with `{ success, providerMessageId?, error? }`. Convention: **non-retryable provider errors return HTTP 200 with `success: false`** (e.g. a 24-hour-window expiry) to avoid retry storms; reserve non-200 responses for retryable failures.

**Escalation:** when a conversation transitions to pending-human, core posts to the worker's `/escalate`. This is **best-effort** — plugins that don't implement it return 404, which core silently tolerates.

---

## Dashboard tRPC Endpoints

The dashboard-facing router (`server/routes/v1/plugins/index.ts`, handlers in `plugins.handler.ts`). All procedures use `authenticatedProcedure` (JWT + `x-organization-id`). Call them from the dashboard via the `Hay` client:

```typescript
import { Hay } from "@/utils/api";
```

### Queries

| Procedure                                             | Input                  | Description                                                                              |
| ----------------------------------------------------- | ---------------------- | ---------------------------------------------------------------------------------------- |
| `Hay.plugins.getAll.query()`                          | —                      | All discovered plugins with org-scoped enabled/config state                              |
| `Hay.plugins.get.query({ pluginId })`                 | `{ pluginId: string }` | One plugin's details, including current configuration                                    |
| `Hay.plugins.getInstances.query()`                    | —                      | Plugin instances for the org                                                             |
| `Hay.plugins.getUITemplate.query({ pluginId })`       | `{ pluginId }`         | Configuration UI template                                                                |
| `Hay.plugins.getMCPTools.query()`                     | —                      | Cached MCP tools across enabled plugins                                                  |
| `Hay.plugins.getMenuItems.query()`                    | —                      | Plugin-contributed menu items                                                            |
| `Hay.plugins.testConnection.query({ pluginId })`      | `{ pluginId }`         | Health check (`PluginHealthCheckResult`)                                                 |
| `Hay.plugins.getPluginTranslations.query({ locale })` | `{ locale: string }`   | i18n bundles for the org's **enabled** plugins, falling back to `en`                     |
| `Hay.plugins.connectionStates.query()`                 | —                      | Connection states for all enabled plugins in the org                                     |
| `Hay.plugins.setupStatus.query({ pluginId })`         | `{ pluginId }`         | Setup checklist progress for a plugin with `register.setup`                              |
| `Hay.plugins.callUiRoute.query({ pluginId, ... })`    | `{ pluginId, ... }`    | Invoke a plugin's UI backend route                                                       |
| `Hay.plugins.getUiAssetUrls.query({ pluginId })`      | `{ pluginId }`         | Signed URLs for plugin UI assets                                                         |
| `Hay.plugins.oauth.isAvailable.query({ pluginId })`   | `{ pluginId }`         | `{ available, ... }` — whether OAuth is registered and client credentials are resolvable |
| `Hay.plugins.oauth.status.query({ pluginId })`        | `{ pluginId }`         | Current OAuth connection status                                                          |

### Mutations

| Procedure                                                   | Input                                                | Description                                                         |
| ----------------------------------------------------------- | ---------------------------------------------------- | ------------------------------------------------------------------- |
| `Hay.plugins.enable.mutate({ pluginId, configuration? })`   | `{ pluginId, configuration?: Record<string, any> }`  | Enable for the org (custom plugins are org-access-checked)          |
| `Hay.plugins.disable.mutate({ pluginId })`                  | `{ pluginId }`                                       | Disable; calls the worker's `/disable` (5s timeout) before teardown |
| `Hay.plugins.restart.mutate({ pluginId })`                  | `{ pluginId }`                                       | Restart the org's worker                                            |
| `Hay.plugins.configure.mutate({ pluginId, configuration })` | `{ pluginId, configuration: Record<string, any> }`   | Save configuration (encrypted fields encrypted at rest)             |
| `Hay.plugins.refreshMCPTools.mutate({ pluginId })`          | `{ pluginId }`                                       | Re-fetch tool list from the worker                                  |
| `Hay.plugins.validateAuth.mutate({ pluginId, authState })`  | `{ pluginId, authState: { methodId, credentials } }` | Proxies to the worker's `/validate-auth`                            |
| `Hay.plugins.oauth.initiate.mutate({ pluginId })`           | `{ pluginId }`                                       | Returns `{ authorizationUrl, state }` to start the flow             |
| `Hay.plugins.oauth.completeWithCode.mutate({ pluginId, code })` | `{ pluginId, code, ... }`                        | Client-side code exchange for providers with `connectFlow: "client"` |
| `Hay.plugins.oauth.revoke.mutate({ pluginId })`             | `{ pluginId }`                                       | Revoke the stored connection                                        |

### Non-tRPC HTTP endpoints

- `ALL /v1/plugins/:pluginId/*` — catch-all proxy to the org's worker (webhooks, plugin routes)
- `GET /plugins/ui/:pluginName/:assetPath` — serves built plugin UI assets

---

## Internationalization (i18n)

Plugins may ship an `i18n/` directory with per-locale JSON files (`en.json` required as the fallback; e.g. `pt.json` for Portuguese). Each file supports:

```json
{
  "name": "My Plugin",
  "description": "One-sentence summary",
  "tools": { "tool_name": { "label": "…", "description": "…" } },
  "config": { "fieldName": { "label": "…", "description": "…" } }
}
```

Keys under `tools` must match MCP tool names; keys under `config` must match `register.config` field names. The dashboard fetches bundles via `Hay.plugins.getPluginTranslations.query({ locale })` — only for plugins the org has enabled — and falls back to `en` for missing locales.

---

## Migrating from the Old Manifest System

If you are updating an old plugin or reading stale docs, these are the changes:

| Old system                                                            | Current system                                                                                                                                        |
| --------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `manifest.json` with id/type/capabilities/configSchema                | `package.json → "hay-plugin"` block; nothing reads a manifest file                                                                                    |
| Plugin ID declared in the manifest                                    | Plugin ID = npm package `name`                                                                                                                        |
| Types `mcp-connector`, `retriever`, `playbook`, `workflow`, `utility` | Categories: `integration \| channel \| tool \| analytics \| products` (+ legacy `documentImporter: true` flag)                                        |
| Manifest `configSchema`                                               | `register.config(...)` in `onInitialize`                                                                                                              |
| Manifest `auth` / OAuth env-var config                                | `register.auth.apiKey(...)` / `register.auth.oauth2(...)`; platform owns the whole OAuth flow, including declarative `tokenExchange` / `tokenRefresh` |
| Manifest `capabilities.api` route declarations                        | `register.route(...)`                                                                                                                                 |
| `settingsExtensions` in the manifest                                  | `register.ui.page(...)`                                                                                                                               |
| MCP `startCommand` / `installCommand` in the manifest                 | `ctx.mcp.startLocalStdio(...)` / `startExternal(...)` in `onStart`                                                                                    |
| Plugins loaded in-process                                             | Per-org HTTP workers spawned from the SDK runner, idle-killed after 5 minutes                                                                         |
| Reading credentials from `process.env` in the entry                   | `ctx.config` / `ctx.auth`; the `env:` field is only an allow-listed host fallback                                                                     |
| Self-scheduled background jobs (`setInterval`, `node-cron`)           | `register.cron(...)` — core owns the schedule and wakes the worker                                                                                    |
| SDK path `file:../../plugin-sdk`                                      | `file:../../../packages/plugin-sdk`                                                                                                                   |

Legacy paths that still exist: **document importers** (`documentImporter: true` + `autoActivate: true` + `trpcRouter` in the `hay-plugin` block, alongside a normal `category` like `"integration"`) ride a special in-process path outside the worker model — core loads the plugin's tRPC router in-process at boot instead of (or in addition to) spawning a worker. See `plugins/core/atlassian` (importer + MCP tools in one plugin) and `plugins/core/notion` (pure importer). The `documentImporter` flag adds `document_importer` to the registry manifest's internal `type` array.

---

## Additional Resources

- **Getting Started**: [Getting Started guide](/docs/technical/plugins/getting-started/)
- **Channel plugins**: [Channel Registration](/docs/technical/plugins/channel-registration/) and [Channel Architecture](/docs/technical/plugins/channel-architecture/)
- **SDK source**: `packages/plugin-sdk/` (types under `types/`, runner under `runner/`)
- **Reference implementations**: `plugins/core/klaviyo` / `plugins/core/woocommerce` (local MCP), `plugins/core/stripe` / `plugins/core/hubspot` (remote MCP), `plugins/core/chatwoot` / `plugins/core/instagram` (channels), `plugins/core/shopify` (OAuth + cron + products sync), `plugins/core/atlassian` / `plugins/core/notion` (document importers)
- **Authoring guide**: `.claude/skills/build-plugin/` (archetypes, templates, anti-patterns) — the canonical how-to companion to this reference
