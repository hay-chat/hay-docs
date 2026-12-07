---
layout: docs.njk
title: Pagar.me
description: Connect Pagar.me to Hay so your agent can check Pix, boleto and card charges, resend an unpaid Pix code or boleto, and handle refunds inside support conversations.
section: user-guide
---

## What is Pagar.me?

Pagar.me (from Stone) is a Brazilian payment gateway for Pix, boleto and card payments. Connecting it to Hay lets your AI agent answer "Did my Pix go through?", "Can you send the boleto again?" or "Where is my refund?" with the real status from Pagar.me, and refund a payment when your team approves it.

## How to Connect Pagar.me

1. In the Pagar.me dashboard, go to **Desenvolvimento** → **Chaves** and copy your **secret key**. It starts with `sk_` (or `sk_test_` for your test account). The public key (`pk_`) does not work.
2. In Hay, go to **Integrations** → **Marketplace**, find **Pagar.me** and click **Connect**.
3. Paste the key into **Secret key** and save. It is stored encrypted.
4. Hay checks the key with a test call to Pagar.me and tells you if it is wrong.

If your Pagar.me account only accepts requests from allowed IP addresses or domains, Pagar.me blocks Hay until you allow Hay's servers there (or remove the restriction). Hay tells you when this happens.

## What Hay Can Do with Pagar.me

### Check a payment

- Find the charges behind a store order, by the order number your store sent to Pagar.me or by the Pagar.me charge or order id.
- Tell the customer whether a Pix, boleto or card payment is pending, paid, failed, refunded or under a chargeback, with the amount, when it was paid, when the Pix code expires or when the boleto is due.
- For a declined card, give the reason the card network returned.

### Resend a Pix code or boleto

- Send the Pix copy-paste code (and QR code link) or the boleto line (and boleto page) of an **unpaid** charge.
- The customer first gives the email or phone they paid with. Hay only sends the code when it matches the customer on the charge.
- An expired Pix code or an overdue boleto is not resent. The agent sends a fresh payment link from your store, or hands off.

### Refunds

- Refund all or part of a paid charge, never more than what is still refundable. Asking twice does not refund twice. Because Pagar.me reports only the total refunded, a different refund on the same charge within about 10 minutes of the last one is refused: the agent checks the refund status and hands it to your team instead of risking a second refund.
- Check the refund status. A Pix or boleto refund that Pagar.me has not confirmed yet is reported as being processed, and the agent does not tell the customer the money has arrived. For cards, when the refund shows on the statement depends on the customer's card issuer.

Refunds wait for a person to approve them by default; see [Action approvals](/docs/user-guide/action-approvals/).

### Find a customer

- Look up the customer in Pagar.me by email or CPF/CNPJ, with their recent charges. Hay only shows a customer's own records: a verified customer can see theirs, and nobody else's.

## Limits

- Hay does not create new charges or payment links in Pagar.me. To give a customer a new way to pay, use your store's payment link.
- Pagar.me reports the total refunded on a charge and the state of the latest refund, not each partial refund separately.
- Hay does not state legal deadlines (such as the right of withdrawal); it reports Pagar.me's own status and dates.
- Test keys (`sk_test_`) only see your Pagar.me test data.
