---
layout: docs.njk
title: Olist ERP (Tiny)
description: Connect Olist ERP, formerly Tiny ERP, so your AI agent can find a customer's orders, give the status, invoice (nota fiscal) and tracking, check prices and stock, and keep the customer's contact details up to date.
section: user-guide
---

## What is Olist ERP?

Olist ERP is the Brazilian management system for small and medium stores that many people still call **Tiny** (Tiny ERP). It brings together the orders from your online store and marketplaces, issues the notas fiscais and keeps your stock. Connecting it to Hay.chat lets your AI agent answer order questions from the same place your team works: the order status, the invoice, the tracking code and whether a product is in stock.

## Before you start

- **Your plan must include API access.** Olist ERP offers API v3 from the Construa plan up. How many requests Hay.chat can make per minute depends on your plan (30 a minute on Construa and Crescer, up to 140 on the top plans). The limit is shared with every other app connected to your account, so a busy store on a small plan can see the agent ask the customer to wait a moment.
- **You need to be an administrator** of the Olist ERP account to create the app.

## How to Connect Olist ERP

Olist ERP does not have an app store for API v3 yet, so you create a small private app in your account and give Hay.chat its keys. It takes about five minutes.

**1. Create the app in Olist ERP**

1. In Olist ERP, open **Menu → Configurações → aba Geral → Aplicativos**
2. Click **+ novo aplicativo** and name it **Hay.chat**
3. In **URLs de redirecionamento**, enter Hay.chat's connection address. If you are not sure which address to use, ask Hay.chat support
4. Choose the permissions:
   - **Leitura** (read) on orders (pedidos), invoices (notas fiscais), contacts, products and stock
   - **Incluir e editar** (create and edit) on orders and contacts, if you want the agent to leave notes on orders and update customer details
5. Save, open the app again and copy the **Client ID** and **Client Secret** from the access keys section

**2. Connect it in Hay.chat**

1. Go to **Integrations** → **Marketplace** in the Hay.chat dashboard
2. Find **Olist ERP (Tiny)** and click **Connect**
3. Paste the **Client ID** and **Client Secret**
4. Click **Connect with Olist ERP**, log in to Olist ERP and approve the access

The connection renews itself. If you change the app's permissions or generate new keys in Olist ERP, paste the new Client Secret in Hay.chat and connect again: Olist ERP only applies new permissions after a new login.

## What Hay.chat Can Do with Olist ERP

The integration gives the agent 7 tools.

### Find and check orders

- List a customer's orders, newest first, by their CPF or CNPJ, email or mobile phone
- Open an order by its number in Olist ERP or by the order number from your online store or marketplace (Mercado Livre, Shopee, Nuvemshop and others connected to your ERP)
- See the status (open, approved, preparing shipment, invoiced, ready to ship, shipped, delivered, not delivered, returning, cancelled), items, totals, payment method, carrier and tracking code and link

### Invoices (notas fiscais)

- Look up the invoice by its number or by the order number
- See whether it is pending, authorized by SEFAZ, rejected or cancelled, with its number, series and access key (chave de acesso)
- Share the DANFE link once the invoice is authorized

### Products and stock

- Find products by name, SKU (código) or barcode
- See the price, the promotional price and how many units are available to sell (stock minus reservations). Cost prices are never shown

### Customer details

- Show the customer the registration you have for them (name, email, phones and address; the CPF or CNPJ is masked)
- Update their email, phones or address after they confirm the new details. Orders already placed keep the delivery address they were placed with

### Notes for your team

- Add a dated line to an order's internal notes (**observações internas**), which the customer never sees, and optionally a marker such as `troca` or `atendimento` so your team can filter those orders

### Orders that look stuck

A shipped order that has not been delivered after more than **Stale tracking (days)** (default 5, in the plugin's advanced settings) is flagged as stuck, so the agent can say so and hand the conversation to your team.

## Privacy

Order lists and customer details are only shown to a customer whose identity Hay.chat has verified, and only their own. To open a single order or invoice, an unverified customer must give the email or phone used on that order.

## Limits

- The agent does not cancel orders, change their status, items or delivery address, issue or cancel invoices, or change stock. Those change your stock, accounts and tax records, so they stay with your team
- Olist ERP reports the tracking code and link, not each carrier scan; the agent shares the tracking link for the full history
- Requests count against your Olist ERP plan's per-minute API limit
