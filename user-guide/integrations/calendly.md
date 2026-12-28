---
layout: docs.njk
title: Calendly
description: Connect Calendly to Hay.chat so your AI agent can offer open times, book meetings or send a one-time booking link, and look up or cancel a customer's meetings.
section: user-guide
---

## What is Calendly?

Calendly is a scheduling tool: you set up the kinds of meeting you offer (a 30-minute intro call, a demo, a consultation) and your availability, and people book a time that suits them. Connecting Calendly to Hay.chat lets your AI agent handle scheduling inside the conversation: it offers open times, books the meeting for the customer or sends them a booking link, and finds or cancels the meetings they already have.

Calendly sends its usual emails for everything the agent does: the confirmation and calendar invite for a new booking, and the cancellation notice when a meeting is cancelled.

## How to Connect Calendly

1. Go to **Integrations** → **Marketplace** in the Hay.chat dashboard
2. Find **Calendly** and click **Connect**
3. Click **Connect with Calendly**, sign in to your Calendly account and approve Hay.chat

Hay.chat asks only for what the agent uses: reading your profile, event types and scheduled meetings, booking and cancelling meetings, and creating booking links. The connection renews itself. It ends if you remove Hay.chat from your Calendly account.

If you are an **organization admin or owner** in Calendly, the agent can find a customer's meetings with every host in your organization. Otherwise it sees the meetings booked with you.

**Using a personal access token instead:** if the one-click connection is not available on your installation, set **Connection mode** to **Personal access token**. In Calendly, open **Integrations & apps** → **API and webhooks** (or **Profile** → **Developer** on newer accounts), create a personal access token with the scopes `users:read`, `event_types:read`, `scheduled_events:read`, `scheduled_events:write` and `scheduling_links:write`, copy it (Calendly shows it only once) and paste it into Hay.chat. Hay.chat checks the token when you save.

## What Hay.chat Can Do with Calendly

The integration gives the agent 7 tools. They have the same names as the [Cal.com](/docs/user-guide/integrations/calcom/) tools, so a scheduling playbook works with either.

### Offer and book meetings

- **List Event Types**: see the kinds of meeting you offer, with their length and booking page
- **Check Availability**: find open times for a kind of meeting, by default over the next 7 days (Calendly searches at most 31 days at a time)
- **Book Meeting**: book the customer into an open time. The agent checks the time is still free first and offers the nearest open times if it is not. If the meeting type has required questions on its booking form, or needs a location from the customer (their address for a visit, a phone number when you call them), the agent asks for it before booking.
- **Send Booking Link**: create a one-time booking link so the customer picks the time themselves. The link stops working after one booking.

### The customer's meetings

- **List Bookings**: find the customer's upcoming, past or cancelled meetings
- **Get Booking**: show one meeting with its time, location or video link, and the customer's own reschedule and cancel links
- **Cancel Booking**: cancel one of the customer's upcoming meetings, with a reason that Calendly includes in the cancellation email. Cancelling always waits for a person's approval in Hay.chat while approvals are on.

These three only work for a customer whose identity Hay.chat has verified (for example a signed-in customer on your website chat), and only for that customer's own meetings. The agent never looks up a meeting by an email someone types in the chat.

## Limits

- **Booking directly needs Calendly's Scheduling API.** Calendly decides which plans include it (its help center lists the paid plans). If your account cannot book through the API, the agent sends the customer a one-time booking link instead.
- **Paid meeting types** (ones that take payment through Calendly) cannot be booked by the agent. It sends a booking link so the customer pays on Calendly's page.
- **Rescheduling:** Calendly does not let apps move a meeting. The agent sends the customer their own reschedule link, which keeps the meeting's history in Calendly.
- **Group meetings:** the agent will not cancel a meeting that other people are also booked on, because Calendly would cancel it for everyone. It gives the customer their own cancel link instead.
- Meetings that have already started or ended cannot be cancelled.
- **Booking limits:** anyone in the chat can book, so the agent books at most 3 meetings per email address (the customer's or a guest's) in an hour, and at most 30 meetings an hour in total for bookings that invite anyone other than a verified customer's own email. Past that, it hands the conversation to your team.
