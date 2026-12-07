---
layout: docs.njk
title: Bling
description: Connect your Bling ERP account so your AI agent can find a customer's orders from any store or marketplace, share the invoice (NF-e), track the shipment and answer stock questions.
section: user-guide
---

## What is Bling?

Bling is a Brazilian ERP for small and medium businesses. It brings together the orders from your online store and the marketplaces you sell on (Mercado Livre, Shopee, Amazon and others), issues your invoices (NF-e) and keeps track of shipments and stock. Connecting it to Hay.chat lets your AI agent look all of that up in the conversation, so a customer gets an answer without waiting for your team.

## How to Connect Bling

1. Go to **Integrations** → **Marketplace** in the Hay.chat dashboard
2. Find **Bling** and click **Connect**
3. Click **Connect with Bling**, sign in to your Bling account and approve the Hay.chat app

Sign in with a Bling user who can approve apps (usually the account administrator). The connection is renewed automatically. It ends if you remove the app in Bling under **Central de Extensões** → **Minhas instalações**.

## What Hay.chat Can Do with Bling

The integration gives the agent 8 tools.

### Find a customer's orders

- List a customer's orders by their email, phone or CPF/CNPJ, most recent first
- Each order shows its number in your store or marketplace, the date, the total, its status and the sales channel it came from
- This only runs for a customer whose identity is verified, and only returns their own orders

### Look up an order

- Open an order by the number the customer has: the number from your online store, the marketplace order number (for example a Mercado Livre sale) or the Bling number
- See the status, sales channel, items, totals, installments, carrier, delivery address, tracking codes and invoice
- The customer must be verified, or give the email or phone used on the order, before anything is shared. A CPF/CNPJ alone is not enough, because it is printed on invoices and boletos; when the customer gives one it is checked as well
- If the number looks like a marketplace order that is not in Bling, the agent tells the customer how to get help on that marketplace

### Track the delivery

- See each package's shipping service, tracking code and link, and its tracking status (posted, in transit, delivered, waiting for pickup, delayed)
- A shipped order that has not been delivered after more than **Stale tracking (days)** (default 5) is flagged as stuck, so the agent can apologise and offer a hand-off

### Send the invoice (NF-e)

- Get the NF-e of an order, or find one by its number or access key
- The agent shares the DANFE link only once the invoice is authorized by SEFAZ, and explains when it is still pending or was rejected

### Products and stock

- Search your active products by name, SKU or barcode
- See the price and the stock available after reservations. Cost prices are never shown

### Customer details

- Show the verified customer the name, email, phones and main address on file
- Update their phone, mobile or main address. Email, name and CPF/CNPJ are not changed, and orders already placed keep their delivery address

### Internal order notes

- Add a note to an order (for example "customer reports the box arrived damaged") in the order's internal observations, where your team sees it. Earlier notes are kept and the customer does not see them

## What the Agent Does Not Do

The agent does not cancel orders, change an order's status, issue or cancel invoices, move stock or refund payments. Those changes trigger your own Bling automations, so they stay with your team.

## Limits

Bling allows 3 requests per second per account, shared with every other app connected to your Bling. The agent spaces its requests and waits when Bling asks it to, so a busy day may make some answers take a few seconds longer.
