---
layout: docs.njk
title: Hotmart
description: Connect your Hotmart producer account so your AI agent can find a buyer's purchases, explain the payment status, resend a boleto, refund within the guarantee, manage subscriptions and check Members Area access.
section: user-guide
---

## What is Hotmart?

Hotmart is a platform for selling digital products: online courses, memberships, ebooks and communities, paid by card, Pix, boleto and other local methods, with its own Members Area (Hotmart Club) to deliver the content. Connecting Hotmart to Hay.chat lets your AI agent see your real sales, so it can answer "did my payment go through?", "I lost my boleto", "I can't get into the course", "cancel my subscription" or "I want a refund" in the conversation.

## How to Connect Hotmart

1. In Hotmart, go to **Tools** → **Developer Credentials** (Ferramentas → Credenciais Developers) and click **Create credential**. Give it a name, leave the **Sandbox** box unchecked, and confirm
2. Hotmart shows three values: **Client ID**, **Client Secret** and **Basic**. Keep them private: they give access to your sales
3. In the Hay.chat dashboard, go to **Integrations** → **Marketplace**, find **Hotmart** and click **Connect**
4. Paste the Client ID, Client Secret and Basic token (with or without the word "Basic"), and save. Hay.chat checks them with Hotmart straight away
5. If you deliver your courses in the Members Area, fill in **Members Area courses** with each course's subdomain, separated by commas: for `my-course.club.hotmart.com`, enter `my-course`. Without it the agent can still answer about purchases and subscriptions, but not about course access

Use a credential of the account that is the **producer** of the products. A co-producer or affiliate account can read sales but Hotmart does not let it refund or cancel them.

To try the integration with Hotmart's fictional data first, create a credential with the **Sandbox** type and turn on **Sandbox credential** in the plugin's Advanced settings.

## What Hay.chat Can Do with Hotmart

The integration gives the agent 8 tools.

### Purchases and payment

- Find a buyer's purchases: product, transaction code (HP…), status, amount, payment method (card, Pix, boleto, PayPal…), instalments and date
- Open one purchase by the transaction code in the buyer's Hotmart email
- Explain every status in plain words: paid, waiting for payment, boleto issued, under review, expired, cancelled, refunded, chargeback or complaint open
- Show whether the guarantee is still open and until when, so the agent knows whether a refund is still possible

### Boleto and Pix

- **Send a new boleto** for a boleto purchase that is not paid yet, also when the old one expired
- Hotmart's API does not return the Pix code. For an unpaid Pix purchase the agent points the buyer to the email Hotmart sent when they placed the order

### Refunds

- **Refund a purchase** in full while its guarantee is open. Hotmart refunds the whole transaction (there are no partial refunds) and the buyer loses access to the product
- The agent checks before asking Hotmart: purchases that are already refunded, not paid, under a chargeback or complaint, or past the guarantee date are refused with the reason. Purchases paid by SEPA or BACS direct debit must be refunded by the buyer's bank
- When Hotmart itself refuses (guarantee over, free-trial purchase, a refund already requested), the agent tells the buyer why instead of retrying
- The agent never says the money has arrived: when it shows depends on the payment method and the buyer's bank or card issuer

### Subscriptions

- Show the buyer's subscriptions: product, plan, status (active, payment late, cancelled), price, next charge date and the last payments. For a cancelled subscription the agent says until when the buyer keeps access
- **Cancel a subscription**: no further charges, access continues until the end of the period already paid. Cancelling does not refund anything
- **Reactivate a cancelled subscription**: Hotmart emails the subscriber a link valid for 3 days, and the subscription only restarts when they accept. It does not charge right away unless your playbook asks for it

### Members Area (Hotmart Club)

- Check whether the buyer is enrolled in your course and whether their access is active or blocked (and why: refund, overdue subscription, blocked by you)
- Show their progress (lessons completed of total), first and last access, and the next lessons they have not finished

Refunds, subscription cancellations and reactivations wait for a person to approve them by default. See [Action approvals](/docs/user-guide/action-approvals/).

## Privacy

The agent only shows a buyer their own data. Lists of purchases, subscriptions and course access are only looked up for a buyer who is verified in the conversation. A buyer who is not verified can still be helped with one purchase or subscription when they give its transaction code and the email or phone they bought with, and it matches. Hotmart's fees, the buyer's documents and address are never shown in the conversation.

## Limits

- Hotmart allows 500 requests per minute per account. A full search of one buyer's purchases takes about 17 requests (one per payment status)
- Members Area checks only cover the courses whose subdomains you entered in the settings
- The agent cannot change prices, create coupons, change a subscription's plan or billing day, manage affiliates or withdraw money
- Webhooks are not used: the agent reads Hotmart live during the conversation
