---
layout: docs.njk
title: Gorgias
description: Connect your Gorgias helpdesk so your AI agent can look up customers and their tickets, hand conversations to your team as tickets with a summary, and reply, note, assign, tag, close or snooze tickets.
section: user-guide
---

## What is Gorgias?

Gorgias is a helpdesk built for online stores, where support teams answer email, chat, SMS and social messages as tickets. Connecting Gorgias to Hay.chat lets your AI agent see who a customer is and what they already asked your team, hand a conversation over as a ticket with a summary, and keep tickets up to date, without anyone switching tools.

## How to Connect Gorgias

1. Go to **Integrations** → **Marketplace** in the Hay.chat dashboard
2. Find **Gorgias** and click **Connect**
3. Enter your **Gorgias subdomain**: the first part of your helpdesk address, for example `acme` for acme.gorgias.com
4. Click **Connect with Gorgias**, sign in to Gorgias and approve the Hay.chat app

The connection is renewed automatically. Notes and replies the agent writes appear in Gorgias under the user who approved the app.

**Using an API key instead:** if the one-click connection is not available on your installation, set **Connection mode** to **API key**. In Gorgias, go to **Settings** → **REST API** and click **Create API key**. Back in Hay.chat, enter your subdomain, the email of the Gorgias user who created the key, and the key, then save. Hay.chat checks the key right away. The key acts with that user's permissions, so use a user with the Agent role or higher.

## What Hay.chat Can Do with Gorgias

The integration gives the agent 9 tools.

### Look up customers and tickets

- Find a customer by email, with their name, other emails and phones, language and their 5 most recent tickets (deleted tickets are left out). Your team's note about the customer is only shown to your team in the dashboard, never to the customer
- Read a ticket: its status (open, closed or snoozed), who it is assigned to, its tags and its latest messages

Customer details are only shown to a customer whose identity Hay.chat verified, and only their own records. Your team's internal notes are never shown to customers.

### Hand a conversation to your team

- Create a ticket for the customer with a summary of what they need (and the conversation, if useful) as an internal note
- Set the priority and assign it to a team or an agent by name
- Every ticket Hay.chat creates is tagged `hay-handoff`, so you can build a view or a rule for them
- If Hay.chat could not verify that the customer owns the email they gave, the ticket is also tagged `hay-identity-unverified` and the internal note starts with "Identity not verified". Check who you are talking to before sharing account details

When nobody on your team is available, Hay.chat can also raise a Gorgias ticket on its own. In the hand-off settings you can choose the team, priority and tags every such ticket gets.

### Work existing tickets

- Reply to the customer on a ticket, on the channel they last wrote from (email, chat, SMS…)
- Add an internal note for your team
- Assign a ticket to a team or an agent, or unassign it
- Add tags
- Reopen, close, or snooze a ticket until a date

A customer can only have the agent act on their own tickets. Replies, assignments, tags and status changes need a customer whose identity Hay.chat verified. An internal note can also be added when the customer gives the email address on the ticket.

## Good to Know

- Hay.chat cannot delete tickets or customers, edit customer profiles, or change your macros, rules and views.
- The agent replies only on tickets the customer started. On a ticket Hay.chat created, it adds a note and your team writes the first reply from Gorgias.
- If Gorgias does not say which address a customer's message came in on (some chat, SMS or social channels), the agent cannot reply there and hands the conversation to your team instead.
- Gorgias limits how many requests an account can make (40 every 20 seconds with an API key, 80 with the one-click connection). If the limit is hit, the agent waits and retries.
