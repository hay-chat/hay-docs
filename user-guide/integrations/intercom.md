---
layout: docs.njk
title: Intercom
description: Connect your Intercom workspace so your AI agent can find customers and their conversations, hand conversations to your team with a summary, and answer from your Help Center.
section: user-guide
---

## What is Intercom?

Intercom is a customer service platform where support teams talk to customers through the Messenger, email and other channels, and publish a Help Center. Connecting Intercom to Hay.chat lets your AI agent work with your Intercom inbox: look a customer up, see what they already discussed with your team, pass a conversation to a person with a clear summary, and answer questions from your own Help Center articles.

Customers keep talking to the agent on your Hay.chat channels (web chat, WhatsApp, email…). This integration does not make the Intercom Messenger a Hay.chat channel.

## How to Connect Intercom

1. Go to **Integrations** → **Marketplace** in the Hay.chat dashboard
2. Find **Intercom** and click **Connect**
3. Click **Connect with Intercom**, sign in to Intercom and approve the Hay.chat app for your workspace
4. Optional: in **Hand-off team**, type the name of the Intercom team that should receive conversations the agent hands off (for example, Support)

The connection acts as the teammate who approved it: notes, replies and assignments made by the agent show under that teammate's name in Intercom. It stays connected until someone removes the Hay.chat app from your Intercom workspace.

**Workspace in Europe or Australia:** turn on Advanced mode and set **Data region** to Europe or Australia. When you sign in to approve the app, pick your region on the Intercom sign-in page.

**Using an access token instead:** if the one-click connection is not available on your installation, set **Connection mode** to **Access token**. In Intercom, open **Settings** → **Integrations** → **Developer Hub**, create an app for your workspace, and copy the access token from the app's **Configure** → **Authentication** page. Paste it in Hay.chat and save; Hay.chat checks it right away.

## What Hay.chat Can Do with Intercom

The integration gives the agent 10 tools.

### Find a customer

- Look a customer up by email or phone and see their profile and their five most recent conversations with your team: open, snoozed or closed, who has them, tags and ticket state
- Read one conversation: its latest messages, status and assignee

These only run for a customer whose identity is verified, and only show their own records. Internal notes, your custom attributes on the contact and other team-only activity are never shown to the agent while it talks to a customer.

### Hand a conversation to your team

- Open a conversation for the customer in Intercom (creating them as a lead if Intercom does not know them yet), with the agent's summary as an internal note
- Assign it to your hand-off team, or to the team the agent was told to use, and tag it `hay_chat_handoff`

Your team then replies to the customer from Intercom. Build a view or a rule on the `hay_chat_handoff` tag to see everything the agent handed over.

If the customer is not verified, the agent opens the conversation from a new lead with the email or phone they gave, never from an existing contact, so nothing is posted in someone else's name. These conversations are also tagged `hay_identity_unverified` and the internal note starts with "Identity not verified". Check who you are talking to before sharing account details, and merge the lead into the right contact if it is them.

### Work a conversation

- Add an internal note only your team sees
- Reply to the customer
- Assign to a team or a teammate by name
- Tag it
- Close it (with an optional closing message), snooze it until a set time, or reopen it

The agent can only do this on conversations that belong to the verified customer it is talking to.

### Answer from your Help Center

- Search your published Help Center articles and answer with their content and link

### Automatic hand-off when nobody is available

Intercom can also receive the conversations your agent cannot take when no one on your Hay.chat team is available. In your agent's hand-off settings choose **Create a ticket**, pick Intercom under **Helpdesk**, and use **Prefill every ticket with** to set a team, a teammate and tags for every hand-off (see [Agents](/docs/user-guide/agents/)). Hay.chat opens a conversation in Intercom with a summary and the full chat transcript as an internal note, then closes the conversation in Hay.chat.

## Limits

- Hand-offs are Intercom conversations, not Intercom tickets.
- Conversations created by a hand-off start from the customer, so your team replies to them in the Intercom Messenger or by email, depending on how they reach you.
- The agent does not edit Help Center articles, customer profiles or your Intercom settings.
