---
layout: docs.njk
title: Mews
description: Connect your Mews hotel so your AI agent can find guests' reservations, check rooms and prices, answer check-in questions, pass requests to your team and file booking requests you confirm.
section: user-guide
---

## What is Mews?

Mews is a property management system (PMS) for hotels, hostels and serviced apartments. Connecting your Mews property to Hay.chat lets your AI agent see your real reservations, room types, availability and prices, so it can answer "what time is check-in?", "can you confirm my booking for next week?" or "do you have a double room free on the 20th?" in the conversation.

## How to Connect Mews

You need to be an admin of your property in Mews Operations.

1. In Mews Operations, open the **Marketplace**, find **Hay.chat** and connect it to your property (see Mews's help article "Connect and disconnect integrations")
2. Copy the property's **access token** for the Hay.chat integration (see Mews's help article "Find an integration's access token")
3. In the Hay.chat dashboard, go to **Integrations** → **Marketplace**, find **Mews** and click **Connect**
4. Paste the token into **Access token** and save. Hay.chat checks it right away and tells you what to fix if Mews refuses it

Connect each hotel with its own access token. Portfolio (multi-property) tokens are not supported.

If your property has more than one bookable service (for example rooms and parking), open the **Advanced** settings and type the name of the service guests book rooms in under **Stay service**. Otherwise Hay.chat uses your first nightly bookable service.

To disconnect, remove the Hay.chat integration in the Mews Marketplace: the token stops working at once.

### Trying it out first

Mews runs a public demo hotel. Set **Mews environment** to **Demo** in the Advanced settings and use the demo tokens Mews publishes on its "Environments" developer page. The demo hotel is shared with everyone: never use real guest data there.

## What Hay.chat Can Do with Mews

The integration gives the agent 6 tools. The agent only opens a reservation after the guest proves it is theirs, and it cannot browse all your reservations.

### Reservations

- **Find a reservation** by its confirmation number, or by the booking reference of the travel site the guest booked on, once the guest gives the last name, email or phone the reservation is under (guests verified by your website skip this step). A wrong number and a wrong name get the same answer, so nobody can use the chat to find out whether a reservation exists. Reservations booked by a company are left to your team
- Explain the reservation in plain words: arrival and departure dates, check-in and check-out times, status (enquiry, confirmed, checked in, checked out, cancelled), room type, rate and number of guests
- Show the **balance**: what has been charged, what has been paid and what is left to pay. Payments made on a separate bill may not show, so the agent tells the guest that the front desk confirms the final amount
- **List a verified guest's stays** when they do not have their confirmation number

### Your property

- Answer questions about the hotel: address, phone, email, website, check-in and check-out times, accepted currencies and room types with how many guests each takes

### Availability and booking requests

- **Check availability**: which room types are free for every night of the guest's dates and party size, with the price of the stay on your public rates (taxes included or excluded, as your property prices)
- **Request a booking**: the agent re-checks that the room is free, then files an unconfirmed **enquiry** in Mews under the guest's profile (it creates the profile if the email is new). It holds no room, takes no payment and sends the guest nothing: your team confirms or declines it and contacts the guest. Booking requests always wait for a person to approve them in Hay.chat first. See [Action approvals](/docs/user-guide/action-approvals/)

### Passing requests to your team

- **Add a staff note**: the agent creates a task in Mews for your team (late arrival, extra bed, invoice, complaint, special occasion), linked to the guest's reservation when there is one. When the guest is not verified, the task says the contact details were typed in the chat and not checked. The agent tells the guest your team has the request and does not promise the outcome

## Limits

- Mews allows 200 requests every 30 seconds per property. A busy property may see the agent ask the guest to wait a moment
- The agent never cancels or changes reservations, checks guests in or out, takes payments, issues refunds or edits guest profiles. It never shares room numbers or your bank details
- Availability quotes use up to three public rates (your default rate first). Private and corporate rates are never offered
- Stays longer than 30 nights are left to your team

## Self-hosting

Self-hosted Hay.chat needs its own certified Mews integration. Build and test against the Mews demo environment, then complete Mews's certification form (linked from the "Certification" page of the Mews Connector API docs). Once Mews certifies the integration it issues a **client token**: set it as `MEWS_CLIENT_TOKEN` on the server. Hotels then connect your integration in the Mews Marketplace as above.
