---
layout: docs.njk
title: Eduzz
description: Connect your Eduzz account so your AI agent can find a buyer's purchases, explain payment and refund status, check subscriptions and the next charge, send the change-card email, cancel a subscription and answer product questions.
section: user-guide
---

## What is Eduzz?

Eduzz is a Brazilian platform for selling digital products: online courses, ebooks, memberships and events, paid by Pix, boleto or card. Connecting Eduzz to Hay.chat lets your AI agent see your real sales and subscriptions, so it can answer "did my payment go through?", "when is my next charge?" or "I want to cancel" in the conversation.

## How to Connect Eduzz

1. Go to [console.eduzz.com](https://console.eduzz.com) and sign in with your Eduzz producer account
2. Open **Meus Aplicativos** and click **Novo Aplicativo**
3. Fill in the required fields and select these scopes: sales read (`myeduzz_sales_read`), subscriptions read (`myeduzz_subscriptions_read`), subscriptions write (`myeduzz_subscriptions_write`) and products read (`myeduzz_products_read`)
4. Click **Criar Aplicativo** and copy the **Client ID** and **Client Secret**. Eduzz shows the secret only once; keep it private, it gives access to your sales
5. In the Hay.chat dashboard, go to **Integrations** → **Marketplace**, find **Eduzz** and click **Connect**
6. Paste the client ID and client secret, and save. Hay.chat checks them with Eduzz straight away

Create an app used only by Hay.chat. Eduzz allows one active session per app, so sharing the app with another tool would make them sign each other out.

Without the subscriptions write scope, the agent can still look things up but cannot cancel subscriptions or send the change-card email.

Eduzz has no test mode: the agent always works with your real sales.

## What Hay.chat Can Do with Eduzz

The integration gives the agent 6 tools.

### Purchases and payment

- Find a buyer's purchases by email or CPF/CNPJ: product, sale number, status, payment method (Pix, boleto, card brand and installments), amount and date
- Open one purchase by the sale number on the buyer's purchase email
- Send the payment link (checkout, boleto or Pix) of a purchase that is still waiting for payment

The agent searches the last year by default and can go further back when the buyer mentions an older purchase.

### Refunds

Eduzz's API does not allow refunds, so the agent cannot refund a sale. It can tell the buyer:

- Whether a refund was already requested (with the date) or completed
- How many days ago the purchase was paid, so your team can check it against your guarantee period

When a buyer asks for their money back, the agent hands the conversation to your team, who refund it in Eduzz.

### Subscriptions

- Show the buyer's subscriptions: status (active, late, defaulted, suspended, cancelled, finished), price and frequency, payment method, next charge date and the latest invoices
- For a cancelled subscription, show the date access ends
- **Send the change-card email:** Eduzz emails the subscriber a link to change the card their subscription is charged to, for a declined or expired card
- **Cancel a subscription** so it is not charged again. Cancelling does not refund anything. If the buyer has more than one subscription, the agent asks which one

Sending the change-card email and cancelling only work for a buyer who is verified in the conversation and is the subscriber; for anyone else the agent hands off to your team. Cancellations also wait for a person to approve them by default. See [Action approvals](/docs/user-guide/action-approvals/).

### Products

- List your products with price, one-time or subscription, and accepted payment methods (Pix, boleto, card)
- For a product the buyer asks about by name, show its offers with prices and checkout links

## Privacy

The agent only shows a buyer their own purchases and subscriptions: the buyer must be verified in the conversation, or give the email or phone used at checkout, and it must match. A CPF/CNPJ alone is never enough, because it is printed on invoices and boletos; if the buyer also gives one, it must match too. CPF/CNPJ, phone numbers and addresses are used to match the buyer but never shown in the conversation.

## Limits

- Eduzz allows 30 sales requests per minute per account. A buyer with many purchases sees the newest ones; the agent can narrow by product or status
- The agent cannot refund sales, change prices or products, manage affiliates or withdraw money
