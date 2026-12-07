---
layout: docs.njk
title: Movidesk
description: Connect Movidesk so your AI agent can find customers and their tickets, hand conversations to your team as tickets, and add public replies and internal notes.
section: user-guide
---

## What is Movidesk?

Movidesk (part of Zenvia) is a Brazilian help desk where support teams manage tickets and customer records. Connecting Movidesk to Hay lets your AI agent work with your help desk during a conversation: it can see a customer's recent tickets, tell them where a request stands, open a ticket when your team needs to take over, and leave replies and notes on tickets.

## How to Connect Movidesk

1. In Movidesk, choose the agent Hay.chat will write as. A dedicated agent (for example "Hay.chat") makes it easy to see what the AI did. Note the email registered on that agent.
2. Go to **Configurações** → **Conta** → **Parâmetros**, open the **Ambiente** tab and copy the API key. If there is none, click **Gerar nova chave**. Generating a new key disables the old one, so any other tool using it stops working until you update it there too.
3. In the Hay dashboard, go to **Integrations** → **Marketplace**, find **Movidesk** and click **Connect**.
4. Fill in the fields:
   - **API key**: the key you copied. It is stored encrypted.
   - **Agent email**: the email of the agent from step 1.
5. Save. Hay checks the key against your account right away and tells you if the key is wrong or no agent has that email.

For technical details, see the [plugin README on GitHub](https://github.com/hay-chat/hay-core/tree/master/plugins/core/movidesk).

## What Hay.chat Can Do with Movidesk

The integration gives the agent 5 tools.

### Customers and tickets

- **Find a customer** by email, with their 5 most recently updated tickets. A customer can only look up themselves.
- **Open a ticket** by its number to see its status, category, urgency, whether someone is assigned, and the latest public messages. Internal notes are never shown. Only a verified customer can open their own tickets.

### Handing off to your team

- **Create a ticket** with a subject and a summary of what the customer needs, optionally with the conversation and tags. The customer only sees a short neutral message; the summary and conversation go in an internal note for your team. Every ticket Hay.chat opens is tagged `hay_chat_handoff`, so you can build a view or trigger on it.
- If the customer is already registered in Movidesk with that email, the ticket is filed under them. Otherwise Hay.chat registers them as a new customer.
- If the customer is not verified (Hay.chat could not confirm they own the email or phone they typed), the ticket is also tagged `hay_identity_unverified` and its internal note starts with "Identity not verified". Check who you are talking to before sharing account details. A phone number an unverified customer typed is written in the internal note, not saved on their Movidesk customer record.
- When nobody on your team is available, Hay.chat can also raise a Movidesk ticket for the conversation by itself. The customer sees a short neutral message; an internal note holds the summary, the conversation and a link back to it in Hay.chat. You can prefill the category, urgency and tags (type the category and urgency exactly as they are named in Movidesk).

### Working on tickets

Replies and notes only work on a verified customer's own tickets (or from your team in the dashboard). Typing the email on a ticket is not enough.

- **Add a public reply** to a ticket. It shows in the ticket history your customer sees, and Movidesk may email it to them, depending on your account's notification settings.
- **Add an internal note** to a ticket, visible only to your team.

Replies run straight away unless you turn on approval for them. See [Action approvals](/docs/user-guide/action-approvals/).

## Limits

- Everything is written as the agent whose email you entered, and the API key gives access to your whole Movidesk account.
- Movidesk allows 10 API requests per minute per account (ask Movidesk support if you need more). Each tool uses one or two. When the limit is reached, the AI tells the customer to try again shortly instead of waiting.
- Movidesk blocks the API for at least a minute after three failed requests in a row.
- Only tickets updated in the last 90 days can be found or opened.
- Customers are looked up by email only. A customer who only gave a phone number is registered as a new customer when a ticket is opened for them.
- New tickets and changes can take a few minutes to show up in Movidesk's search.
