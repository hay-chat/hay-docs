---
layout: docs.njk
title: Frenet
description: Connect your Frenet account so your AI agent can quote shipping to a CEP, track a parcel with any of your carriers, list the carriers you ship with and check an address by CEP.
section: user-guide
---

## What is Frenet?

Frenet is a Brazilian shipping gateway: one account that quotes and tracks across Correios, Jadlog, Loggi and the other carriers you enable. Connecting it to Hay.chat lets your AI agent answer "how much is shipping to my CEP?" and "where is my order?" in the conversation, with the prices and events your carriers actually report.

The integration is read-only. It does not create orders, buy or cancel labels, or touch your Frenet balance.

## Before You Start

You need a Frenet account with at least one carrier enabled. Quotes use the shipping rules you set up in Frenet (free shipping, markups), so the agent quotes the same prices your checkout shows.

## How to Connect Frenet

1. In the Frenet panel (painel.frenet.com.br), open **Dados cadastrais** → **Chave de acesso** and copy your **token**. If you cannot find it, Frenet support can send it to you
2. In the Hay.chat dashboard, go to **Integrations** → **Marketplace**
3. Find **Frenet** and click **Connect**
4. Paste the token into **API token**
5. Enter your **Origin CEP**: the CEP you ship from. Quotes start here
6. Save. Hay.chat checks the token with Frenet and tells you if it was refused

## What Hay.chat Can Do with Frenet

The integration gives the agent 4 tools.

### Quote shipping

- Quote shipping to a customer's CEP for the items they want, using each item's packaged weight and dimensions and the order value
- See every carrier and service that can deliver, with price and delivery time, sorted from cheapest, plus the fastest option
- When a carrier cannot deliver to that CEP, the agent sees why

A quote is only a price: nothing is booked.

### Track a shipment

- Track a parcel by its tracking number with any carrier on your account
- See the current status (in transit, out for delivery, waiting for pickup, delivered, delivery failed, being returned), the latest movement with its place and time, the movement history, the delivery date and the carrier's tracking link
- Correios codes (for example `AA123456789BR`) work on their own. For other carriers the agent needs to know which carrier shipped the parcel: if it can't tell, it asks the customer from the list of carriers you use

### List carriers

- Tell a customer which carriers and services you ship with

### Check an address by CEP

- Find the street, district, city and state of a CEP, to confirm a delivery address or spot a mistyped CEP

### Parcels that look stuck

A parcel with no movement for more than **Stale tracking (days)** (default 5) is flagged as stuck, so the agent can say so and offer a hand-off instead of repeating the same status.

### When a parcel is not found

If Frenet has no events for a tracking number, the agent asks the customer to check the number and the carrier. It does not tell the customer the parcel is lost.

## Limits

- Quotes need each product's weight and dimensions. The agent can only quote what it can look up (for example from your product catalogue) or what the customer gives it
- Delivery times are the carriers' estimates, counted from when the parcel is posted
- Event descriptions are in Portuguese, as the carriers write them
