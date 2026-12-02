---
layout: docs.njk
title: Spacebring
description: Connect your Spacebring co-working space so your AI agent can book, move and cancel rooms and desks for verified members, invite their guests, report issues and answer house questions.
section: user-guide
---

## What is Spacebring?

Spacebring is a platform for running co-working spaces: members, rooms and desks, bookings, guest visits, support tickets, events and perks. Connecting it to Hay.chat lets your AI agent run a member chat: it books and moves rooms for members, registers their guests, reports problems to your team and answers house questions such as the Wi-Fi password or what is on this week.

## How to Connect Spacebring

1. In Spacebring, go to **Settings** → **Integrations** → **API** and create API credentials (an **API Key ID** and an **API Key Secret**)
2. In the Hay.chat dashboard, go to **Integrations** → **Marketplace**
3. Find **Spacebring** and click **Connect**
4. Paste the **API Key ID** and **API Key Secret** (the secret is stored encrypted)
5. If your network has more than one location, enter the location this assistant serves in **Default Location**. With one location you can leave it empty
6. Save. Hay.chat checks the credentials against your Spacebring account straight away

Under the advanced settings, **Time Zone** sets the time zone used when Spacebring does not report one for the location (default UTC).

## Members must be verified

Spacebring finds a member by their email. An email typed in the chat proves nothing: anyone who knew a member's address could otherwise see their bookings and credits, or book rooms and invite guests in their name. So the agent only reads or changes a member's data when the conversation's **verified identity** has that member's email.

A conversation has a verified identity when:

- **Web chat:** your site's server identifies the signed-in member to the chat with a signed customer id, and that customer's record in Hay.chat holds the email they use in Spacebring. See [Context API](/docs/technical/context-api/) (Path C, `customerExternalId` and `customerExternalIdSignature`). A visitor who only types an email, in the chat or a pre-chat form, is not verified.
- **Email:** the member writes to your connected inbox from the address they use in Spacebring.

Channels that identify people by phone number only, such as WhatsApp, have no verified email, so member tools do not run there.

When the person is not verified, or asks about another member, the agent says it cannot open member details in the chat and offers to hand the conversation to your team. Your team can still use every tool from the dashboard playground. Questions that are not about one member (Wi-Fi, events, perks, plans, which rooms are free) work for everyone.

## What Hay.chat Can Do with Spacebring

The integration gives the agent 12 tools.

### For the verified member

- **Look up the member:** plan, membership status, credit and day-pass balances, upcoming bookings, upcoming guest visits and open tickets
- **Book a space:** checks the slot is free and the time is in the future, then books it. If the slot is taken it offers the free alternatives
- **Move a booking:** books the new slot first and only then frees the old one, so the member never ends up without a room
- **Cancel a booking:** only the member's own bookings. Always held for your approval while approval is on
- **Invite a guest:** registers the visit under the member; Spacebring emails the guest their invite
- **Cancel a guest visit:** only visits the member registered
- **Report an issue:** files a ticket for your team (Wi-Fi, AC, access, cleaning, printer…). Anyone can report a fault; it carries the member's name only when they are verified

### For everyone

- **Find free spaces:** which rooms, desks or other spaces are free for a time slot and a group size
- **Search guides:** house rules, Wi-Fi, how-tos
- **What's on:** events and news posts
- **Perks** and **plans and prices**

Billing, invoices, contracts, discounts and staff operations are not available to the agent.

## Approvals

Cancelling a booking is held for a person's approval while approval is on. Booking, moving and guest changes are not held: the AI asks the member to confirm in the chat before they run, while **Ask the customer to confirm first** is on (the default). Issue reports are notes for your team. See [Action approvals](/docs/user-guide/action-approvals/).

## Before going live

Some details of Spacebring's API (response shapes, how credit balances are reported, and how a guest is linked to the member hosting them) have not yet been checked against a live account. Try a booking, a move, a guest invite and an issue report on your own account from the dashboard playground first.
