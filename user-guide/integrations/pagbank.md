---
layout: docs.njk
title: PagBank
description: Connect PagBank (PagSeguro) to Hay so your agent can check Pix, boleto and card payments, resend an unpaid Pix code or boleto, and handle refunds inside support conversations.
section: user-guide
---

## What is PagBank?

PagBank (formerly PagSeguro) is a Brazilian payment provider for Pix, boleto and card payments. Connecting it to Hay lets your AI agent answer "Did my Pix go through?", "Can you send the boleto again?" or "Where is my refund?" with the real status from PagBank, and refund a payment when your team approves it.

## How to Connect PagBank

1. Sign in to your PagBank account on a computer.
2. In the side menu, go to **Vendas** → **Integrações** and click **Gerar Token**. Copy the token.
3. In Hay, go to **Integrations** → **Marketplace**, find **PagBank** and click **Connect**.
4. Paste the token into **PagBank token** and save. It is stored encrypted.
5. Hay checks the token with a test call to PagBank and tells you if it is wrong.

**Testing with a sandbox account?** Copy the token from the **Tokens** tab of the PagBank developer portal (portaldev.pagbank.com.br) and turn on **Sandbox account** (under advanced settings). A sandbox token does not work on your real account, and the other way round.

If you generate a new token in PagBank later, paste the new one in Hay too.

## What Hay Can Do with PagBank

### Check a payment

- Find the payments behind a store order, using the PagBank order or charge id your store saved on the order (in WooCommerce, the order's transaction id).
- Tell the customer whether a Pix, boleto or card payment is pending, paid, declined, cancelled or refunded, with the amount, when it was paid, when the Pix code expires or when the boleto is due.

### Resend a Pix code or boleto

- Send the Pix copy-paste code (and QR code image link) or the boleto line (and boleto PDF) of an **unpaid** payment.
- The customer first gives the email or phone they paid with. Hay only sends the code when it matches the customer on the PagBank order.
- An expired Pix code or an overdue boleto is not resent. The agent sends a fresh payment link from your store, or hands off.

### Refunds

- Refund all or part of a paid charge, never more than what is still refundable. Asking twice does not refund twice.
- Check how much has been refunded and what can still be refunded.
- For a Pix refund, PagBank sends the money back to the account that paid; the agent says the refund was issued, not that the money has arrived. A boleto refund goes to the payer's PagBank balance. For cards, when the refund shows on the statement depends on the customer's card issuer.
- If PagBank says refunds are temporarily unavailable, nothing was refunded and the agent tries again later.

Refunds wait for a person to approve them by default; see [Action approvals](/docs/user-guide/action-approvals/).

## Limits

- PagBank can only be searched by its own order or charge ids, not by your store's order number. If your store does not save the PagBank id on the order, the agent cannot find the payment and hands off.
- PagBank reports the total refunded on a charge, not each partial refund separately, and does not report when a Pix refund reaches the customer's bank.
- Hay does not create new charges or payment links in PagBank. To give a customer a new way to pay, use your store's payment link.
- Card payments that are only authorised (not captured) are not cancelled by Hay; the agent hands off to your team.
- Hay does not state legal deadlines (such as the right of withdrawal); it reports PagBank's own status and dates.
- Connecting with the PagBank "Connect" login (instead of pasting a token) is not available yet.
