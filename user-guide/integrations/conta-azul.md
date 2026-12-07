---
layout: docs.njk
title: Conta Azul
description: Connect your Conta Azul account so your AI agent can look up a customer's sales, tell them what they owe, send the boleto or Pix link and answer product and service questions.
section: user-guide
---

## What is Conta Azul?

Conta Azul is a Brazilian finance and management system (ERP) for small businesses. It keeps your customers, your sales, the money you have to receive (with boleto and Pix charges) and your catalog of products and services. Connecting it to Hay.chat lets your AI agent look all of that up in the conversation, so a customer asking "did my payment go through?" or "can you send me the boleto again?" gets an answer without waiting for your team.

## How to Connect Conta Azul

1. Go to **Integrations** → **Marketplace** in the Hay.chat dashboard
2. Find **Conta Azul** and click **Connect**
3. Click **Connect with Conta Azul**, sign in to Conta Azul with the company you want to connect and click **Autorizar acesso**

Sign in with an administrator user of the company. If you manage several companies (CNPJs), each one is connected separately: the authorization only covers the company you were signed in to. The connection is renewed automatically. It ends if you or Conta Azul's support revoke Hay.chat's access, and then you connect again.

## What Hay.chat Can Do with Conta Azul

The integration gives the agent 5 tools. All of them only read: the agent never changes anything in your Conta Azul.

### Find the customer

- Find the customer's record by their CPF/CNPJ, email or phone
- See their name, emails, phones and city, and the last 4 digits of the CPF/CNPJ to confirm it is them
- This only runs for a customer whose identity is verified, and only returns their own record

### List a customer's sales

- List the customer's sales, newest first, with the sale number, date, total and status (in progress, approved, invoiced, cancelled, quote)
- Show only open, invoiced or cancelled sales when the customer asks about those
- Only for a verified customer, and only their own sales

### Look up a sale

- Open a sale by the number the customer has
- See its status, what is still pending, the items with their prices, the totals, the payment method and the installments
- For each installment still to be paid, get the boleto, Pix or payment link you issued in Conta Azul
- The customer must be verified, or give the email or phone you have on file for them, before anything is shared. A CPF/CNPJ alone is never enough, because it is printed on invoices and boletos; if the customer also gives one, it must match too

### Charges and payment links

- List what the customer owes: open and overdue charges, with due date and amount
- Check whether a payment was received, including partial payments
- Send the boleto, Pix or payment link again, when one was issued for that charge in Conta Azul
- By default the agent looks at charges due from 6 months ago to 6 months ahead, and can look at another period of up to a year
- Only for a verified customer, and only their own charges

### Products and services

- Search your active products and services by name, SKU or barcode
- See the price, and the stock for products. Cost prices are never shown

## What the Agent Does Not Do

The agent does not create or change sales, issue, cancel or settle charges, record payments, edit customer records or issue invoices. A link is only sent when you already issued the charge in Conta Azul; the agent cannot create a new boleto or Pix.

## Limits

- Conta Azul allows 600 requests per minute (10 per second) for each connected company, shared with every other app connected to it. The agent spaces its requests, so on a busy day some answers may take a few seconds longer.
- Only charges you issued through Conta Azul (boleto, Pix or payment link) have a link the agent can send.
