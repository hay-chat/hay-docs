---
layout: docs.njk
title: Wake Commerce
description: Connect your Wake Commerce store so your AI agent can find orders, explain their status, payment, tracking and invoice, and check products, prices and stock.
section: user-guide
---

## What is Wake Commerce?

Wake Commerce (formerly Fbits, part of LWSA) is a Brazilian e-commerce platform for mid-sized and large stores. Connecting your store to Hay.chat lets your AI agent see your real orders, payments, shipments, invoices and catalog, so it can answer "where is my order?", "has my payment gone through?", "can you send me the nota fiscal?" or "do you have this in size 39?" in the conversation.

The integration only reads. The agent cannot change, cancel or refund an order in Wake.

## How to Connect Wake Commerce

1. In your Wake Commerce admin, open **Configurações** → **Integrações** → **Tokens**
2. Click **Adicionar Token** and name it "Hay.chat"
3. Tick read access to **Pedidos** (orders, including status and tracking), **Usuários** (customers) and **Produtos** (products). Ticking **Formas de Pagamento** as well lets the agent name the payment method
4. Optionally add your email as **Responsável Técnico**, so Wake tells you about API changes
5. Save and copy the token
6. In the Hay.chat dashboard, go to **Integrations** → **Marketplace**, find **Wake Commerce** and click **Connect**
7. Paste the token into **API token** and save. Hay.chat checks it right away and tells you what to fix if Wake refuses it

The token does not expire. To disconnect, delete it in **Configurações** → **Integrações** → **Tokens**.

## What Hay.chat Can Do with Wake Commerce

The integration gives the agent 5 tools. The agent only opens an order after the customer proves it is theirs, and it cannot browse all your store's orders.

### Orders, tracking and invoices

- Look up an order by the number the customer sees, once the customer's email or phone matches the order (customers verified by your website skip this step). A CPF/CNPJ alone is not enough, because it is printed on invoices and boletos; when the customer gives one it is checked as well
- Explain the order status using the status names you set up in Wake, with the status history
- Show items and their options (size, colour), totals, discount and coupon, payment method, installments and card brand
- Send the boleto link or Pix code again while the order is still waiting for payment
- Show the shipping method, delivery time and delivery address
- Give the carrier, tracking code and tracking link, the shipped and delivered dates and the estimated delivery date
- Share the nota fiscal: number, series, access key and link
- Notice when a shipment left more than 5 days ago and is still not delivered (changeable in the Advanced settings)
- Show order notes you marked as public. Internal notes stay with your team

### Customers

- Find the customer's account by email, with their recent orders, and list their order history. The agent only does this for a customer your website or channel has verified, and only for that customer's own email. Wake can also search customers by CPF, but the agent does not, because a CPF does not prove who someone is

### Products and stock

- Search products by name or SKU, with the selling price, the original price when on sale, stock across your distribution centres, pre-order availability, the product link and each variation

## Limits

- Wake allows 120 requests per minute for each group of endpoints (orders, products, customers) and blocks the token for an hour if an app keeps going over. When Wake is busy, the agent asks the customer to wait a moment instead of retrying
- Wake's API has no product name search, so the agent searches the first 200 items of your catalog by name. In a larger catalog, ask customers for the product link or SKU
- Order statuses are named by each store, so the agent works out "paid", "shipped" and "delivered" from the payment date and the tracking you record, not from the status name
- Carrier events are not available through Wake: the agent gives the tracking code and link so the customer can check the carrier's site
- The agent cannot cancel orders, issue refunds, change addresses, add notes or edit products
