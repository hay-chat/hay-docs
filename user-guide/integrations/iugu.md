---
layout: docs.njk
title: Iugu
description: Connect Iugu so your AI agent can show customers their invoices and subscriptions, send the boleto or Pix again, issue a second copy with a new due date, and handle refunds and cancellations with your approval.
section: user-guide
---

## What is Iugu?

Iugu is a Brazilian billing platform used by subscription and service businesses (SaaS, schools, clubs, agencies) to send invoices paid by Pix, boleto or card, and to run recurring subscriptions. Connecting Iugu to Hay.chat lets your AI agent answer "how much do I owe?", "send me the boleto again", "I missed the due date" or "cancel my plan" with what Iugu actually has.

## Before You Start

You need an Iugu account and access to Alia (Iugu's dashboard) with permission to create API tokens. Iugu has no "Connect" button for other apps, so you paste an API token.

To try the integration first, create a **Teste** token instead of a **Produção** one: the agent then works with your Iugu test data.

## How to Connect Iugu

1. In Alia, go to **Configurações** → **Integrações via API** and click **Novo**
2. Choose **Produção** (or **Teste** to try it out) and give the token a description, for example "Hay.chat"
3. Save. An administrator of your Iugu account has to approve the new token before it works
4. Copy the token straight away: Iugu shows it for one hour only
5. In the Hay.chat dashboard, go to **Integrations** → **Marketplace**
6. Find **Iugu** and click **Connect**
7. Paste the token into **API token** and save. Hay.chat checks it with Iugu and tells you if it was refused (wrong token, revoked, or not approved yet)

Iugu recommends replacing API tokens regularly. When you do, paste the new token here.

## What Hay.chat Can Do with Iugu

The integration gives the agent 9 tools.

### See what a customer owes

- Find a verified customer by their email and list their open and overdue invoices with the total owed, their recent paid, cancelled or refunded invoices, and their subscriptions
- If the email has invoices but no customer record in Iugu, the agent still finds the invoices sent to it
- Look up one subscription: active or suspended, plan, price, next renewal and its recent invoices
- Look up the invoices behind an order by the order number

### Send the boleto or Pix again

- For an unpaid invoice, send the Pix copy-paste code, the boleto's digitable line and PDF, and the link to the invoice page
- An invoice that already expired cannot be paid anymore. The agent offers a second copy instead (below), or hands the conversation to your team

### Issue a second copy with a new due date

- For a customer who lost the boleto or missed the due date, the agent issues a second copy (segunda via) of a pending or expired invoice with a new due date, at most 30 days ahead
- Iugu cancels the original invoice and creates a new one with the same items, late fees and discounts. Only the due date changes, and the old boleto or Pix stops working
- Expired invoices from a subscription or a carnê cannot be reissued by Iugu: the agent hands these to your team

### Refunds

- Refund an invoice paid by card, in full or in part, up to 180 days after payment
- Refund an invoice paid by Pix, in full only, up to 90 days after payment
- Never more than what is still refundable, and never twice for the same request. Within 10 minutes of a refund on an invoice, the agent does not send another one on it; after that, a further partial card refund is possible
- Check whether an invoice was refunded, and how much
- Iugu cannot refund boleto payments. The agent does not promise a refund for these and hands the conversation to your team, who return the money by bank transfer
- Your Iugu account needs available balance for a refund to go through

### Cancel a subscription

- Suspend a subscription so it stops generating invoices. Your team can reactivate it in Iugu later
- Remove a subscription for good, only when the customer clearly asks to cancel permanently
- Invoices issued before the cancellation stay open; the agent tells the customer about them

### What needs your approval

Refunds and subscription cancellations always wait for a person on your team to approve them under your action policy.

## Who Can See and Change Billing

The agent shares and changes billing only for the right customer:

- A customer's list of invoices and their subscriptions are shown only to a customer Hay.chat has already verified (for example a signed-in customer on your website) whose email or phone matches the one in Iugu, and only their own
- The Pix code or boleto of one unpaid invoice goes to that verified customer, or to someone who gives the email or phone the invoice was sent to
- A second copy, a refund or a cancellation is only done for the verified customer of that invoice or subscription. Someone who only types an email in the chat cannot trigger them: the agent hands these to your team

When the details do not match, the agent says so and shares nothing from the record. It never shares your internal notes, custom fields or invoice history logs from Iugu.

## Limits

- The agent cannot create invoices or customers, change plans, cancel a single invoice or reactivate a subscription. It hands these to your team
- The agent sends the boleto or Pix in the conversation. It does not trigger Iugu's own invoice emails
- Invoices paid outside Iugu (marked as "paga externamente") and boleto payments are not refunded by the agent
- Card refunds take time to show on the customer's statement, depending on their card issuer. The agent does not promise a date
- Only the Iugu account the token belongs to is connected. Marketplace sub-accounts are not covered
