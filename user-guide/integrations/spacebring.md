---
layout: docs.njk
title: Spacebring
description: Connect Spacebring so your AI agent can book, move and cancel rooms for members, invite their guests, report issues and answer house questions.
section: user-guide
---

## What is Spacebring?

Spacebring is a platform for running co-working spaces: members, room and desk bookings, guest visits, events and support tickets. Connecting it to Hay.chat turns your chat into a member desk. Your AI agent can book and move rooms, register visitors, pass problems to your team and answer everyday questions such as "what's the Wi-Fi password?".

## How to Connect Spacebring

1. In Spacebring, generate API credentials under **Settings** → **Integrations** → **API**
2. Go to **Integrations** → **Marketplace** in the Hay.chat dashboard
3. Find **Spacebring** and click **Connect**
4. Enter your **API Key ID** and **API Key Secret**. The secret is stored encrypted
5. If your network has more than one location, enter the one this chat serves in **Default Location** (its name or ID). Leave it empty if you have a single location. With several locations and no default, the agent asks members which one they mean
6. Save. Hay.chat checks the credentials with Spacebring and tells you if they are wrong

**Time Zone** is an advanced setting. Fill it in (for example `Europe/Lisbon`) only if Spacebring does not report a time zone for your location. Members' times are read and shown in it.

## What Hay.chat Can Do with Spacebring

The integration gives the agent 12 tools. The agent finds a member by the email they use to sign in to Spacebring, which can differ from the one they are chatting with. If no member matches, the agent asks them to check it, or offers your plans if they are not a member yet.

### Member details

- Look up a member's name, plan, membership status, credit and day-pass balances, upcoming bookings, upcoming guest visits and open support tickets
- Answers "what have I booked?", "how many credits do I have?" and "is my ticket fixed?" in one go

### Find a free space

- Check which rooms, desks, offices or parking spaces are free for a time slot, leaving out spaces too small for the number of people
- When the member asks about one space, the agent also offers other free spaces of the same kind

The free-space check does not look at opening hours. If a member asks to book outside a space's schedule, Spacebring refuses the booking and the agent passes that on.

### Book, move and cancel

- **Book** a room or desk for a member after checking the slot is free and in the future. If it is taken, the agent offers free alternatives instead
- **Move** a booking to another time or space. The new slot is booked first and the old one freed only after, so the member never loses their room
- **Cancel** a booking

A member can only move or cancel their own bookings. Cancelling a booking waits for a person to approve it while approval is on. See [Action approvals](/docs/user-guide/action-approvals/).

### Guests

- **Invite a guest**: register a visit for a member's guest with their name, email and the day (arrival time is optional). Spacebring emails the guest their invite
- **Cancel a guest visit**: only the member who invited the guest can cancel it

### Report an issue

- Pass a problem to your team as a Spacebring ticket: Wi-Fi down, air conditioning, door access, cleaning, noise, printing, post and parcels, repairs and so on
- The agent works out the category from the member's description, and adds the member's email so your team can follow up

### House questions

- **Guides**: answer questions about Wi-Fi, opening hours, printing, the kitchen, house rules, parking and access from your Spacebring guides. If no guide covers it, the agent says so instead of guessing
- **What's on**: upcoming community events (the next 14 days unless the member asks for more) and your latest announcements
- **Perks**: member perks and partner discounts, with how to redeem them
- **Plans**: the membership plans you offer, with prices. Signing up or changing plan is done by your team, so the agent offers to pass the request on

### What it does not do

The agent does not handle billing, invoices, contracts, discounts, subscriptions or your shop, and it has no access to admin or staff tasks in Spacebring.
