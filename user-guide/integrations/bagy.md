---
layout: docs.njk
title: Bagy
description: Connect a Bagy store so your AI agent can find a customer and their orders, explain order status, payment and tracking, answer product price and stock questions, and cancel orders that have not shipped.
section: user-guide
---

## What is Bagy?

Bagy is a Brazilian e-commerce platform for small stores, part of the LWSA group. Connecting your store to Hay.chat lets your AI agent see real orders, payments, shipments and stock, so it can answer "where is my order?" or "do you have this in size 38?" in the conversation.

## How to Connect Bagy

1. In your Bagy admin, go to **Meus aplicativos** → **Instalar novos aplicativos**, find **Hay.chat** and install it
2. Back in **Meus aplicativos**, find Hay.chat and click **Acessar**. Copy the code shown there
3. In the Hay.chat dashboard, go to **Integrations** → **Marketplace**, find **Bagy** and click **Connect**
4. Enter your store's **platform address**, the one ending in `.commercesuite.com.br` (for example `https://minhaloja.commercesuite.com.br`), and paste the **authorization code**, then save

Use the `commercesuite.com.br` address even if your store runs on its own domain. If you don't know it, Bagy's support can tell you. Hay.chat sends its Bagy app key only to servers the platform runs, never to an address on a domain someone else controls.

Hay.chat checks the code with your store when you save. It renews the access to your store by itself, so there is nothing to refresh by hand. If Bagy stops accepting it (for example after you uninstall and reinstall the app), the agent tells customers it cannot look up orders and hands them to your team: copy the new code from **Meus aplicativos** and paste it again.

## What Hay.chat Can Do with Bagy

The integration gives the agent 5 tools. There is no store-wide order browsing, and the agent cannot edit products, customers or order details.

### Customers and orders

- Find a customer by email or CPF/CNPJ (not by phone), with their most recent orders, and list their full order history. This only works for a customer who is verified in the conversation, and only for their own account. The CPF/CNPJ is shown masked.
- Open an order by the number the customer sees: status, items, totals, payment (method, paid or not, and the store's payment link for an unpaid order), shipping and delivery address.
- Track an order: carrier, tracking code and link, shipping date, estimated delivery and whether it was delivered.

Before the agent shows an order, the customer must be verified in the conversation, or give the email or phone used on the order. A CPF alone never opens an order: if the customer also gives one, it must match too. Your internal order notes are never shown to customers.

### Cancellations

- **Cancel an order** only while it has not left the store: no tracking code, no shipping date, and a status that does not say it was sent, delivered or closed.
- Only a customer who is verified in the conversation and placed the order (or your team) can have it cancelled. An email, phone or CPF typed in the chat is not enough; the agent hands those requests to your team.
- Paid orders need an explicit confirmation, and the agent never says the money was returned: refunds are made by your team through your payment provider.

Cancellations wait for a person to approve them by default. See [Action approvals](/docs/user-guide/action-approvals/).

### Products and stock

- Search products by name, reference or barcode (EAN), with price, running promotion and stock
- For products with variants (colour, size…), each variant's price and stock, or just the one the customer asked about ("azul 38")

Products hidden from your storefront are never offered, and cost prices are never shown.

## Limits

- Bagy allows 180 requests per minute and 10,000 per day per store (50,000 for corporate stores). Busy stores share this with their other apps.
- Customers cannot be looked up by phone; the agent asks for the email, CPF or order number.
- The agent cannot change addresses, issue refunds or coupons, add notes or move orders between statuses.
