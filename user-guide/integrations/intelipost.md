---
layout: docs.njk
title: Intelipost
description: Connect your Intelipost account so your AI agent can track a shipment by tracking code or order number and quote shipping to a CEP with your Intelipost freight rules.
section: user-guide
---

## What is Intelipost?

Intelipost is a Brazilian shipping management platform: your orders, carriers, freight rules and tracking in one place. Connecting it to Hay.chat lets your AI agent answer "where is my order?" and "how much is shipping to my CEP?" in the conversation, with the status and dates Intelipost actually has.

The integration is read-only. It does not create, change or cancel shipment orders, print labels or change your freight rules.

## Before You Start

You need an Intelipost account with API access and its **API key** (Intelipost calls it `api-key`). If you don't have one, ask Intelipost support or your account manager.

## How to Connect Intelipost

1. Get your Intelipost API key from Intelipost support or your account manager
2. In the Hay.chat dashboard, go to **Integrations** → **Marketplace**
3. Find **Intelipost** and click **Connect**
4. Paste the key into **API key**
5. Enter your **Origin CEP**: the CEP of the warehouse you ship from. Quotes start here
6. Save. Hay.chat checks the key with Intelipost and tells you if it was refused

## What Hay.chat Can Do with Intelipost

The integration gives the agent 2 tools.

### Track a shipment

- Track an order by the parcel's **tracking code** or by the **order number**
- See where each parcel is: being prepared, ready to ship, in transit, out for delivery, delivered, delivery failed or cancelled
- See the latest movement with its city and time, the movement history, the estimated delivery date, the delivery date, the carrier and the tracking page link
- An order shipped in several parcels shows each parcel separately

Movement descriptions are in Portuguese, as the carriers and Intelipost write them.

### Who can see an order

- With a **tracking code**, anyone gets the parcel's status and movements, the same as on the carrier's site
- With an **order number**, the agent shows the order only to your team, to a customer your website or channel has verified, or to a customer who gives the email or phone used on the order. If the customer gives neither, the agent asks for one first
- If the email or phone doesn't match, the agent answers the same way as when the order doesn't exist, so nobody can find out whether an order number is real
- The agent never sees the customer's full address, CPF/CNPJ, email or phone from Intelipost. At most it sees the destination city and state, and only for the order's owner

### Quote shipping

- Quote shipping to a customer's CEP for the items they want, using each item's packaged weight, dimensions and price
- Your Intelipost freight rules apply (free shipping, markups, rules by SKU), so the agent quotes what your checkout charges
- See every option you offer, with price and delivery time in business days, sorted from cheapest, plus the fastest option. Options you hide from your checkout stay hidden

A quote is only a price: nothing is booked.

### Parcels that look stuck

A shipped parcel with no movement for more than **Stale tracking (days)** (default 5, in the Advanced tab) is flagged as stuck, so the agent can say so and offer a hand-off instead of repeating the same status.

### When a shipment is not found

If Intelipost has nothing for a tracking code or order number, the agent asks the customer to check it, or to try the other one. It does not tell the customer the parcel is lost.

## Limits

- Only orders that were sent to Intelipost can be tracked
- Quotes need each product's weight and dimensions. The agent can only quote what it can look up (for example from your product catalogue) or what the customer gives it
- Delivery dates are the estimates Intelipost and the carriers report
- The agent cannot change an order, its address or its delivery method. It hands those requests to your team
