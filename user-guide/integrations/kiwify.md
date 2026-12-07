---
layout: docs.njk
title: Kiwify
description: Connect your Kiwify account so your AI agent can find a buyer's purchases, explain payment and product access, check subscriptions and Parcelado plans, answer product questions and refund a sale.
section: user-guide
---

## What is Kiwify?

Kiwify is a Brazilian platform for selling digital products: online courses, memberships, ebooks and events, paid by Pix, boleto or card. Connecting Kiwify to Hay.chat lets your AI agent see your real sales, so it can answer "did my payment go through?", "I can't get into the course" or "I want a refund" in the conversation.

## How to Connect Kiwify

1. In your Kiwify dashboard, go to **Apps** → **API** → **Criar API Key**
2. Copy the key's **client ID** and **client secret**, and your **account ID** from the same page. Keep the client secret private: it gives access to your sales
3. In the Hay.chat dashboard, go to **Integrations** → **Marketplace**, find **Kiwify** and click **Connect**
4. Paste the client ID, client secret and account ID, and save. Hay.chat checks them with Kiwify straight away

The key needs access to sales and products. Refunds need the refund permission, and Parcelado plans need the Parcelado permission; without them the agent tells the buyer it cannot do that and hands off.

Kiwify has no test mode: the agent always works with your real sales.

## What Hay.chat Can Do with Kiwify

The integration gives the agent 5 tools.

### Purchases and payment

- Find a buyer's purchases by email, phone or CPF/CNPJ: product, order code, status, payment method (Pix, boleto, card with brand and last 4 digits, installments), amount and date
- Open one purchase by the order code on the buyer's receipt
- Send the boleto link of a purchase that is still waiting for payment

The agent searches the last 90 days by default and can go back up to a year when the buyer mentions an older purchase.

### Product access

For each purchase the agent says whether the buyer should have access and which email it is tied to, so it can tell them to sign in to the members area with that email. For Parcelado plans this comes from Kiwify; for other purchases it follows the payment status (paid gives access, refunded or charged back removes it).

### Subscriptions and Parcelado

- For subscription products, the agent shows the charges: the last one paid and whether the latest renewal was refused
- For Parcelado plans, it shows the status, how many installments are paid and the next charge date

Kiwify's API does not say whether a subscription was cancelled or when it renews next, so the agent never states either. It cannot cancel a subscription: that stays with your team.

### Products

- List your products with prices, offers and subscription plans (frequency, price, free trial days), so the agent can answer "how much is the course?"

### Refunds

- **Refund a purchase** in full. Kiwify refunds the whole sale (there are no partial refunds), the buyer loses access to the product and Kiwify emails them
- Only paid purchases can be refunded. A purchase that is already refunded, has a refund in progress or has a chargeback is refused
- Boleto purchases are refunded by Pix, and only to a Pix key that is the buyer's own CPF/CNPJ, email or phone on the purchase. The person approving sees the key. For a random key or anyone else's key, the agent refunds nothing and hands the conversation to your team
- The agent never says the money has arrived. For card refunds, it explains that the card issuer decides when it shows on the statement

Refunds wait for a person to approve them by default. See [Action approvals](/docs/user-guide/action-approvals/).

## Privacy

The agent only shows a buyer their own purchases: the buyer must be verified in the conversation, or give the email or phone used at checkout, and it must match the purchase. A CPF/CNPJ alone is not enough, because it is printed on invoices and receipts: when the buyer gives one it must match too, but the email or phone is what proves who they are. CPF/CNPJ, phone number, address and card holder details are used to match the buyer but never shown in the conversation.

## Limits

- Kiwify allows 100 requests per minute per account. On a very busy account, a search may cover only part of the period; the agent then asks for the product or a narrower period
- The agent cannot cancel subscriptions, change products, manage affiliates or withdraw money
