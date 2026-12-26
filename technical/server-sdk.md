---
templateEngineOverride: md
layout: docs.njk
title: Server SDK
description: Attach context and secrets to Hay conversations from your backend with @hay-chat/server-sdk.
section: technical
navGroup: SDKs
navOrder: 4
---

`@hay-chat/server-sdk` is a small client for your backend. It attaches data to a conversation or a customer with your API key: public context the assistant can read, and secrets that are never shown to the model and are only passed to tool calls.

This page is the reference. For when to use context and when to use secrets, with full examples, see the [Context API](/docs/technical/context-api/).

Source: `packages/server-sdk` in the Hay repository. On npm: [@hay-chat/server-sdk](https://www.npmjs.com/package/@hay-chat/server-sdk).

## Requirements

- Node.js 18 or newer
- An ES module project: use `import`

The package has no dependencies.

## Install

```bash
npm install @hay-chat/server-sdk
```

## Set up

```js
import { Hay } from "@hay-chat/server-sdk";

const hay = new Hay({
  apiKey: process.env.HAY_API_KEY,
  organizationId: process.env.HAY_ORG_ID,
  baseUrl: process.env.HAY_BASE_URL,
});
```

| Option           | Description                                                                                                  |
| ---------------- | ------------------------------------------------------------------------------------------------------------ |
| `apiKey`         | Required. Your organization's Hay API key. Keep it on your server: never put it in a web page or an app.     |
| `organizationId` | Required. The organization ID from the snippet under **Channels** → **Webchat** → **Install**.               |
| `baseUrl`        | Required. The Hay server URL from the same snippet. Must be `https`; plain `http` is accepted for `localhost` only. |

The constructor throws if an option is missing or if `baseUrl` is not `https`, because the API key travels with every call.

## Methods

Every method returns a promise that resolves with nothing.

| Method                                                | What it does                                                                                                  |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `hay.conversations.addSecrets(conversationId, secrets)` | Attach secrets to a conversation. Never shown to the AI, only passed to tool calls. **Replaces** the secrets attached earlier. Values are strings. |
| `hay.conversations.addContext(conversationId, context)` | Add public context to a conversation. Merged into the existing context: keys you leave out are kept.          |
| `hay.customers.addContext(externalId, context)`         | Add public context to a customer, by your own ID for them. Loaded in every new conversation of that customer. |

```js
// Never shown to the AI, only passed to tool calls.
await hay.conversations.addSecrets(conversationId, { auth: user.accessToken });

// Readable by the AI.
await hay.conversations.addContext(conversationId, { plan: "pro" });

// Loaded in every new conversation of this customer.
await hay.customers.addContext("ext_usr_456", { name: "Sarah Chen" });
```

The conversation ID comes from the chat's `onConversationStarted` option, on the [website](/docs/technical/webchat-embed/), with the [Web SDK](/docs/technical/web-sdk/) or in the [React Native SDK](/docs/technical/react-native-sdk/). If that callback returns a promise, the visitor's first message is held until it resolves, so the secrets are in place before the assistant answers.

## Errors and timeouts

- A call throws if the API refuses it. The error message has the endpoint, the HTTP status and the response body.
- A call that gets no answer within 30 seconds fails.

```js
try {
  await hay.conversations.addSecrets(conversationId, { auth: user.accessToken });
} catch (error) {
  console.error("Could not attach Hay secrets", error);
}
```
