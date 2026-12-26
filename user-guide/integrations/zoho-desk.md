---
layout: docs.njk
title: Zoho Desk
description: Connect Zoho Desk so your AI agent can find customers' tickets, hand conversations to your team as tickets, reply, leave private comments, update tickets and answer from your knowledge base.
section: user-guide
---

## What is Zoho Desk?

Zoho Desk is a help desk where support teams manage tickets, customer contacts and a knowledge base. Connecting Zoho Desk to Hay.chat lets your AI agent work with your help desk during a conversation: it can show a customer their tickets and the latest replies, open a ticket when your team needs to take over, leave private comments for your agents, and answer questions from your public help articles.

## How to Connect Zoho Desk

1. Go to **Integrations** → **Marketplace** in the Hay.chat dashboard
2. Find **Zoho Desk** and click **Connect**
3. Optionally fill in **Default department** with the department new tickets should go to, exactly as it is named in Zoho Desk (for example `Support`). Leave it empty to use your portal's default department
4. Click **Connect with Zoho Desk**, sign in with the Zoho Desk agent Hay.chat should act as, choose your help desk portal if you have more than one, and approve the permissions Hay.chat asks for
5. You are sent back to Hay.chat and the connection is checked

There are no API keys to copy. The agent acts as the Zoho Desk agent who connected, so it sees and changes only the departments and tickets that agent can. A dedicated agent (for example "Hay.chat") makes it easy to see what the AI did. The connection renews itself; it ends if you revoke Hay.chat in your Zoho account settings under **Sessions** → **Connected Apps**.

Hay.chat asks to read and search tickets, contacts and articles, to create tickets (and the customer's contact when they are new), to reply to and update tickets, and to read your departments and support email addresses. It never asks to delete anything.

**Data centers:** Zoho keeps each account in one data center (US, EU, India, Australia, Japan, Canada, Saudi Arabia, Singapore or UAE). You don't need to choose: when you sign in, Zoho tells Hay.chat which one your help desk lives in, and Hay.chat connects and sends every request there. Zoho's China data center is not supported.

**Organization ID:** only if the connection fails with an organization error, open the **Advanced** tab and enter your Zoho Desk organization ID (in Zoho Desk: **Setup** → **Developer Space** → **API**).

For technical details, see the [plugin README on GitHub](https://github.com/hay-chat/hay-core/tree/master/plugins/core/zoho-desk).

## What Hay.chat Can Do with Zoho Desk

The integration gives the agent 7 tools.

### Customers and tickets

- **Find a customer's tickets** by email or phone: their contact and their 10 most recently updated tickets with number, subject, status and priority
- **Open a ticket** by its number to see its status, priority, department, whether an agent is assigned, the customer's original message and the latest public replies. Private comments and notes are never shown

### Handing off to your team

- **Create a ticket** with a subject and a summary of what the customer needs, optionally with the conversation, a priority and a department (by name, e.g. "Billing"). If the customer is not a contact yet, Zoho Desk creates the contact. The customer only sees a short neutral line as the ticket's message; the summary and conversation go in a private comment for your team
- **Add a private comment** to a ticket, visible only to your team
- When nobody on your team is available, Hay.chat can also raise a Zoho Desk ticket for the conversation by itself. The ticket holds the conversation, and a private comment holds the summary for your team and a link back to the conversation in Hay.chat. You can prefill the department, priority, classification and category

### Working on tickets

- **Reply** on a ticket. Zoho Desk emails the reply to the customer from the department's support address
- **Update** a ticket's status (open, on hold, escalated, closed) or priority (low, medium, high). Closing a ticket can send the customer Zoho Desk's closure email, if you have it turned on

### Knowledge base

- **Search help articles** and answer from them, with a link the customer can open. Only published articles visible to everyone are used, never drafts or articles meant for agents or signed-in users

Replies and ticket updates run straight away unless you turn on approval for them. See [Action approvals](/docs/user-guide/action-approvals/).

## Privacy and limits

- The agent only shows, replies to, comments on or changes a ticket when Hay.chat has verified who the customer is (for example a signed-in customer on your website chat), and only their own tickets. An email typed in the chat is not enough. Your team can look anyone up from the dashboard playground
- Anyone chatting can ask for a ticket to be opened, because that only adds a ticket for your team. A verified customer can only open a ticket for themselves. If Hay.chat could not verify that the customer owns the email or phone they gave, the private comment starts with "Identity not verified": check who you are talking to before sharing account details
- Only the standard statuses and priorities are used; custom ones you added in Zoho Desk are not offered
- The agent opens at most 3 tickets per customer email or phone in an hour, and at most 30 an hour in total for customers Hay.chat has not verified
- A reply needs a support email address in the ticket's department. Without one, the agent leaves a private comment instead
- New or changed tickets and articles can take a few minutes to show up in search
- Zoho Desk limits how many API calls a portal can make per day and at the same time, depending on your edition. When the limit is reached, the agent waits briefly and tries again, then hands off instead of retrying endlessly
