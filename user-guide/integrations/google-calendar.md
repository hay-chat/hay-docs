---
layout: docs.njk
title: Google Calendar
description: Connect Google Calendar so your AI agent can offer free times from your working hours and book, reschedule or cancel appointments straight in your calendar.
section: user-guide
---

## What is Google Calendar?

Google Calendar is the calendar in every Google account and Google Workspace. Connecting it to Hay.chat lets your AI agent book appointments directly into your calendar during the conversation: it offers times when you are free, books the one the customer picks, and Google sends the customer the invitation. You don't need a separate booking tool such as Cal.com or Calendly.

## Before you start

- **Use the Google account that owns the calendar.** The agent can only book into calendars the connected account owns: your main calendar, or calendars you created in it. A calendar someone else shared with you can't be booked into, but its busy times can still block bookings (see **Also check these calendars**).
- **Decide your rules**: when customers can book, how long an appointment lasts, and how much notice you need.

## How to Connect Google Calendar

1. In the Hay.chat dashboard, go to **Integrations** → **Marketplace**
2. Find **Google Calendar** and click **Connect**
3. Click **Connect with Google**, sign in with the account that owns the calendar and allow access. Google asks to let Hay.chat see and edit events on calendars you own, see your availability, and see your list of calendars
4. **Choose the calendar**. Leave **Calendars** empty to use your main calendar, or paste one or more calendar IDs separated by commas. You find a calendar's ID in Google Calendar under **Settings** → the calendar → **Integrate calendar**. With several calendars (for example one per team member or room), the agent asks the customer which one they want
5. **Set your availability**:
   - **Working hours**, for example `Mon-Fri 09:00-12:00, 13:00-18:00; Sat 09:00-13:00`. Day names in English or Portuguese work (`seg-sex 08h-18h`)
   - **Appointment length** (default 30 minutes). Times are offered on this grid: 09:00, 09:30, 10:00…
   - **Buffer**: free minutes kept before and after your other events (default 0)
   - **Minimum notice** (default 2 hours) and **Book up to** (default 30 days ahead)
   - **Time zone**, if your working hours are in a different zone from the calendar's
6. Optionally name the appointment (**Appointment name**, e.g. "Consultation") and turn on **Add a Google Meet link** for online appointments
7. Save. Hay.chat checks that it can reach every calendar you listed

The connection renews itself. If you remove Hay.chat's access in your Google account, connect again.

## What Hay.chat Can Do with Google Calendar

The integration gives the agent 7 tools. Their names match the [Cal.com](/docs/user-guide/integrations/calcom/) integration, so a scheduling playbook works with either.

### Offer times and book

- **List Bookable Calendars**: see which calendars can be booked, the appointment length and your working hours
- **Check Availability**: find free times in a date range. Everything already in your calendar counts as busy, plus your buffer, minimum notice and booking window. The agent can show the times in the customer's own time zone too
- **Book Appointment**: book the time the customer chose. Right before booking, the agent checks again that the time is still free. The customer is added as a guest and Google emails them the invitation, with a Google Meet link if you turned that on

### Manage existing appointments

- **List Appointments** and **Get Appointment**: tell the customer when their appointment is, whether they accepted the invitation, and the Meet link
- **Reschedule Appointment**: move it to another free time. Google emails the customer the new time
- **Cancel Appointment**: cancel an upcoming appointment. Google emails the customer the cancellation. Cancelling waits for your team's approval when [approvals](/docs/user-guide/action-approvals/) are on

## Privacy

- To find free times the agent only reads when you are busy, never what your events are. Your other events' titles, guests and notes are never shown to the agent or the customer.
- The agent only ever reads, moves or cancels appointments it booked itself, and only for the customer they belong to. To see, move or cancel an appointment, the customer must be verified (signed in to your website chat, or on a channel that identifies them, such as WhatsApp or email). Anyone can book a new appointment.

## Limits

- The agent books one appointment length per plugin, with the same working hours for every calendar you list.
- It does not book recurring appointments, or into calendars the connected account doesn't own.
- If two customers grab the same time at the very same moment, both bookings can go through; the agent re-checks right before booking to make this rare.
- Appointments you create yourself in Google Calendar are not visible to the agent as bookings (they only block the time).
- **Booking limits:** anyone in the chat can book, so the agent books at most 3 appointments per email address in an hour, and at most 30 appointments an hour in total for bookings that invite anyone other than a verified customer's own email. Past that, it hands the conversation to your team.
