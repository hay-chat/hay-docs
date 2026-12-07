---
layout: docs.njk
title: Bitrix24
description: Connect Bitrix24 CRM to Hay so your AI agent can recognise customers, capture leads, update contacts, open and move deals, and leave comments and follow-ups for your team.
section: user-guide
---

## What is Bitrix24?

Bitrix24 is an all-in-one CRM and collaboration suite used by many small and mid-sized businesses, in Brazil and around the world. Connecting it to Hay lets your AI agent see who it is talking to in your CRM, turn new prospects into leads, keep contact details up to date, and keep deals moving, while the conversation is happening.

## How to Connect Bitrix24

Hay connects through an **inbound webhook**: a private link Bitrix24 creates for one of your employees.

1. In Bitrix24, open **Developer resources** → **Other** → **Inbound webhook**. (If you don't see it, an administrator can allow webhooks under **Settings** → **Bitrix24 settings** → **Security**.)
2. Under the permissions, tick **CRM (crm)** and click **Save**
3. Copy the webhook URL. It looks like `https://yourcompany.bitrix24.com.br/rest/1/abc123xyz/`
4. In the Hay dashboard, go to **Integrations** → **Marketplace**, find **Bitrix24** and click **Connect**
5. Paste the URL into **Inbound webhook URL** and save. Hay checks it with your portal right away

Treat the webhook URL like a password: anyone who has it can act in your CRM as that employee. Hay stores it encrypted and never shows it in logs or messages. If it leaks, delete the webhook in Bitrix24 and connect a new one.

The agent acts **as the employee who created the webhook**: their CRM permissions apply, comments appear under their name, and follow-ups are assigned to them. Many teams create a dedicated "Hay agent" user for this.

It works with any Bitrix24 cloud address (`.com`, `.com.br`, `.eu` and others) and with self-hosted Bitrix24, as long as it is reachable over HTTPS on a host name.

## What Hay Can Do with Bitrix24

- **Recognise the customer**: find them by email or phone and see their contact details, open deals (with the current stage) and any leads
- **Capture a lead**: turn a new prospect into a lead for your sales team, with their name, email or phone and what they asked for. If they already have an open lead, the new message is added to it instead of creating a duplicate
- **Update a contact**: change the name or job title, or add or remove an email or phone
- **Open a deal**: start a deal for the customer in the pipeline you choose, or reuse the open one they already have. A deal opened from a customer chat has no amount: that is your team's call
- **Move a deal**: move a deal to another stage of its pipeline, such as "Proposal sent" or "Negotiation". Only your team can do this, for example from the playground; when a customer says they want to go ahead, the agent adds a comment for your team instead
- **Add a comment**: write what was said or agreed in the chat on the customer's timeline
- **Schedule a follow-up**: create a to-do with a deadline and a reminder, such as "Call back about the quote tomorrow at 2 pm"

## Privacy and limits

- Customer details and deals are only read or changed for the customer Hay has verified in the conversation (or by your team in the playground). Someone who just types an email address can leave a lead or a comment for your team, but sees nothing from your CRM: the agent gets the same answer whether or not that email is already in Bitrix24, and what they wrote is marked "Unverified chat input" so your team checks it before acting.
- Moving a deal between stages, marking it won or lost, and reopening a closed deal are left to your team.
- Bitrix24 limits how many requests an app can make per second. When that limit is hit, the agent is told to wait and try again a few minutes later.
- Deals are found through the customer's main contact on the deal.
- Connecting through a Bitrix24 Market app (OAuth), instead of a webhook, is not available yet.
