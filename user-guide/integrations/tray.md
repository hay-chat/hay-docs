---
layout: docs.njk
title: Tray
description: Connect a Tray store so your AI agent can find orders by number, email or CPF, track shipments, cancel orders that have not shipped, update order statuses and answer product and stock questions.
section: user-guide
---

## What is Tray?

Tray (Tray Commerce) is a Brazilian e-commerce platform. Connecting your store to Hay.chat lets your AI agent see real orders, payments, shipments and stock, so it can answer "where is my order?" or "do you have this in size 38?" in the conversation.

## How to Connect Tray

1. In your Tray admin, go to **Meus aplicativos** → **Instalar novos aplicativos**, find **Hay.chat** and install it
2. Back in **Meus aplicativos**, find Hay.chat and click **Acessar**. Copy the code shown there
3. In the Hay.chat dashboard, go to **Integrations** → **Marketplace**, find **Tray** and click **Connect**
4. Enter your store's **Tray address**, the one ending in `.commercesuite.com.br` (for example `https://minhaloja.commercesuite.com.br`), and paste the **authorization code**, then save

Use the `commercesuite.com.br` address even if your store runs on its own domain. Hay.chat sends its Tray app key only to servers Tray runs, never to an address on a domain someone else controls.

Hay.chat checks the code with your store when you save. It renews the access to your store by itself, so there is nothing to refresh by hand. If Tray stops accepting it (for example after you uninstall and reinstall the app), the agent tells customers it cannot look up orders and hands them to your team: copy the new code from **Meus aplicativos** and paste it again.

## What Hay.chat Can Do with Tray

The integration gives the agent 9 tools. There is no store-wide order browsing, and the agent cannot edit products or customers.

### Orders, customers and tracking

- Find a customer by email or CPF/CNPJ (not by phone), with their recent orders and full order history
- Open an order by the number the customer sees: items, totals, payment, shipping and delivery address. For an unpaid order it can share the store's payment link
- Track an order: carrier, tracking code and link, shipping date, estimated delivery and whether it was delivered
- Add an internal note to an order for your team

Before the agent shows or tracks an order, the customer must be verified in the conversation, or give the email or phone used on the order. To cancel an order or add a note to it, that is not enough: only a customer who is verified in the conversation and placed the order (or your team) can do it. An email or phone typed in the chat is not enough; the agent hands those requests to your team.

### Cancellations and status changes

- **Cancel an order** only while it has not left the store: no tracking code, no shipping date, and a status that does not say it was sent or delivered. Paid orders need an explicit confirmation, and the agent never says the money was returned: refunds are made by your team through your payment provider.
- **Change an order's status** to another of your own statuses, by name (for example "A ENVIAR"). Only your team can do this, never on a customer's request, and it always waits for a person's approval. Cancelling always goes through the cancel tool and its checks.

The agent writes a note on the order each time it cancels it or changes its status.

### Products and stock

- Search products by name, reference or barcode (EAN), with price, running promotion and stock
- Open a product with each variant (colour, size…) and its own stock

Products hidden from your storefront are never offered.

Cancellations and status changes wait for a person to approve them by default. See [Action approvals](/docs/user-guide/action-approvals/).

## Limits

- Tray allows 180 requests per minute and 10,000 per day per store (50,000 for corporate stores). Busy stores share this with their other apps.
- Customers cannot be looked up by phone; the agent asks for the email, CPF or order number.
- Shipping addresses cannot be changed through Tray's API, and the agent cannot issue refunds or coupons.
