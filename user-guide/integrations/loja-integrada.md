---
layout: docs.njk
title: Loja Integrada
description: Connect your Loja Integrada store so your AI agent can find orders, explain their status and tracking, check products and stock, and cancel orders that have not shipped.
section: user-guide
---

## What is Loja Integrada?

Loja Integrada is a Brazilian e-commerce platform used by tens of thousands of small and medium stores. Connecting your store to Hay.chat lets your AI agent see your real orders, payments, shipments and catalog, so it can answer "where is my order?", "has my payment gone through?" or "do you have this in size M?" in the conversation.

## How to Connect Loja Integrada

You need a paid Loja Integrada plan: the free plan cannot create API keys.

1. In your Loja Integrada panel, open **Configurações** → **Chave para API**
2. Click **Cadastrar nova chave**, name it "Hay.chat" and click **Cadastrar**
3. Copy the key
4. In the Hay.chat dashboard, go to **Integrations** → **Marketplace**, find **Loja Integrada** and click **Connect**
5. Paste the key into **Store API key** and save. Hay.chat checks it right away and tells you what to fix if Loja Integrada refuses it

The key does not expire. To disconnect, delete it in **Configurações** → **Chave para API**.

Hay.chat also sends its own application key with every request. You do not need to do anything for it on hay.chat. If you run Hay.chat yourself, see [Self-hosting](#self-hosting) below.

## What Hay.chat Can Do with Loja Integrada

The integration gives the agent 8 tools. The agent only opens an order after the customer proves it is theirs, and it cannot browse all your store's orders.

### Orders and tracking

- Look up an order by the number the customer sees, once the customer's email or phone matches the order (customers verified by your website skip this step). A CPF/CNPJ alone is not enough, because it is printed on invoices and boletos; when the customer gives one it is checked as well
- Explain the order status in plain words (Aguardando Pagamento, Pedido Pago, Em Separação, Faturado, Pedido Enviado…), with the status history
- Show items, totals, payment method, card brand and installments, shipping method and delivery time
- Give the tracking code and, for labels bought through Enviali, the carrier's latest updates. For other carriers the agent gives the code so the customer can check the carrier's site
- Notice when tracking has not moved for a while (5 days by default, changeable in the Advanced settings)

### Customers

- Find the customer's account by email, with saved addresses and recent orders, and list their order history. Loja Integrada can only search customers by email, so a CPF is only used as an extra check on an order, not to search for one

### Cancellations

- **Cancel an order** only while it has not left the store: placed, awaiting payment, paid, in production or being packed, with no tracking code. For a paid order the agent first tells the customer that cancelling does not refund, because Loja Integrada does not let apps return money: your team refunds through the payment provider
- **Request a cancellation**: mark the order as **Cancelamento Solicitado** so your team decides. The agent uses this for invoiced orders (the nota fiscal has to be cancelled first) or when it cannot cancel directly. It does not work once the order has shipped

Cancellations wait for a person to approve them by default. See [Action approvals](/docs/user-guide/action-approvals/).

### Products and stock

- Search products by name or SKU, and open a product with its description, price, promotional price, stock and each variation (size, colour)

## Limits

- Loja Integrada allows 100 requests per minute per store. A busy store may see the agent ask the customer to wait a moment
- Loja Integrada has no product name search, so the agent searches the first 200 active products by name. In a larger catalog, ask customers for the product link or SKU
- The agent never changes payment statuses, issues refunds, edits products or creates coupons

## Self-hosting

Self-hosted Hay.chat needs its own Loja Integrada application key. Request it for free with Loja Integrada's integrator form (see "Como obter a chave de aplicação para integrar com a Loja Integrada" in their help centre). You give your company and system details and every IP address your server sends requests from; approval takes 5 to 10 business days. Set the key as `LOJA_INTEGRADA_APP_KEY` on the server. The key only works from the IPs you registered.
