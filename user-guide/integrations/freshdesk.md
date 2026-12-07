---
layout: docs.njk
title: Freshdesk
description: Connect Freshdesk so your AI agent can find customers and their tickets, hand conversations to your team as tickets, reply, assign and update tickets, and answer from your help center.
section: user-guide
---

## What is Freshdesk?

Freshdesk is a helpdesk where support teams manage tickets, customer contacts and a help center (solution articles). Connecting Freshdesk to Hay lets your AI agent work with your helpdesk during a conversation: it can see a customer's previous tickets, open a ticket when your team needs to take over, leave notes for your agents, and answer questions from your public help articles.

## How to Connect Freshdesk

1. In Freshdesk, choose the agent Hay.chat will act as. A dedicated agent seat (for example "Hay.chat") makes it easy to see what the AI did. Its role must allow viewing contacts, editing tickets and viewing solutions.
2. Signed in as that agent, click the avatar in the top right → **Profile settings** → **View API key**, and copy the key.
3. In the Hay dashboard, go to **Integrations** → **Marketplace**, find **Freshdesk** and click **Connect**.
4. Fill in the fields:
   - **Freshdesk subdomain**: the first part of your helpdesk address, e.g. "acme" for acme.freshdesk.com. Pasting the full address also works.
   - **API key**: the key you copied. It is stored encrypted.
5. Save. Hay checks the key against your helpdesk right away and tells you if the subdomain or the key is wrong.

For technical details, see the [plugin README on GitHub](https://github.com/hay-chat/hay-core/tree/master/plugins/core/freshdesk).

## What Hay.chat Can Do with Freshdesk

The integration gives the agent 8 tools.

### Customers and tickets

- **Find a customer** by email or phone, with their 5 most recently updated tickets. A customer can only look up themselves.
- **Open a ticket** by its number to see its status, priority, whether someone is assigned, and the latest public replies. Private notes are never shown. The customer must be verified, or give the email or phone on the ticket, before anything about it is shared or changed.

### Handing off to your team

- **Create a ticket** with a subject and a summary of what the customer needs, optionally with the conversation, a priority, a group (by name, e.g. "Billing") and tags. Every ticket Hay.chat opens is tagged `hay_chat_handoff`, so you can build a view or automation on it.
- **Add a private note** to a ticket, visible only to your team.
- When nobody on your team is available, Hay.chat can also raise a Freshdesk ticket for the conversation by itself. The ticket holds the conversation, and a private note holds the summary for your team and a link back to the conversation in Hay.chat. You can prefill the group, priority, type, tags and your custom ticket fields.

### Working on tickets

- **Reply** on a ticket. Freshdesk emails the reply to the customer.
- **Assign** a ticket to an agent (by email or name) or a group. If a name matches more than one agent or group, the AI asks which one you mean instead of guessing.
- **Update** a ticket's status (open, pending, resolved, closed), priority (low, medium, high, urgent) and tags. Tags are added or removed; the ones already on the ticket are kept.

### Help center

- **Search help articles** and answer from them, with a link the customer can open. Only published articles in folders visible to all users are used, never drafts or articles meant for agents or specific companies.

Replies, assignments and ticket updates run straight away unless you turn on approval for them. See [Action approvals](/docs/user-guide/action-approvals/).

## Limits

- Everything is done as the agent whose API key you connected, within that agent's Freshdesk permissions.
- A customer's recent tickets cover the last 12 months. Archived tickets (closed and inactive for about 120 days) are not listed.
- Assignments look at your first 100 agents and groups.
- Freshdesk limits how many API calls an account can make per minute, depending on your plan. When the limit is reached, the AI waits briefly and tries again, then tells the customer to try later.
