---
layout: docs.njk
title: Omie
description: Connect Omie ERP so your AI agent can find a customer, give the status of their orders, share the nota fiscal (DANFE and XML), send the boleto of an open bill again and check prices and stock.
section: user-guide
---

## What is Omie?

Omie is a Brazilian ERP for small and medium companies: sales orders, notas fiscais (NF-e), accounts receivable and boletos, and stock in one place. Connecting it to Hay.chat lets your AI agent answer the questions customers ask most, from the same data your team uses: "where is my order?", "can you send me the nota fiscal?", "I lost my boleto", "do you have this in stock?".

## Before you start

- **You need to be an administrator** in Omie. Only administrators can see the integration keys.
- **Your Omie app needs API access.** If Omie says the API add-on is not contracted or not active, enable it in Omie first.
- Trial and FIT apps have small API limits in Omie (60 requests a minute and 100 or 500 a day). A busy store on those plans may see the agent ask the customer to wait.

## How to Connect Omie

**1. Copy the keys from Omie**

1. Log in to Omie. The **Meus Aplicativos** screen opens
2. On your company's card, click the **gear** and choose **Resumo do App**
3. Scroll to the bottom, to **Chave de Integração (API)**
4. Copy the **App Key**, then click **Exibir** and copy the **App Secret**

You can also find them in Omie's **Developer** area, under **Aplicativos**.

**2. Connect it in Hay.chat**

1. Go to **Integrations** → **Marketplace** in the Hay.chat dashboard
2. Find **Omie** and click **Connect**
3. Paste the **App Key** and the **App Secret**
4. Save. Hay.chat checks the keys with Omie straight away

If you generate a new key in Omie (**Gerar nova chave de acesso**), the old one stops working: paste the new App Secret in Hay.chat.

## What Hay.chat Can Do with Omie

The integration gives the agent 6 tools. They only read from Omie: the agent never changes anything in your ERP.

### Find the customer

- Find the customer's registration by CPF or CNPJ, or by their email or phone
- Show the details you have on file (name, emails, phones and address). The CPF or CNPJ is masked

The CPF or CNPJ is the most reliable way to find a customer. Omie cannot search customers by email or phone, so those searches only look through your most recent customers; if nothing is found, the agent asks for the CPF or CNPJ.

### Orders

- List a customer's sales orders, newest first, with status (open, invoiced, cancelled, returned) and the billing step your team uses in Omie (for example "Separar Estoque")
- Open an order by its number: items, totals, installments and payment method, expected billing date, and the carrier's tracking code and link

### Notas fiscais (NF-e)

- Find the NF-e by its number, or by the order number
- See its status (issued, cancelled, denied), number, series and access key (chave de acesso)
- Share the **DANFE** link and the Omie portal link, where the customer can also download the **XML**

### Bills and boletos

- List what the customer still has to pay: amount, due date and whether it is overdue
- Send the **boleto** link and barcode again for open bills that already have a boleto. Omie's boleto links expire after 24 hours, so the agent shares them in the conversation
- On request, also list paid and cancelled bills

### Products and stock

- Find products by barcode, code (SKU) or part of the name
- See the sale price and today's stock, how much is reserved and how much is in open orders. Cost prices are never shown

## Privacy

Customer details, order lists and bills are only shown to a customer whose identity Hay.chat has verified, and only their own: the email or phone on their Omie registration must match. To open a single order or nota fiscal, an unverified customer must give the email or phone on their Omie registration.

## Limits

- The agent does not create, change, cancel or invoice orders, does not issue, extend or cancel boletos, does not create Pix charges and does not change stock. Those stay with your team
- Omie answers the same question only once a minute and blocks requests for 30 minutes after repeated errors. Hay.chat remembers recent answers and slows down before that happens; if Omie still refuses, the agent tells the customer and hands the conversation to your team
- Omie gives the tracking code and link, not each carrier scan; the agent shares the link for the full history
