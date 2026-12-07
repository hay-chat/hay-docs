---
layout: docs.njk
title: Loggi
description: Connect your Loggi account so your AI agent can track a parcel by its tracking code, with status, history and expected delivery date, and quote Loggi shipping to a customer's address.
section: user-guide
---

## What is Loggi?

Loggi is a Brazilian carrier that collects parcels from stores and delivers them across Brazil. Connecting it to Hay.chat lets your AI agent answer "where is my order?" and "how much is shipping with Loggi?" in the conversation, with the status and prices Loggi reports for your account.

The integration is read-only. It does not create shipments, print or cancel labels, or change a package.

## Before You Start

You need a Loggi business account that uses the Loggi API. Hay.chat connects to Loggi as an integrator: you do not share your own Loggi API credentials with Hay.chat. Instead, Loggi gives you an **integration code** that links your account to Hay.chat.

Never paste your Loggi client ID or client secret into Hay.chat. Loggi asks companies not to share them with any platform.

## How to Connect Loggi

1. Ask Loggi for your **integration code for Hay.chat**. You can request it through the Loggi help centre (ajuda.loggi.com) or your Loggi account manager
2. In the Hay.chat dashboard, go to **Integrations** → **Marketplace**
3. Find **Loggi** and click **Connect**
4. Paste the code into **Integration code**
5. To let the agent quote shipping (optional, see below), fill in the address you ship from: **Ship-from CEP**, **Ship-from street**, **Ship-from city** and **Ship-from state** (two letters, for example `SP`)
6. Save. Hay.chat checks the code with Loggi and tells you if it was refused

## What Hay.chat Can Do with Loggi

The integration gives the agent 2 tools.

### Track a package

- Track a parcel by the tracking code the customer received (for example `AM1007503594LG`)
- See the current status (label created, in transit, waiting for pickup at a Correios agency, delivered, delivery failed, being returned, cancelled, lost, damaged, held at a tax checkpoint), the city where it was last seen and since when
- See the expected date of the first delivery attempt, the delivery date once delivered, and the status history
- When a parcel waits for pickup at a Correios agency, the agent gives the agency's address

To protect your customers, the agent never sees or repeats the delivery address, who received the parcel, their document number, delivery photos or signatures, or the driver who collected it.

### Quote shipping

- Quote Loggi shipping from your ship-from address to a customer's address for one parcel, using its packaged weight, size and the value of the goods
- See each Loggi service that can deliver (for example Loggi Econômico and Loggi Expresso), with price and delivery time, sorted from cheapest, plus the fastest option

Loggi prices from the full address, so the agent asks the customer for their CEP, street, city and state. A quote is only a price: nothing is booked.

The price is what Loggi charges your store for that parcel, taxes included. If your checkout charges customers a different shipping price, leave the ship-from address empty: the agent then cannot quote, and tracking still works.

### Parcels that need your attention

When Loggi stops a parcel until you fix something (for example an address that does not match its CEP, or missing invoice data), the agent tells the customer the store is looking into it and hands the conversation to your team. It does not ask the customer for documents.

### Parcels that look stuck

A parcel with no movement for more than **Stale tracking (days)** (default 5) is flagged as stuck, so the agent can say so and offer a hand-off instead of repeating the same status.

### When a parcel is not found

If Loggi has no parcel with that tracking code for your account, the agent asks the customer to check the code and which carrier shipped the order. It does not tell the customer the parcel is lost.

## Limits

- Only parcels shipped through your own Loggi account can be tracked
- Quotes cover one parcel at a time, up to 30 kg and 100 cm per side, and need its weight and size. The agent can only quote what it can look up (for example from your product catalogue) or what the customer gives it
- Delivery times are Loggi's estimates
- Status labels and descriptions are in Portuguese, as Loggi writes them
