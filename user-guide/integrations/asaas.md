---
layout: docs.njk
title: Asaas
description: Connect Asaas so your AI agent can show customers what they owe, send the second copy of a boleto or Pix, create charges and handle refunds within what was paid.
section: user-guide
---

## What is Asaas?

Asaas is a Brazilian billing platform used by service businesses (schools, gyms, clinics, agencies) to charge by Pix, boleto and card, and to run monthly subscriptions. Connecting Asaas to Hay.chat lets your AI agent answer "how much do I owe?", "send me the boleto again" or "where is my refund?" with what Asaas actually has.

## Before You Start

You need an Asaas account and permission to create API keys in it. Asaas has no "Connect" button for other apps, so you paste an API key.

To try the integration first, you can connect an Asaas sandbox account and turn on **Sandbox account**.

## How to Connect Asaas

1. In Asaas, go to **Integrações** → **Chaves de API** and create a key. Copy it straight away: Asaas shows it only once. A production key starts with `$aact_prod_`, a sandbox key with `$aact_hmlg_`
2. In the Hay.chat dashboard, go to **Integrations** → **Marketplace**
3. Find **Asaas** and click **Connect**
4. Paste the key into **API key**
5. If it is a sandbox key, turn on **Sandbox account**
6. Save. Hay.chat checks the key with Asaas and tells you if it was refused or belongs to the other environment

Asaas switches off keys that go unused for three months. If the agent starts saying Asaas is not connected, create a new key and paste it again.

## What Hay.chat Can Do with Asaas

The integration gives the agent 8 tools.

### See what a customer owes

- Find a verified customer by their own email, or by CPF or CNPJ
- List their open and overdue charges with the total owed, their recent paid or refunded charges, and their subscriptions with the next due date
- Look up one subscription: active or not, value, how often it charges, next due date and its latest charges

### Send the second copy (segunda via)

- For an unpaid charge, send the Pix copy-paste code, the boleto's digitable line and PDF, and the link to the invoice page
- An overdue boleto is sent only while the bank still accepts it. When it does not, the agent hands the conversation to your team so you can set a new due date

### Create a charge

- Create a Pix, boleto or card charge (or let the customer choose) for a customer already registered in Asaas, and send them the payment link
- The agent confirms the amount, due date and what it is for with the customer first. If you pass an order or booking reference, asking twice returns the same charge instead of a second one
- Every new charge waits for a person on your team to approve it while action approvals are on, whatever you set per category. The description the customer sees is limited to 100 characters

### Refunds

- Refund all or part of a charge paid by Pix or card, never more than what is still refundable, and never twice for the same request
- A boleto can only be refunded in full. Asaas gives a link where the payer enters the bank account the money goes to, so the agent starts a boleto refund only for the verified customer of that charge (or your team in the playground). For anyone else it hands the conversation to your team, who start the refund in Asaas and send the link to the payer
- Check each refund's status. A refund Asaas has not finished is reported as being processed: the agent does not tell the customer the money has arrived
- Refunds move money, so Hay.chat holds them for a person's approval under your action policy

## Who Can See Billing Details

The agent shares billing details only with the right customer:

- A customer's list of charges and their subscriptions are shown only to a customer Hay.chat has already verified (for example a signed-in customer on your website) whose email or phone matches the one in Asaas, and only their own
- The second copy of one charge (Pix code, boleto) goes to that verified customer, or to someone who gives the email or phone registered in Asaas for that charge

When the details do not match, the agent says so and shares nothing from the record.

## Limits

- The agent cannot change a due date, cancel or edit a charge or subscription, or register new customers. It hands these to your team
- The agent sends the second copy in the conversation. It does not trigger Asaas's own email or SMS notifications
- Charges marked as received in cash, or recovered through Asaas's debt collection (negativação), are not refunded by the agent: your team handles them
- Asaas keeps its fees when you refund, and a Pix refund right after the payment can fail if your Asaas balance is too low
