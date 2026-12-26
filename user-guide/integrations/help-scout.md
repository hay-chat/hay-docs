---
layout: docs.njk
title: Help Scout
description: Connect your Help Scout account so your AI agent can hand conversations to your team with a summary, follow up on existing ones, and answer from your Help Scout Docs articles.
section: user-guide
---

## What is Help Scout?

Help Scout is a help desk where support teams answer customer emails and chats from shared inboxes. Connecting it to Hay.chat lets your AI agent work with that help desk: when a customer needs a person, the agent opens a Help Scout conversation for your team with a summary of the case, and when a customer asks about an earlier request, the agent can look it up.

## How to Connect Help Scout

1. Go to **Integrations** → **Marketplace** in the Hay.chat dashboard
2. Find **Help Scout** and click **Connect**
3. Click **Connect with Help Scout**, sign in to Help Scout and approve the Hay.chat app
4. If you have more than one inbox, type the inbox new conversations should go to in **Inbox for hand-offs**

Hay.chat acts with the permissions of the Help Scout user who approved the connection, so connect with a user who can access the inbox you hand conversations to. Hay.chat checks that the user can see at least one inbox when you connect. The connection is renewed automatically.

**Using your own Help Scout app instead:** if the one-click connection is not available on your installation, set **Connection mode** to **Your own Help Scout app**. In Help Scout, open **Your Profile** → **My Apps** → **Create My App** (any redirection URL will do), then paste the **App ID** and **App Secret** into Hay.chat. Hay.chat acts as the user who created the app.

### Docs search (optional)

To let the agent answer from your Help Scout Docs help center, add a **Docs API key**. In Help Scout, open **Your Profile** → **Security and Access** and copy the key under **Docs API**. Leave the field empty to keep Docs search off.

## What Hay.chat Can Do with Help Scout

The integration gives the agent up to 10 tools.

### Hand a conversation to your team

- Create a Help Scout conversation for the customer, in the inbox you chose, with their request in their own words
- Add an internal note with the agent's summary of the case: what the customer wants and what was already checked
- Every hand-off is tagged `hay-handoff`, so you can build a view or a workflow for it in Help Scout
- If Hay.chat could not verify that the customer owns the email they gave, the conversation is also tagged `hay-identity-unverified`. The customer's message then shows a short neutral line, and their request goes in the internal note, which starts with "Identity not verified". Check who you are talking to before sharing account details
- Your team replies from Help Scout as usual, and the customer gets the reply by email

### Follow up on conversations

- Look a customer up by email and see their recent conversations, including any that are still open
- Open a conversation by its number (for example #1234): status, assignee, tags and the latest messages
- Add an internal note, assign the conversation to a teammate, add or remove tags, and set it to active, pending or closed
- Reply to the customer on the conversation, or save the reply as a draft for your team to review

### Search your help center

- With a Docs API key, search your published Docs articles and answer from the best matches, with a link to the article
- Customers only get articles from public collections

## Privacy and safety

- The agent only looks a customer's history up for a customer whose identity is verified, and only their own
- The agent only opens a conversation for a verified customer whose email is on it (or for your team in the dashboard). A customer who is not verified cannot read a conversation, even by typing its email
- A customer who is not verified must give the email the conversation was opened with before the agent can add a note to it
- Replying, assigning, tagging and changing a conversation's status only work for a verified customer's own conversations (or from your team in the dashboard)
- Internal notes, phone call logs and your private notes about a customer are never shown to customers, and neither are your teammates' email addresses
- A reply to the customer is emailed in your team's name and cannot be unsent. If you use approvals, you can hold replies, assignments, tag changes and status changes for review

## Limits

- Help Scout limits API requests per account and per minute (changes count double). The agent waits and retries when the limit is reached
- Help Scout holds up to 100 messages per conversation. When a conversation is full or locked, the agent starts a new one instead
- The agent opens at most 3 hand-offs per customer email in an hour, and at most 30 an hour in total for customers Hay.chat has not verified
- The agent cannot delete conversations or customers, edit customer profiles, or change inbox and workflow settings
