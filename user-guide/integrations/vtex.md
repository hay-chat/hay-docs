---
layout: docs.njk
title: VTEX
description: Connect VTEX to Hay so your AI agent can find orders by number, email or CPF, track packages and invoices, cancel orders that are not invoiced yet, and check products and stock.
section: user-guide
---

## What is VTEX?

VTEX is an enterprise e-commerce platform used by many of the largest online stores in Brazil and Latin America. Connecting VTEX to Hay.chat gives your AI agent live access to your store's orders, invoices, tracking, customers, products and stock, so it can answer "where is my order?", "can I cancel?" and "is this in stock?" right inside the conversation.

## How to Connect VTEX

Hay.chat connects with a VTEX **application key** and **token**. Create one with only the permissions the agent needs:

1. In your VTEX admin, go to **Account settings** → **Roles** and create a new role, for example "Hay.chat support agent". Add these License Manager resources:

   | Product | Category | Resource | Why |
   |---|---|---|---|
   | OMS | OMS access | **View order** | Open orders, invoices and tracking |
   | OMS | OMS access | **List Orders** | Find a customer's orders by email or CPF |
   | OMS | OMS access | **Cancel order** | Cancel orders (leave out if the agent should never cancel) |
   | Checkout | CheckoutResources | **Orders Full Access** | Add notes to an order's history (leave out if you don't want notes) |
   | Dynamic Storage | Dynamic storage generic resources | **Read only documents** | Find customer profiles (CL), the customer's real email on an order, and list a customer's orders |
   | Logistics | Logistics access | **Logistics inventory read only** | Check stock per warehouse |

   Product search uses VTEX's public search and needs no extra permission. "Orders Full Access" also allows changing orders through other VTEX APIs; Hay.chat only uses it to add notes, but you can leave it out.

2. Click your profile picture in the top bar of the VTEX admin and go to **Account settings** → **API Keys** (called **Application Keys** in older admins). Generate a new key and give it the role from step 1. Copy the **key** and the **token**: VTEX shows the token only once.
3. In the Hay dashboard, go to **Integrations** → **Marketplace**, find **VTEX** and click **Connect**.
4. Enter your **Account name**: the first part of your admin address, for example `mystore` for `mystore.myvtex.com`.
5. Paste the **App key** and **App token**.
6. Save. Hay reads one order from your store to confirm the key works. If VTEX says the key lacks a permission, check the role from step 1.

In Advanced mode you can also choose the **API host** (`vtexcommercestable.com.br`, the default, or `myvtex.com`) and the **Stale tracking** thresholds.

## What Hay.chat Can Do with VTEX

The integration gives the agent 8 tools, one for each support task. It does not change your catalog, prices or customer data.

### Orders and customers

- Find a customer by email or CPF/CNPJ, with their profile and most recent orders, and list their order history
- Open an order by the number the customer has (for example `1234567890123-01`, or the short number `501456`): status, items, payment (including the boleto or Pix link of an unpaid order), delivery address and estimate
- Add an internal note to the order's history in VTEX. The customer does not see it.

Before showing or changing an order, the agent checks it belongs to the person asking: a verified customer sees only their own orders, and anyone else must give the email or phone used on the order. A CPF/CNPJ alone is not enough, because it is printed on invoices and boletos.

### Tracking and invoices

- See each invoice (nota fiscal number, key and link), the carrier, tracking number and link, the latest carrier update, and whether the package was delivered. Tracking that has not moved for longer than your **Stale tracking** thresholds is treated as stuck.

### Cancellations

- **Cancel an order** only before it is invoiced. Invoiced orders are pointed to a return instead, and orders already cancelled or waiting for a cancellation decision are left alone. Depending on your VTEX setup, VTEX cancels the order at once or records a cancellation request for the seller to accept; the agent tells the customer which one happened. VTEX's payment flow cancels or refunds the payment.

Cancellations wait for a person to approve them by default. See [Action approvals](/docs/user-guide/action-approvals/).

### Products and stock

- Search products by name, SKU id, RefId or EAN, with price, list price and availability on your storefront
- Check the available stock of a SKU in each warehouse

## Limits

- The agent cannot issue refunds, create return invoices, change items or change the delivery address. Those stay with your team in the VTEX admin.
- VTEX only returns orders from the last two years, and its order search takes a few minutes to include brand-new orders. Opening an order by its number works right away.
- An email with a `+` in it cannot be searched in VTEX's order list; the agent asks for the CPF or the order number instead.
- Stores on VTEX's PII data architecture are not supported yet.

Your agent uses these tools automatically: when a shopper asks "where is my order?" or "is this in stock?", the agent queries your VTEX store in real time and answers with actual data, handing the conversation to your team whenever a person needs to step in.
