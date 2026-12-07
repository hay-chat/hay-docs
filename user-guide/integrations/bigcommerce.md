---
layout: docs.njk
title: BigCommerce
description: Connect your BigCommerce store so your AI agent can find orders, share tracking, answer price and stock questions, change the delivery address of unshipped orders, and cancel or refund orders with your approval.
section: user-guide
---

## What is BigCommerce?

BigCommerce is an online store platform. Connecting your BigCommerce store to Hay.chat lets your AI agent see your real orders, shipments, products and stock, so it can answer "where is my order?", "how much is this?" or "can I change my address?" in the conversation, without anyone opening the BigCommerce control panel.

## How to Connect BigCommerce

Hay.chat connects with a **store-level API account**. You create it yourself in BigCommerce; there is no app to install and no review to wait for.

1. In the BigCommerce control panel, go to **Settings** → **Store-level API accounts** and click **Create API account**. Choose the token type **V2/V3 API token** and give it a name, for example `Hay.chat`. (You need the store permission to create store-level API accounts; the store owner has it.)
2. Set these **OAuth scopes** and leave the others at **None**:
   - **Orders**: modify
   - **Customers**: read-only
   - **Products**: read-only
   - **Information & Settings**: read-only
3. Save. BigCommerce shows the **Access token** and the **API path** (`https://api.bigcommerce.com/stores/abc123xyz0/v3/`). Copy both now: the access token is only shown once.
4. In the Hay.chat dashboard, go to **Integrations** → **Marketplace**, find **BigCommerce** and click **Connect**.
5. Fill in the **Store hash**: the code between `/stores/` and `/v3/` in the API path (`abc123xyz0` in the example). You can also paste the whole API path.
6. Paste the **Access token**. It is stored encrypted.
7. Save. Hay.chat checks the token with BigCommerce and tells you if a scope is missing.

Scopes cannot be changed on an existing API account. If Hay.chat says a scope is missing, create a new API account with the scopes above and paste its token. If you delete the API account in BigCommerce, the agent loses access to the store.

## What Hay.chat Can Do with BigCommerce

The integration gives the agent 8 tools. It only opens an order after the customer gives the email or phone used on it (or when Hay.chat has already verified who they are), and it only shows a customer their own orders. There is no store-wide order search.

### Orders, customers and tracking

- Find a customer by email, with their latest orders (guest checkouts included)
- Look up an order by its number: status, payment status, items and options, totals and the delivery address
- Show each shipment's carrier, tracking number and tracking link

### Products, prices and stock

- Search your visible products by name, keyword or SKU, with the current price (the sale price when there is one), the regular price, and whether each variant is in stock
- Send the link to the product page

### Address changes and cancellations

These only work for a customer Hay.chat has **verified** (for example someone signed in on your website). A customer who just types an email in the chat can see their order but cannot change it.

- **Change the delivery address** of an order that has not been packed or shipped yet (status Pending, Awaiting Payment, Awaiting Fulfillment or Manual Verification Required, with no shipment). BigCommerce does not recalculate shipping or tax after an address change.
- **Cancel an order** under the same conditions. The reason is saved in the order's staff notes, marked `[Support assistant]`. Cancelling does not refund the customer: a paid order needs a refund as well.

### Refunds

- Work out how much a refund would be (items, shipping, or a custom amount) and which payment it goes back to, so the agent can confirm the amount with the customer first
- **Refund** a verified customer's paid order to their original payment, never more than is left to refund

Refunds go through your payment gateway, and BigCommerce may email the customer about them. Refunded items are not put back in stock. When BigCommerce only offers store credit or a manual refund for a payment, the agent tells the customer your team will handle it.

Cancellations and refunds wait for a person to approve them by default. See [Action approvals](/docs/user-guide/action-approvals/).

## Limits

- The agent does not mark orders as shipped or completed, create shipments, give coupons or edit products or customer accounts.
- Prices are your catalog prices. Customer-group prices or channel price lists can differ at checkout.
- Stock is the level BigCommerce reports for your default location.
- Orders that ship to several addresses: the agent asks which address to change, and their shipping is refunded by your team.
- BigCommerce limits how many requests an integration can make. On a very busy store the agent may occasionally ask the customer to wait a moment.
