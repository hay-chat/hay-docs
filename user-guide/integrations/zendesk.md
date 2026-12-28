---
layout: docs.njk
title: Zendesk
description: Connect your Zendesk account so your AI agent can manage tickets, customers, and support workflows for you.
section: user-guide
---

## What is Zendesk?

Zendesk is a popular customer service platform where support teams manage tickets, customers, and help center content. Connecting Zendesk to Hay lets your AI agent work directly with your help desk — looking up and creating tickets, finding customer records, and searching your Zendesk data as part of a conversation, without anyone switching tools.

## How to Connect Zendesk

1. In the Hay dashboard, go to **Integrations** → **Marketplace**.
2. Find **Zendesk** and click **Connect**.
3. Fill in the configuration fields:
   - **Zendesk Subdomain** — your Zendesk subdomain, e.g. "mycompany" from mycompany.zendesk.com.
   - **Admin Email** — the email address of the Zendesk admin user the connection will act as.
   - **API Token** — a Zendesk API token. Generate one in Zendesk under **Admin Center** → **APIs** → **API Tokens**. The token is stored encrypted.
4. Save. Hay tests the connection against your Zendesk account right away and tells you if the subdomain, email, or token is wrong.

A **Setup Guide** page is also available inside the plugin's settings if you need a walkthrough. For self-hosted or advanced setups, see the plugin README on GitHub: https://github.com/hay-chat/hay-core/tree/master/plugins/core/zendesk

## What Hay Can Do with Zendesk

Once connected, your AI agent gets a full set of Zendesk actions:

- **Tickets** — list, look up, create, update, and delete tickets.
- **Users** — list, look up, create, update, and delete users (customers and agents).
- **Organizations** — list, look up, create, update, and delete organizations.
- **Agent groups** — list, look up, create, update, and delete groups.
- **Macros** — list, look up, create, update, and delete macros.
- **Views** — list, look up, create, update, and delete views.
- **Triggers** — list, look up, create, update, and delete triggers.
- **Automations** — list, look up, create, update, and delete automations.
- **Help Center articles** — list, look up, create, update, and delete articles.
- **Search & stats** — search across your Zendesk data, get Zendesk Talk statistics, and list Zendesk Chat conversations.

Your agent picks the right action automatically based on the conversation — for example, when a customer asks about an existing request, the agent can find the ticket and report its status, or open a new ticket when something needs follow-up. You can enable or disable individual tools in the plugin settings.

In customer conversations, a customer can open a ticket, and read and comment on their own tickets only. Listing them needs a verified email address. Users, organizations, groups, macros, views, triggers, automations, search, Talk statistics and Chat conversations are for your team only.

## Let the AI Answer Zendesk Tickets

Zendesk can also be a channel: new tickets and customer replies reach your AI agent, and its answers go back on the ticket as public comments. Zendesk sends them to the customer the way it sends any agent reply, by email for email tickets.

1. In the Zendesk plugin settings, turn on **Answer tickets with the AI** and save.
2. Hay adds two things to your Zendesk account: a webhook named **Hay.chat channel**, and a trigger that sends it every public ticket comment. You don't need to set anything up in Zendesk.

How it works:

- **One ticket is one conversation.** The ticket's subject becomes the conversation title, and every customer reply on the ticket continues the same conversation in Hay. Conversations from Zendesk show **Zendesk** as their channel.
- **The customer is the ticket's requester.** Hay matches them by email address, so someone who also writes to your [email inbox](/docs/user-guide/integrations/email-inbox/) is the same customer in Hay. The requester counts as verified, for looking up their own data, only when Zendesk has verified them and the ticket has no CCs or followers.
- **The AI writes as the Zendesk user whose API token you entered.** Use a dedicated Zendesk user for the connection, so the AI's comments are easy to tell apart from a person's.
- **When an agent replies on the ticket, the AI stops answering it**, the same as when someone takes over a conversation in Hay.
- **Hand-off tickets are left alone.** Tickets Hay opens for your team from other channels (tagged `hay_chat_handoff`) do not start a second conversation.
- **The search and ticket actions keep working** whether this setting is on or off.

Turning the setting off, or disabling the Zendesk plugin, removes the webhook and the trigger from your Zendesk account.

Good to know:

- Hay needs a public HTTPS address for Zendesk to reach it. A self-hosted Hay running on `localhost` or plain HTTP cannot receive tickets; the plugin logs this and keeps the other Zendesk actions working.
- Attachments on a ticket comment are not passed to the AI yet; only the comment's text is.
- If the Zendesk plugin is disabled while it isn't running, the webhook and trigger may stay in Zendesk. Delete the **Hay.chat channel** webhook and its trigger in Zendesk's Admin Center if that happens.
