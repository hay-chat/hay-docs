---
layout: docs.njk
title: PayPal
description: Connect PayPal so your AI agent can find a customer's payment, say whether it was refunded or disputed, refund within what was paid, resend an unpaid payment link and send invoices.
section: user-guide
---

## What is PayPal?

PayPal lets your customers pay with their PayPal account, a card, Venmo or Pay Later. Connecting PayPal to Hay.chat lets your AI agent answer "did my payment go through?", "where is my refund?" or "can you send me the invoice again?" with what PayPal actually has.

## Before You Start

You need a PayPal **business** account and access to the PayPal developer dashboard with it. PayPal has no "Connect" button for apps like Hay.chat, so you create a small app in your own PayPal account and paste its credentials.

To try the integration first, you can use a sandbox app and turn on **Sandbox app**.

## How to Connect PayPal

1. Go to [developer.paypal.com](https://developer.paypal.com) and log in with your PayPal business account
2. Open **Apps & Credentials**, choose the **Live** tab (or **Sandbox** to test) and click **Create App**. Give it a name such as "Hay.chat support"
3. In the app's **Features**, turn on **Transaction search**, **Invoicing** and **Customer disputes**. Accepting payments and refunds are on by default
4. Copy the app's **Client ID** and **Secret**
5. In the Hay.chat dashboard, go to **Integrations** → **Marketplace**
6. Find **PayPal** and click **Connect**
7. Paste the **Client ID** and **Secret**
8. If they come from the Sandbox tab, turn on **Sandbox app**
9. Save. Hay.chat checks the credentials with PayPal and tells you if they were refused

A feature you turn on in the developer dashboard can take a few minutes to apply. If you rotate the secret in PayPal, paste the new one in Hay.chat.

## What Hay.chat Can Do with PayPal

The integration gives the agent 7 tools.

### Find a payment

- Look a payment up by the **Transaction ID** on the customer's PayPal receipt, or by the PayPal order id from your store
- Find it by your store's order number (for example `1042` also finds `WC-1042`), searching the last 90 days
- Find a customer's payments by their PayPal email, but only for a customer Hay.chat has already verified (for example a signed-in customer on your website) asking about their own email
- See its status (pending, paid, partly or fully refunded, in dispute, failed), the amount, what was refunded and what can still be refunded

New payments can take up to 3 hours to show up when searching by order number or email. Looking them up by Transaction ID works straight away.

### Refunds

- Refund all or part of a payment, never more than what is still refundable, and never twice for the same request
- Check each refund's status. A refund PayPal has not completed yet is reported as being processed: the agent does not tell the customer the money has arrived
- Refunds move money, so Hay.chat holds them for a person's approval under your action policy
- The agent does not refund a payment with an open dispute or chargeback: it hands it to your team

### Disputes

- Check a dispute or chargeback by its id (`PP-D-…`) or by the payment: status, reason, stage, amount, response due dates and outcome
- The agent only reads disputes. Accepting a claim, making an offer or sending evidence stays with your team in PayPal's Resolution Center

### Payment links and invoices

- Resend the payment link of an unpaid PayPal order or invoice, only after the email or phone the customer gives matches the one on it
- Send a new PayPal invoice the customer can pay by PayPal or card. The agent confirms the amount, what it is for and the email first. If you pass an order or booking number, asking twice returns the same open invoice instead of a second one (its link is only shown to you or to the verified customer it was sent to). The amount is chosen in the conversation, so Hay.chat holds every new invoice for a person's approval under your action policy

## Limits

- Payments made through older PayPal integrations can be looked up, but the agent only refunds them when PayPal tells it how much was already refunded. Otherwise it hands them to your team
- The agent cannot cancel or edit an invoice, cancel a subscription, capture an authorised payment or add tracking numbers
- Searching by order number or email covers up to about six months. For older payments, ask the customer for the Transaction ID on their receipt
- PayPal decides how fees are handled on a refund, and when a card refund shows on the customer's statement depends on their bank
