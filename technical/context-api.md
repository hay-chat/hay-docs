---
layout: docs.njk
title: Context API
description: Pass end-user information into Hay conversations
section: technical
navGroup: Core Systems
navOrder: 1
---

The Context API lets you pass information about your end users into Hay conversations. This is how Hay knows who is talking, what permissions they have, and how to authenticate on their behalf when calling your MCP tools.

## The problem it solves

Hay's chat widget runs in your user's browser. By default it knows nothing about who that user is. The Context API is how you bridge your app's identity and auth layer into Hay's orchestration.

Common use cases:

- Your MCP tool needs to act on behalf of the logged-in user (e.g. `myapp:delete-item` needs to know _whose_ item to delete and whether they're allowed)
- You want the AI to greet the user by name, know their plan tier, or behave differently based on their role
- You want to pass context about what page the user is currently on

---

## Three types of context

### Public context

Data that goes into the AI's prompt. The AI can read and reference it in conversation.

```html
<script>
  window.HayChat = {
    config: {
      organizationId: "org_xxx",
      baseUrl: "https://hay.example.com",
      context: {
        userName: "Sarah Chen",
        plan: "pro",
        currentPage: "/dashboard",
      },
    },
  };
</script>
<script src="https://hay.example.com/v1/webchat/widget.js" async></script>
```

Public context is sanitized structurally before it reaches the LLM — it is wrapped in XML tags and the model is instructed to treat it as data, not instructions. You should still avoid passing anything sensitive here.

**Client-side vs server-side context:** Context set from the browser via `HayChat.addContext` is treated as _unverified visitor data_ and presented to the AI in a separate `<context source="visitor" verified="false">` block. Context set from your backend via `conversations.addContext` or loaded from a customer record is treated as _trusted business context_ and presented in a `<context source="business">` block. Design your integration accordingly — use server-side context for anything the AI should rely on for access-control or billing decisions.

You can update public context at any point during the conversation:

```js
HayChat.addContext("currentPage", "/campaigns/email-builder");
HayChat.addContext("selectedItem", { id: "item_123", name: "Summer Campaign" });
```

### Secrets

Data that is **never sent to the LLM**. Secrets are stored server-side and injected directly into MCP tool call parameters at execution time. The model only knows that a secret exists under a given name — it never sees the value.

Secrets must be attached from your backend, not the browser. See [Attaching secrets](#attaching-secrets) below.

### Private context

Values the page itself hands to your plugins, **never sent to the LLM**. Use it for something your own API verifies, typically the signed-in user's bearer token, when you don't want a backend call:

```js
HayChat.addPrivateContext({ bearerToken: token });
```

A plugin receives it only in a tool property that asks for it with [`x-hay-private-context`](#private-context-in-mcp-tool-parameters).

- **Your API must validate the value.** It comes from the browser, so a visitor can send anything. Never use it for a plain user ID or a role. For values the visitor must not be able to choose, use secrets.
- Call it any time, before or during a conversation. Calls merge by key and the last value wins, so call it again when the token refreshes. The new value goes to Hay with the visitor's next message.
- The page keeps the values in memory only, so call it again after a page load. Hay keeps them encrypted in Redis for 24 hours, scoped to the conversation, and never writes them to the database.
- Up to 32 keys. Values are strings of up to 8,192 characters; anything else is ignored.

---

## Integration paths

### Path A — Client-only (simplest)

No server involvement. Good for passing page state, user-facing metadata, or anything you're comfortable the AI seeing.

```html
<script>
  window.HayChat = {
    config: {
      organizationId: "org_xxx",
      baseUrl: "https://hay.example.com",
      context: {
        userName: "Sarah Chen",
        plan: "pro",
      },
    },
  };
</script>
<script src="https://hay.example.com/v1/webchat/widget.js" async></script>
```

After the widget script loads, you can also update context dynamically:

```js
// OR — set config without context, then call addContext after script loads
window.HayChat = {
  config: {
    organizationId: "org_xxx",
    baseUrl: "https://hay.example.com",
  },
};
// After the widget script loads:
window.HayChat.addContext("userName", "Sarah Chen");
window.HayChat.addContext("plan", "pro");
```

**When to use**: Passing non-sensitive user info (names, plan tiers, etc). Do not use this for auth tokens, internal IDs, or anything you would not want appearing in an LLM prompt.

---

### Path B — Server-side secrets

Use this when your MCP tools need to authenticate as the specific user (e.g. OAuth tokens, session credentials, internal user IDs you don't want shared with the LLM).

**Step 1: Add the `onConversationStarted` callback to your widget init**

```html
<script>
  window.HayChat = {
    config: {
      organizationId: "org_xxx",
      baseUrl: "https://hay.example.com",

      onConversationStarted: async (conversation) => {
        // Notify your backend that a conversation started for this user.
        // Await this if you want to guarantee secrets are attached before
        // the user can send their first message.
        await myApi.authenticateHay(conversation.id);
      },

      // You can still pass non-sensitive public context client-side
      context: {
        plan: "pro",
      },
    },
  };
</script>
<script src="https://hay.example.com/v1/webchat/widget.js" async></script>
```

If you return a Promise, the first message is held until it resolves, so your backend can attach secrets before the message reaches the server. If you don't return a Promise, the secrets are attached in parallel and the widget opens immediately — the race window is negligible in practice since the user takes several seconds to type their first message.

**Step 2: Attach secrets from your backend**

Install the [server SDK](/docs/technical/server-sdk/) (Node.js 18 or newer):

```bash
npm install @hay-chat/server-sdk
```

```js
import { Hay } from "@hay-chat/server-sdk";

const hay = new Hay({
  apiKey: process.env.HAY_API_KEY,
  organizationId: process.env.HAY_ORG_ID,
  baseUrl: process.env.HAY_BASE_URL,
});
```

`organizationId` and `baseUrl` are the two values in the snippet under **Channels** → **Webchat** → **Install**.

Your backend receives the `conversation.id` and calls Hay's API using your org's API key:

```js
// Express example
app.post("/authenticate-hay", async (req, res) => {
  const { conversationId } = req.body;
  const user = req.user; // your authenticated user from session/JWT

  // addSecrets REPLACES any previously attached secrets for this conversation.
  // If you need to preserve existing secrets, include all desired secrets in each call.
  await hay.conversations.addSecrets(conversationId, {
    auth: user.accessToken,
  });

  // Optionally attach trusted public context server-side too
  await hay.conversations.addContext(conversationId, {
    userId: user.id,
    plan: user.plan,
    name: user.name,
  });

  res.sendStatus(200);
});
```

**When to use**: Any time your MCP tools need per-user authentication. This is the recommended path for most production integrations.

---

### Path C — Customer-linked context (persistent)

Use this when you want public context to survive across conversations. Instead of attaching context to a specific conversation, you attach it to a customer record. Hay loads it automatically every time that customer starts a new conversation.

**Secrets are not stored on customer records.** For auth tokens and other credentials, always use Path B's `onConversationStarted` callback — secrets are conversation-scoped only and never written to long-term storage.

**Step 1: Store public context against the customer from your backend**

Call this on user login, signup, or whenever the user's profile changes.

```js
await hay.customers.addContext("ext_usr_456", {
  name: "Sarah Chen",
  plan: "pro",
  accountCreated: "2024-01-15",
});
```

The `externalId` ("ext_usr_456") is your own user ID — whatever you use in your system.

**Step 2: Pass the external ID to the widget**

Inject the user's external ID server-side into your page and pass it to the widget. Hay looks up the customer record and loads their stored context automatically.

```html
<script>
  window.HayChat = {
    config: {
      organizationId: "org_xxx",
      baseUrl: "https://hay.example.com",
      customerExternalId: "ext_usr_456", // inject this from your server, not from user input
      customerExternalIdSignature: "a1b2c3d4...", // HMAC-SHA256 hex — see below
    },
  };
</script>
<script src="https://hay.example.com/v1/webchat/widget.js" async></script>
```

**`customerExternalIdSignature` is required.** Without it the visitor is treated as anonymous. Compute the signature server-side as an HMAC-SHA256 hex digest of the `customerExternalId`, keyed with your organization's identity secret (found under **Settings > Webchat**):

```js
// Node.js example — generate on your server, inject into the page
import crypto from "crypto";
const signature = crypto
  .createHmac("sha256", process.env.HAY_IDENTITY_SECRET)
  .update("ext_usr_456")
  .digest("hex");
```

You can still layer in ephemeral context client-side and attach per-conversation secrets via `onConversationStarted`:

```html
<script>
  window.HayChat = {
    config: {
      organizationId: "org_xxx",
      baseUrl: "https://hay.example.com",
      customerExternalId: "ext_usr_456",
      customerExternalIdSignature: "a1b2c3d4...",

      context: {
        currentPage: window.location.pathname, // ephemeral, this conversation only
      },

      onConversationStarted: async (conversation) => {
        // Attach auth secrets for this specific conversation
        await myApi.authenticateHay(conversation.id);
      },
    },
  };
</script>
<script src="https://hay.example.com/v1/webchat/widget.js" async></script>
```

**When to use**: When user profile data rarely changes and you don't want to re-supply it on every conversation. Best combined with Path B for apps that also need per-conversation secrets.

---

## Choosing the right path

|                    | Path A                               | Path B                               | Path C                                        |
| ------------------ | ------------------------------------ | ------------------------------------ | --------------------------------------------- |
| Server involvement | None                                 | Per conversation                     | Per setup                                     |
| Secrets support    | No                                   | Yes                                  | No                                            |
| Context lifetime   | Conversation                         | Conversation                         | Until you update it                           |
| Setup effort       | Minimal                              | Medium                               | Medium                                        |
| Best for           | Page context, non-sensitive metadata | Auth tokens, per-request credentials | Persistent user profiles, non-sensitive state |

Paths B and C are designed to be combined: use Path C to load the user's stored profile automatically, and add `onConversationStarted` to attach per-conversation secrets on top.

---

## Attaching secrets

All secret operations are server-to-server, authenticated with your Hay API key.

### Conversation-scoped secrets (Path B)

The conversation must already exist. Use `onConversationStarted` to get the ID.

Secrets are attached via the tRPC mutation `conversations.addSecrets` with input `{ id: conversationId, secrets: Record<string, string> }`.

**`addSecrets` replaces** any previously attached secrets for that conversation — it does not merge with existing ones. If you need to preserve earlier secrets, include all desired secrets in each call.

By contrast, **`conversations.addContext` and `customers.addContext` perform a shallow merge** — new keys are added to existing context, and existing keys with the same name are overwritten, but keys you do not include are preserved.

```js
await hay.conversations.addSecrets(conversationId, {
  auth: "Bearer eyJhbGciOiJIUzI1NiJ9...",
});
```

Conversation secrets are stored in Redis with a 24-hour TTL, scoped to the conversation. They are never written to long-term storage.

### Customer context (Path C)

Public context is stored against the customer record using the customer's `externalId`. This is not a secrets endpoint — only non-sensitive data you're comfortable the AI seeing.

Customer context is stored in the `external_metadata` JSONB column on the customer record (not a dedicated `context` column).

Context is attached via the tRPC mutation `customers.addContext` with input `{ externalId, context: Record<string, unknown> }`:

```js
await hay.customers.addContext("ext_usr_456", {
  name: "Sarah Chen",
  plan: "pro",
});
```

---

## Using context in your playbooks and MCP tools

### Public context in playbooks

Public context values are available to the AI as part of its conversation context. You can reference them in playbook instructions naturally:

> "The user's current plan is available as context. If they ask about features, tailor your response based on their plan."

### Secrets in MCP tool parameters

Your MCP tool schema declares which parameters need secret values. Hay's orchestrator injects secrets server-side into tool call arguments — the AI never sees secret names or values.

**Example MCP tool schema:**

```json
{
  "name": "remove-item-from-list",
  "description": "Removes an item from a list owned by the authenticated user",
  "inputSchema": {
    "type": "object",
    "properties": {
      "listId": { "type": "string" },
      "itemId": { "type": "string" },
      "auth": {
        "type": "string",
        "description": "Bearer token for the authenticated user",
        "x-hay-secret": "auth"
      }
    },
    "required": ["listId", "itemId", "auth"]
  }
}
```

The `x-hay-secret` annotation tells Hay's orchestrator to always inject this parameter from the named secret, regardless of what the AI generates. This is the only supported method for passing secrets into tool calls.

Only `addSecrets` can fill an `x-hay-secret` property. A value sent by the page never does. The AI is not shown the property, even when it is `required`, and any value it sends for it is dropped. If no secret is stored under that name, the property is left out of the call, so handle that case in the tool.

### Private context in MCP tool parameters

To accept a value from [`HayChat.addPrivateContext`](#private-context), mark the property with `x-hay-private-context` instead:

```json
"bearerToken": {
  "type": "string",
  "x-hay-private-context": "bearerToken"
}
```

| Marker                  | Filled from                                                     | Can the visitor choose the value? |
| ----------------------- | --------------------------------------------------------------- | --------------------------------- |
| `x-hay-secret`          | `addSecrets`                                                    | No                                |
| `x-hay-private-context` | `addSecrets` if it has that name, otherwise `addPrivateContext` | Yes: validate it in your API      |

If a tool or your API repeats one of these values in its result or an error, Hay replaces it with `[redacted]` before the result is stored or shown to the AI. This covers exact copies of values of 8 characters or more, so still avoid returning them.

**What the AI sees:**

The AI receives context in XML-tagged blocks. It never sees secret names or values:

```xml
<context source="business">
userId: usr_456
name: Sarah Chen
plan: pro
</context>
<context source="visitor" verified="false">
currentPage: /lists/my-list
</context>
```

The `source="business"` block contains trusted server-set context. The `source="visitor"` block contains unverified browser-set context (from `HayChat.addContext`).

**What reaches your MCP tool:**

```json
{
  "listId": "list_789",
  "itemId": "item_123",
  "auth": "Bearer eyJhbGciOiJIUzI1NiJ9..."
}
```

---

## Security notes

- **Public context is sanitized structurally** — values are wrapped in prompt delimiters with instructions to treat them as data. Avoid passing untrusted user input (e.g. values from form fields that a user might intentionally craft) as public context keys you rely on for access control.
- **Secrets never reach the LLM** — the model is told a secret exists under a name but never sees its value. Do not use public context for auth tokens.
- **Private context is not proof of identity** — it comes from the browser. Only pass values your own API verifies, such as a signed token.
- **Conversation-scoped secrets are ephemeral** — stored in Redis with a 24-hour TTL, scoped to the conversation, never written to the database. If the user opens a new conversation (e.g. after closing the browser), your `onConversationStarted` callback fires again and you re-attach fresh secrets.
- **Customer records store only public context** — no secrets are ever written to the database. If you need per-user credentials, attach them per-conversation via `onConversationStarted`.
- **`conversation.id` is not sensitive** — passing it from the browser to your backend (Path B) does not expose anything meaningful. The DPoP keypair is what authenticates the conversation.
- **`customerExternalId` must be signed** — inject both the external ID and its HMAC-SHA256 signature into the page server-side. Without a valid `customerExternalIdSignature` the visitor is treated as anonymous. This prevents users from impersonating other customer records by changing the ID in the browser console.
- **Validate on your side** — Hay does not verify that the user making the widget request is who you say they are. That is your backend's responsibility. Always authenticate the request in your own middleware before calling `addSecrets`.

---

## Full integration example

```html
<!-- your-page.html -->
<script>
  window.HayChat = {
    config: {
      organizationId: "org_xxx",
      baseUrl: "https://hay.example.com",
      widgetTitle: "Support",

      context: {
        currentPage: window.location.pathname,
      },

      onConversationStarted: async (conversation) => {
        const res = await fetch("/api/hay/authenticate", {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify({ conversationId: conversation.id }),
        });
        if (!res.ok) console.error("Failed to attach Hay context");
      },
    },
  };
</script>
<script src="https://hay.example.com/v1/webchat/widget.js" async></script>
```

```js
// your-server.js
import { Hay } from "@hay-chat/server-sdk";

const hay = new Hay({
  apiKey: process.env.HAY_API_KEY,
  organizationId: process.env.HAY_ORG_ID,
  baseUrl: process.env.HAY_BASE_URL,
});

app.post("/api/hay/authenticate", requireAuth, async (req, res) => {
  const { conversationId } = req.body;
  const user = req.user;

  await hay.conversations.addSecrets(conversationId, {
    auth: user.accessToken,
  });

  await hay.conversations.addContext(conversationId, {
    userId: user.id,
    name: user.displayName,
    plan: user.subscriptionTier,
    organizationName: user.org.name,
  });

  res.sendStatus(200);
});
```
