---
templateEngineOverride: md
layout: docs.njk
title: Web SDK
description: Add the Hay chat to a website or web app from your own code with @hay-chat/web.
section: technical
navGroup: SDKs
navOrder: 2
---

`@hay-chat/web` adds the Hay chat to a website or web app from your own JavaScript or TypeScript, instead of a script tag. It is for sites built with a bundler: React, Next.js, Vue, Nuxt, Svelte, Angular and the like.

It is the same chat as the script tag. The package is a small loader with types: it downloads the chat from your Hay server, so improvements to the chat reach your site without updating the package.

Source: `packages/web` in the Hay repository.

Current version: **0.1.0** ([npm](https://www.npmjs.com/package/@hay-chat/web)).

## Script tag or package?

| Use                                                 | When                                                                                          |
| --------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| [The script tag](/docs/technical/webchat-embed/)    | Any website, including ones with no build step: Shopify, WordPress, plain HTML.               |
| `@hay-chat/web`                                     | Your site is an app with a bundler and you want imports, types and editor completion.        |

Use one or the other, not both. If the page already has the script tag, `init` uses that chat and does not load a second one.

## Install

```bash
npm install @hay-chat/web
```

The package has no dependencies and is an ES module: use `import`.

## Show the chat

```ts
import { init } from "@hay-chat/web";

init({
  organizationId: "YOUR_ORG_ID",
  baseUrl: "https://hay.example.com",
});
```

`organizationId` and `baseUrl` are the two values in the snippet under **Channels** → **Webchat** → **Install**. The site must be listed under **Allowed websites** on that page, as with the script tag.

Call `init` once, in the browser. The chat reads its options when it loads, so a second call changes nothing and returns the first call's promise.

`init` returns a promise. It resolves when the chat's script has run, and rejects if the script could not be loaded, for example when a content blocker stops it. After a rejection you can call `init` again.

## Server-side rendering

On the server, `init` and every other function do nothing, so importing the package in code that also runs on the server is safe. Call `init` from code that runs in the browser:

```tsx
// React, Next.js
"use client";
import { useEffect } from "react";
import { init } from "@hay-chat/web";

export function HayChat() {
  useEffect(() => {
    init({ organizationId: "YOUR_ORG_ID", baseUrl: "https://hay.example.com" });
  }, []);
  return null;
}
```

```vue
<!-- Vue, Nuxt -->
<script setup lang="ts">
import { onMounted } from "vue";
import { init } from "@hay-chat/web";

onMounted(() => {
  init({ organizationId: "YOUR_ORG_ID", baseUrl: "https://hay.example.com" });
});
</script>
```

Put it in the part of the app that is on every page, such as the root layout.

## Options

`init` takes the same options as the script tag's `window.HayChat.config`: colours, position, language, the signed-in customer, consent mode and the rest. They are typed as `HayChatConfig`, and each one is described in the [Webchat Embed Reference](/docs/technical/webchat-embed/#config-options). An option you leave out uses the value from the dashboard.

```ts
init({
  organizationId: "YOUR_ORG_ID",
  baseUrl: "https://hay.example.com",
  locale: "pt-br",
  consent: "strict",
  customerExternalId: user.id,
  customerExternalIdSignature: user.haySignature,
  context: { plan: user.plan },
  onConversationStarted: ({ id }) => api.attachHaySecrets(id),
});
```

`customerExternalIdSignature` is computed on your server; see [Signed-in customers](/docs/technical/sdks/#signed-in-customers).

## Functions

These are the script tag's `window.HayChat` methods as imports. Each one can be called before the chat has loaded, or before `init`: the call is kept and runs, in order, once the chat is there.

| Function                                      | Description                                                                                                         |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `addContext(key, value)`                      | Add or update public context (see the [Context API](/docs/technical/context-api/)).                                 |
| `addPrivateContext(values)`                   | Hand plugins private values, such as a bearer token, that the AI never sees (see [Private context](/docs/technical/context-api/#private-context)). |
| `grantConsent()` / `revokeConsent()`          | Give or withdraw consent for device storage, e.g. from a cookie banner. Revoking wipes persistent `hay-*` storage.  |
| `setTeaserMessage(message)`                   | Show or replace the message next to the button; `""` removes it.                                                    |
| `registerTool(tool)` / `unregisterTool(name)` | Register a page tool (WebMCP shape) the AI may call in this browser. Needs **Allow page actions** in the dashboard. |
| `highlight(target, label?)`                   | Draw the AI highlight around an element while a page tool acts on it. Returns `false` until the chat has loaded.   |
| `open()` / `close()`                          | Embedded chat only (the `embedded` option): show or hide the chat.                                                  |

```ts
import { addContext, grantConsent } from "@hay-chat/web";

// When the visitor changes page in a single-page app
addContext("currentPage", location.pathname);

// From your cookie banner's Accept button
grantConsent();
```

Without the `embedded` option, the visitor opens and closes the chat with its button, and `open()` and `close()` do nothing.

## Types

The package exports `HayChatConfig`, `PageTool`, `EmbeddedOptions`, `ThemeMode`, `LoadingMode` and `HayChatApi`.

```ts
import { registerTool, type PageTool } from "@hay-chat/web";

const cartTool: PageTool = {
  name: "read_cart",
  description: "Read what is in the visitor's cart",
  annotations: { readOnlyHint: true },
  execute: () => ({ items: cart.items }),
};
registerTool(cartTool);
```

## Secrets from your backend

For anything the visitor must not be able to choose or read, attach it from your server with the [Server SDK](/docs/technical/server-sdk/). `onConversationStarted` gives your code the conversation ID to send to your backend.
