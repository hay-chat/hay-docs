---
layout: docs.njk
title: Drip
description: Connect Drip so your AI agent can look up subscribers, capture leads from the chat, keep tags and details up to date, trigger your workflows and unsubscribe customers who ask.
section: user-guide
---

## What is Drip?

Drip is an email marketing platform for online stores. It holds your subscribers, their tags and custom fields, the email series campaigns and workflows they are on, and what they have spent with you.

Connecting Drip to Hay.chat lets your AI agent see who a customer is in your email marketing, turn a chat into a lead, tag customers and trigger your workflows, and stop emailing someone the moment they ask.

## How to Connect Drip

1. In Drip, open **User Settings** and copy your **API Token**
2. Note your **account ID**: the number after `getdrip.com/` in the address bar of your Drip dashboard
3. In the Hay.chat dashboard, go to **Integrations** → **Marketplace**
4. Find **Drip** and click **Connect**
5. Paste the **API token** and **account ID** and save. Hay.chat checks them straight away.

Changes the agent makes appear in Drip as made by the user who owns the API token, so use a user who can edit subscribers.

### Leads and automations (optional)

- **Lead event name**: the custom event Drip records when the agent captures a lead from the chat (default `Lead captured in chat`). Use it as the trigger of a workflow, or to build a segment of chat leads.
- **Campaigns and workflows the agent may start**: the names of the email series campaigns and workflows the agent may put a customer on, separated by commas. Leave it empty and the agent starts none. Only active ones are used.

## What Hay.chat Can Do with Drip

### Find a subscriber

Look up a customer by email and see:

- Whether they are subscribed or unsubscribed from all mailings, and whether their address bounces
- Name and tags
- The email series campaigns they are on

The agent only looks up a customer whose identity is verified, and only their own record. Custom fields, lifetime value and lead score are your own data about the customer, so the agent only sees them when your team tries it in the dashboard.

### Capture a lead

When a visitor leaves their email in the chat, the agent creates them as a subscriber with what they shared (name, phone, location, tags, your custom fields) and records your lead event, so your workflows pick them up. If the visitor says no to marketing emails, that is saved too. A yes is only saved as consent for a verified customer giving their own email, never on the agent's word for an email typed in the chat.

This works for visitors who are not verified, because capturing new leads is the point. If the email already belongs to one of your subscribers, the agent only records the lead event and changes nothing else on their record.

### Update a subscriber

- **Save subscriber**: update the customer's name, phone, address, time zone or custom fields. Only your team can change an email address
- **Tag subscriber**: add or remove tags

These only change the verified customer's own record.

### Record an event

The agent can record a custom event on the customer, such as `Contacted support` or `Asked about returns`, with details like the topic or order number. Use those events to trigger workflows or build segments in Drip.

### Start a campaign or workflow

When a verified customer asks for it, the agent can put them on an email series campaign or start them on a workflow from the list you allowed. Because this is the customer's own sign-up, it is never done for an email typed in the chat or in the dashboard. It never does this for someone who unsubscribed. Campaigns with double opt-in send their confirmation email first.

### Unsubscribe from all emails

When a verified customer asks to stop receiving marketing emails, the agent unsubscribes them from all Drip mailings at once. A visitor who is not verified is pointed to the unsubscribe link at the bottom of any of your emails.

### Approval

Capturing leads, updating subscribers, tags and unsubscribing count as changing customer data; recording events and starting campaigns or workflows count as other changes. If you turned on approval for those kinds of actions, the agent asks before doing them.

## Limits

- Drip allows 3,600 API requests an hour per account. If the limit is hit, the agent says so instead of retrying.
- The integration does not send broadcasts, edit campaigns or workflows, delete subscribers, or resubscribe someone who unsubscribed.
- Lifetime value is shown in your store's currency, as Drip records it.
