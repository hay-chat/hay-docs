---
layout: docs.njk
title: Stripe
description: Connect Stripe to Hay to handle refunds, subscription cancellations and other billing actions from your support conversations.
section: user-guide
---

## What is Stripe?

Stripe is one of the most widely used payment platforms, handling payments, subscriptions, invoices, and billing for millions of businesses. Connecting Stripe to Hay lets your AI agent work with your Stripe account during support conversations, for example to process a refund or cancel a subscription once a person approves it.

## How to Connect Stripe

1. In the Hay dashboard, go to **Integrations** → **Marketplace**.
2. Find **Stripe** and click **Connect**.
3. Get your Stripe API key: log in to your Stripe Dashboard and go to **Developers → API keys**. For production, create a restricted key with only the permissions you need; for testing, use your test mode secret key. The key starts with `sk_test_` or `sk_live_`.
4. Paste it into the **API Key** field in Hay. It's stored encrypted and treated as a secret.
5. Save. Hay verifies the key by making a test call to your Stripe account and tells you if the credentials aren't valid.

There is also an OAuth-based "Connect with OAuth" path intended for managed and cloud deployments, which requires allowlisting by Stripe. If you're self-hosting and want to explore it, see the [plugin README on GitHub](https://github.com/hay-chat/hay-core/tree/master/plugins/core/stripe) — for most setups, the API key is the recommended route.

## What Hay Can Do with Stripe

Hay connects to Stripe's own tool server, which provides more than two dozen actions across your account:

Lookups that return customer data or account figures (balance, customers, payments, subscriptions, invoices, coupons, disputes and search) are not available in conversations.

### Customers

- Create new customers, after a person approves.

### Payments & refunds

- Create payment links and process refunds.

### Subscriptions

- Update and cancel subscriptions (with prorating options).

### Invoices

- Create invoices, add invoice items and finalize them.

### Products, prices & coupons

- Create and list products and prices (one-time or recurring), and create discount coupons.

### Disputes

- Update or submit dispute evidence.

### Documentation

- Search Stripe's documentation.

Refunds, subscription cancellations and discount coupons wait for a person to approve them by default, as do new customers, products, prices and payment links while approvals are on; see [Action approvals](/docs/user-guide/action-approvals/). To gather evidence for a dispute from your conversations, see [Evidence packs](/docs/user-guide/exports-and-evidence/#evidence-pack-for-a-payment-dispute).

Your AI agent picks the right tool automatically mid-conversation. When a customer asks about a charge on their account, the agent can hand the conversation to your team, who check it in Stripe.
