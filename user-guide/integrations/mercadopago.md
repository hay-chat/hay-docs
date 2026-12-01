---
layout: docs.njk
title: Mercado Pago
description: Connect Mercado Pago so your AI agent can find the payment behind an order, resend an unpaid Pix code, refund within what was paid and report refund status.
section: user-guide
---

## What is Mercado Pago?

Mercado Pago is a payment platform widely used in Brazil and Latin America, taking card, Pix and boleto payments for online stores. Connecting it to Hay.chat lets your AI agent see the payment behind a customer's order, so it can answer "did my payment go through?", send an unpaid Pix code again and handle refunds in the conversation.

It works alongside your store integration. The agent finds the order in WooCommerce or Shopify, then uses Mercado Pago to look at the payment for that order.

## How to Connect Mercado Pago

1. Go to **Integrations** → **Marketplace** in the Hay.chat dashboard
2. Find **Mercado Pago** and click **Connect**
3. Click **Connect with Mercado Pago**, sign in to your Mercado Pago account and approve the Hay.chat app

There are no keys to copy. Hay.chat checks the connection with Mercado Pago when you connect and renews it automatically. If Mercado Pago rejects the connection later, connect again from the same page.

The settings page also shows **OAuth client ID** and **OAuth client secret** fields. Leave them empty: Hay.chat fills them in for you.

## What Hay.chat Can Do with Mercado Pago

The integration gives the agent 5 tools.

### Look up a payment

- See a payment's status (pending, paid, refunded, partially refunded, in dispute and so on), method (Pix, card or boleto), amount, how much has been refunded and how much can still be refunded, and its dates
- This never shows the Pix code. The agent only shares that through the resend tool below

### Find the payments behind an order

- Find the Mercado Pago payments for a WooCommerce or Shopify order, using the payment details the store keeps on the order or the order number
- If Mercado Pago has no payment for the order, the agent knows another provider took the money or the order was never paid through Mercado Pago

### Resend a Pix code

- Send the Pix copy-paste code, or the payment link, of an unpaid payment so the customer can finish paying
- The customer must give the email or phone they paid with, and it must match the payer on the payment. Nothing is shared otherwise
- If the payment is already paid, cancelled or the Pix code has expired, the agent says so instead of sending an old code

### Refund a payment

- Refund in full or in part, never more than what is still refundable
- Asking for the same refund twice does not refund twice
- A payment with an open dispute or chargeback cannot be refunded here. The agent hands the conversation to your team

Refunds wait for a person to approve them by default. See [Action approvals](/docs/user-guide/action-approvals/).

### Check refund status

- See each refund on a payment: pending, completed or failed, with the amount and date
- A Pix refund often shows as pending until the bank confirms it. The agent tells the customer it is being processed, not that the money has arrived
- For a card refund, the agent does not promise when it will show on the statement, because that depends on the customer's card issuer
- If a refund failed, the agent hands the conversation to your team
