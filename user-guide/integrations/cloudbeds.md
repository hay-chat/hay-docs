---
layout: docs.njk
title: Cloudbeds
description: Connect your Cloudbeds property so your AI agent can answer questions about your hotel, quote rooms and rates for dates, help guests with their own reservations, and pass their requests to your front desk.
section: user-guide
---

## What is Cloudbeds?

Cloudbeds is a property management system for hotels, hostels, inns and vacation rentals. Connecting it to Hay.chat lets your AI agent answer the questions guests ask every day ("what time is check-in?", "do you have a double room next weekend?", "what is my balance?") from your live Cloudbeds data, and hand their requests to the front desk on the right reservation.

## How to Connect Cloudbeds

1. Go to **Integrations** → **Marketplace** in the Hay.chat dashboard
2. Find **Cloudbeds** and click **Connect**
3. Click **Connect with Cloudbeds**, sign in to Cloudbeds and approve the Hay.chat app

The connection renews itself. It ends if you disconnect Hay.chat in Cloudbeds, if the Cloudbeds user who approved it is deactivated, or if it goes unused for a year; then click **Connect** again.

**Using an API key instead:** if the one-click connection is not available on your installation, set **Connection mode** to **API key**:

1. In Cloudbeds, open **Account** → **Apps & Marketplace** → **API Credentials**
2. Click **New Credentials**, give it a name (for example "Hay.chat"), pick a category and enter `https://localhost` as the redirect URI, then save. You can close the client ID and secret that appear: they are not needed
3. In the new row, click **Create** in the **API Key** column and tick the scopes **read:hotel**, **read:room**, **read:reservation** and **write:reservation**
4. Approve with your Cloudbeds login and copy the key (it starts with `cbat_`). Cloudbeds shows it only once
5. Paste it into **API key** in Hay.chat and save. Hay.chat checks the key when you save

A key stays valid as long as it is used at least once every 30 days.

**Several properties:** if your Cloudbeds login covers more than one property (an organization), connect each property to its own Hay.chat agent and enter its **Property ID** under **Advanced**. When you save, Hay.chat lists the properties the connection covers if the ID is missing or wrong.

## What Hay.chat Can Do with Cloudbeds

The integration gives the agent 6 tools.

### Answer questions about your hotel

- Your address, phone, email, website and booking link
- Check-in and check-out times, your late check-out rule, and whether full payment is due before arrival
- Your amenities and the start of your terms and conditions

The agent answers only from what Cloudbeds returns. For anything not listed there (parking prices, pet fees) add a document to your knowledge base.

### Check availability and rates

The agent tells a guest which room types are free for their dates and party, with the price for the whole stay and per night, cheapest first. It can narrow to a room type ("a room with a sea view") and apply a promo code. It does not make bookings: it sends the guest your booking engine link, or hands off to your team.

### Help a guest with their reservation

Before the agent shows anything about a reservation, the guest gives the **confirmation number** from their booking email (or their Booking.com or Expedia number) and the **last name** or **email** on the booking. Both have to match. A wrong name gets the same answer as a wrong number, so nobody can find out whose booking a number belongs to.

Once it matches, the agent can tell the guest:

- the status, dates, room types and number of guests
- the total, the amount paid and the balance due
- the cancellation policy that applies, and whether the booking can still be changed here

The agent never shares card details, ID documents, addresses or other guests' contact details.

### Pass a request to the front desk

Late arrival, early check-in, an extra bed or cot, a dietary need, a birthday surprise: the agent adds the guest's request to their reservation as a note your team sees in Cloudbeds, and can set their estimated arrival time. It tells the guest the hotel will confirm.

### Change dates or cancel (with your approval)

For bookings made directly with you, the agent can:

- **Move the stay to new dates** with the same rooms, guests and rate. Cloudbeds recalculates the price, and your change deadline applies. This changes what the guest pays, so it waits for your team's approval by default
- **Cancel the reservation** as requested by the guest. Cloudbeds emails the guest a confirmation. A cancellation cannot be undone, so it always waits for your team's approval. The agent tells the guest the cancellation policy first and never promises a refund: refunds stay with you

Bookings from Booking.com, Expedia and other channels are changed or cancelled on that site, so the agent tells the guest to do it there or hands off to your team. Stays that have already started go to the front desk.

How held actions are reviewed, and which ones wait, is set in [Action approvals](/docs/user-guide/action-approvals/).

## Limits

- The agent cannot create bookings, take payments or issue refunds
- It cannot move a guest to another room or room type, or change guest details
- Reservations split across rooms on different dates are handed to your team
- Cloudbeds allows 10 API requests per second; the agent's lookups count towards it
- Without a Hay.chat partner listing in the Cloudbeds Marketplace, use the API key connection
