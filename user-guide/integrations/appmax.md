---
layout: docs.njk
title: Appmax
description: Connect Appmax to Hay so your agent can check whether a card, Pix or boleto order was paid, show a customer's subscriptions, and refund card or Pix orders inside support conversations.
section: user-guide
---

## What is Appmax?

Appmax is a Brazilian payment gateway for card, Pix and boleto, popular with dropshipping stores and infoproduct sellers. Connecting it to Hay lets your AI agent answer "Did my payment go through?", "When is my subscription charged again?" or "Where is my refund?" with the real status from Appmax, and refund an order when your team approves it.

## How to Connect Appmax

1. In the Appmax panel, open **API** in the side menu (just below **Aplicativos**). If you do not see it, ask Appmax support to enable it for your account.
2. On the **Credenciais** tab, click **Gerar credenciais** and pick your store (or create one).
3. Copy the **Client ID** and the **Client Secret**. The secret is shown only once; if you lose it, use **Gerar novo secret** on the store's card.
4. In Hay, go to **Integrations** → **Marketplace**, find **Appmax** and click **Connect**.
5. Paste both values and save. The secret is stored encrypted.
6. Hay checks the credentials with a test call to Appmax and tells you if they are wrong.

Use the credentials from the **API** screen of your own store. Credentials of an app from the Appmax App Store do not work here. To try Hay against the Appmax test environment, set **Environment** (under advanced settings) to **Sandbox** and use credentials from the Appmax test panel.

## What Hay Can Do with Appmax

### Check an order

- Open an order by its Appmax order number and tell the customer whether it is pending, approved, refused by anti-fraud, refunded or under a chargeback, in plain words.
- Give the payment method, when it was paid, the installments and the card brand with its last four digits, the amounts, and the date of a refund.
- The customer gives the email they used at checkout, and Hay only opens the order when it matches. A wrong email and a wrong order number get the same answer, so nobody can find out which order numbers exist. A CPF alone never opens an order. A verified customer (for example, signed in on your site) can open their own orders directly.

### Subscriptions

- Show a verified customer their Appmax subscriptions: status, products, value, the next charge date and the card on file.
- List each past charge with the order number it created, so the agent can open that order next.

### Refunds

- Refund all or part of a paid card or Pix order, never more than was paid.
- Only your team, or the verified customer the order belongs to, can ask for a refund. A typed email is not enough.
- Orders already refunded, under review for a refund, under a chargeback or not paid are refused.
- Hay allows one refund request per order. It records the request in the order's metadata in Appmax (keys `hay_refund_requested_at` and `hay_refund_id`; customers never see them), so any later refund request on that order is refused and handed to your team, so a customer is not refunded twice. To refund an order again, do it in the Appmax panel. If Appmax clearly refuses a request, the record is removed so it can be corrected and asked again.
- Check a refund's status afterwards. A refund Appmax has not confirmed yet is reported as being processed, and the agent does not tell the customer the money has arrived. For cards, when the refund shows on the statement depends on the customer's card issuer.

Refunds wait for a person to approve them by default; see [Action approvals](/docs/user-guide/action-approvals/).

## Limits

These come from what Appmax's API offers:

- Hay cannot search orders by customer. The customer needs their order number (it is in their order email), unless the order came from a subscription.
- Hay cannot read the tracking code of an order. Use your store or shipping integration for delivery questions.
- Hay cannot resend the Pix code or the boleto of an existing order. Send the customer a new payment link from your store, or hand off.
- Boleto orders cannot be refunded through the API: your team refunds them in the Appmax panel with the customer's bank details. The agent hands these off.
- Appmax limits order lookups to 100 per minute per store. When that is reached, the agent asks the customer to wait a moment.
