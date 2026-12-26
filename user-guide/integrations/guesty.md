---
layout: docs.njk
title: Guesty
description: Connect your Guesty account so your AI agent can find a guest's reservation from Airbnb, Booking.com, Vrbo or your website, answer questions about your properties, give confirmed guests their check-in details, check availability and prices, and pass requests to your team.
section: user-guide
---

## What is Guesty?

Guesty is a property management system for short-term rentals. It brings your Airbnb, Booking.com, Vrbo and direct bookings into one place. Connecting Guesty to Hay.chat lets your AI agent work with your real reservations and properties, so it can answer "what time is check-in?", "how do I get in?", "is the flat free next weekend?" or "the hot water isn't working" in the conversation.

Airbnb and Booking.com only open their own APIs to approved partners. Through Guesty, the agent can still see the bookings that come from them.

## How to Connect Guesty

You need to be an admin on your Guesty account.

1. In Guesty, go to **Integrations** → **Developer tools** → **OAuth applications** and create a new application
2. Copy its **client ID** and **client secret**. Guesty shows the secret only once, so keep it somewhere safe. If you lose it, create a new application
3. In the Hay.chat dashboard, go to **Integrations** → **Marketplace**, find **Guesty** and click **Connect**
4. Paste the client ID and client secret, and save. Hay.chat checks them with Guesty straight away

Guesty lets each application request only five access tokens a day. Hay.chat requests one a day and reuses it, so normal use stays well inside that limit. If you change the client secret several times in one day, Guesty can refuse a new token until the next day; creating a new application also works.

### Optional setting

In Advanced mode, **Share check-in details from (days before arrival)** sets how early the agent may give a guest the address, entry instructions and door code. The default is 2 days before check-in. 0 means on the arrival day only.

## What Hay.chat Can Do with Guesty

The integration gives the agent 7 tools.

### Reservations

- Find a guest's reservation by its **confirmation code**: property, check-in and check-out dates and times, number of nights, status (confirmed, awaiting payment, cancelled and so on), where it was booked (Airbnb, Booking.com, Vrbo, direct) and the number of guests
- Say what the stay costs and, if you use Guesty Accounting, the folio balance. For bookings paid through Airbnb or Booking.com, the agent says the guest paid the platform. The agent never asks a guest to pay an open balance without checking with your team first

### Check-in details

- Give the guest the full address, check-in and check-out times, your entry instructions and the door code. The code comes from a smart lock connected to Guesty, or from the key code saved on the reservation
- Only for a **confirmed** reservation (or a guest already checked in), only after the guest passes the check below, and only from a few days before arrival until check-out. Earlier, the agent tells the guest when they can ask again

### Your properties

- Answer questions about a property: description, rooms and beds, how many it sleeps, amenities, house rules (pets, smoking, parties, quiet hours), check-in and check-out times, minimum stay and cancellation policy
- Check whether a property is free on the guest's dates and give a price quote for a direct booking, including cleaning fee and taxes. Without a property named, it lists the properties free on those dates for that many guests. It does not book or hold anything

### Your team

- **Add a note** to the reservation, for example "arrives around 23:00" or "asked for a baby cot". Only your team sees it
- **Hand off** a request the agent cannot settle (early check-in, refunds, complaints, changes): the agent posts an internal note in the reservation's conversation in your Guesty inbox, so your team picks it up where they already talk to the guest. The guest does not receive it
- **Report a problem** at the property (no hot water, broken air conditioning, missing towels, a lock that won't open) as a Guesty task linked to the reservation and the property, with a type (maintenance, cleaning, check-in, inventory) and a priority

Notes, hand-offs and problem reports run straight away; none of them moves money or changes the booking. See [Action approvals](/docs/user-guide/action-approvals/).

## Privacy and the guest check

Anything about a reservation is shown only after a check:

- the guest gives the **confirmation code** and the **email, phone or last name** the booking is under, and it matches (a last name needs at least 3 characters), or
- the guest is already verified in the conversation and their email or phone is on the booking

Airbnb and Booking.com often give Guesty a masked email address instead of the guest's own, so a last name or phone usually works better for those bookings. When the code or the details don't match, the agent gives the same answer either way and reveals nothing about any booking.

Questions about a property and availability need no check, because that information is public on your listings. The agent then shares the city only. The street address, entry instructions and door codes are never given to anyone who has not passed the check for a confirmed reservation. The agent also never shows a guest's email, phone or the internal notes on a reservation.

## Limits

- The agent cannot create, change or cancel reservations, change prices or issue refunds. It hands those requests to your team
- Prices quoted are for booking directly with you. Airbnb, Booking.com and Vrbo add their own fees, so their prices can differ
- Guesty allows 120 requests per minute for your whole account, shared with your other tools. On a very busy account, the agent may ask the guest to try again in a minute
- Door codes come from smart locks connected to Guesty or from the key code saved on the reservation. Instructions you send by other means (for example a separate check-in app) are not visible to the agent
- The folio balance needs the Guesty Accounting add-on. Without it, the agent gives the total of the stay only
