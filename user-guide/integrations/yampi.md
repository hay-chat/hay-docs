---
layout: docs.njk
title: Yampi
description: Connect your Yampi store so your AI agent can find orders by number, email or CPF, resend Pix codes and boletos, track deliveries, recover abandoned carts, cancel undispatched orders and refund card payments.
section: user-guide
---

## What is Yampi?

Yampi is a Brazilian checkout and online store platform. Connecting your Yampi store to Hay.chat lets your AI agent see your real orders, payments, deliveries, abandoned carts and stock, so it can answer "where is my order?", "I lost my boleto" or "is it in stock?" in the conversation, without anyone opening the Yampi admin.

## How to Connect Yampi

1. In the Yampi admin, open **Perfil → Credenciais de API** (top right) and keep the page open. You will copy the **User Token** and the **User Secret Key** from there.
2. In the Hay.chat dashboard, go to **Integrations** → **Marketplace**.
3. Find **Yampi** and click **Connect**.
4. Fill in your **Store alias**: the short identifier of your store in Yampi (for example `minha-loja`).
5. Paste the **User Token** and the **User Secret Key**. Both are stored encrypted.
6. Save. Hay.chat checks the credentials with Yampi and reads one order to confirm it can reach the store. If the alias is wrong, it tells you which store aliases those credentials can reach.

Use the credentials of the store owner, or of a Yampi user who can see orders, customers and products: the agent can do whatever that user can.

The credentials do not expire, but **Yampi renews them whenever that user changes their password**. If the agent starts saying it cannot reach the store, copy the new pair from **Perfil → Credenciais de API** and paste it again.

## What Hay.chat Can Do with Yampi

The integration gives the agent 12 tools. It only opens an order after the customer gives the email or phone used on it (or when Hay.chat has already verified who they are), and it only shows a customer their own orders and carts. There is no store-wide order search.

### Orders, customers and tracking

- Find a customer by email or CPF/CNPJ, with their latest orders
- Look up an order by the number the customer sees: status and status history, items, totals, payment and delivery address
- Show the tracking code, the tracking link, the estimated delivery date and the carrier's delivery events

### Payments: Pix, boleto and card

- Tell the customer whether the order is paid, still waiting for payment, or why a card payment was refused
- Resend the **Pix copy-and-paste code** or the **boleto link and barcode** of an order still waiting for payment, and say when the Pix has expired or the boleto is overdue

### Abandoned carts

- Find a customer's abandoned checkout and send them a link that reopens the cart so they can finish buying (for example after a refused card)

### Cancellations and address changes

- **Cancel an order** that has not been dispatched: no tracking code, no shipping label, not delivered, and still awaiting payment, paid or being prepared
- **Change the delivery address** of an order that has not been dispatched (not for store pickup). The shipping cost is not recalculated.
- Add an internal comment to the order so your team can see what was agreed

Cancelling an order does not, by itself, refund the customer. The agent tells them the money is handled separately.

### Card refunds

- **Refund a credit card payment in full.** Yampi's API can only refund a card payment as a whole; it cannot make partial refunds or refund Pix, boleto or bank deposit payments. For those, the agent tells the customer your team will handle the refund, and you refund it in the Yampi admin or your payment gateway.

Cancellations and refunds wait for a person to approve them by default. See [Action approvals](/docs/user-guide/action-approvals/).

### Products and stock

- Search your active products by name, with the price of each variant (including sale prices) and whether it is in stock
- Check the units available for a product or SKU and how many days it takes to ship

## Limits

- The agent cannot search customers by phone; it asks for the email, the CPF or the order number.
- It does not mark orders as paid, shipped or delivered, create tracking events, give coupons or edit products.
- Yampi limits how many requests an integration can make per minute. On a very busy store the agent may occasionally ask the customer to wait a moment.
