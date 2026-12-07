---
layout: docs.njk
title: ActiveCampaign
description: Connect ActiveCampaign to Hay so your AI agent can look up a customer's contact, handle newsletter sign-ups and opt-outs, tag contacts, leave notes and open or move deals.
section: user-guide
---

## What is ActiveCampaign?

ActiveCampaign is an email marketing, automation and CRM platform: contacts, lists, tags, automations and a deals pipeline. Connecting it to Hay lets your AI agent work with the customer's contact during a conversation: telling them which lists they're on, unsubscribing them when they ask, signing them up for the newsletter, tagging them, leaving a note for your team, or opening a deal when they ask for a quote.

## How to Connect ActiveCampaign

1. In ActiveCampaign, go to **Settings → Developer**. Copy the **URL** (it looks like `https://youraccount.api-us1.com`) and the **Key**.
   The key acts as the ActiveCampaign user it belongs to. Use a user who may edit contacts, lists, tags and deals.
2. In the Hay dashboard, go to **Integrations** → **Marketplace**, find **ActiveCampaign** and click **Connect**.
3. Paste the URL into **API URL** and the key into **API Key**. The key is stored encrypted.
4. Optional: to let the agent record custom events, go to **Settings → Tracking** in ActiveCampaign, turn on **Event Tracking**, and copy the **account ID** (shown under *Event Tracking API*) and the **event key** into the two event tracking fields.
5. Save. Hay checks the key against your account and tells you if the URL or key is wrong.

Use the API URL from the Developer page, not the address you log in at (`youraccount.activehosted.com`). Hay refuses the login address.

## What Hay Can Do with ActiveCampaign

- **Look up the customer**: name, phone, the lists they're subscribed to or left, their tags and their deals (value, pipeline, stage, open/won/lost). Filled-in custom fields are only shown when your team tries it in the dashboard, since they often hold your own notes about the customer.
- **Update their details**: first and last name, phone and custom fields (named as they appear in ActiveCampaign). Creates the contact if the email is new.
- **Newsletter sign-ups**: subscribe the customer to a list they asked for, creating the contact if needed. A sign-up is only recorded for the verified customer's own email, never for an address typed in the chat or in the dashboard.
- **Opt-outs**: unsubscribe them from one list, or from every list when they say "stop emailing me". It takes effect immediately.
- **Tags**: add or remove one of your existing tags. The agent never creates new tags; ask it to use the exact names your team set up.
- **Notes**: leave a note on the contact, or on one of their deals, so your team sees what happened.
- **Deals**: open a deal when someone asks for a quote or demo (if they already have an open deal with the same title, Hay uses that one). A customer's deal always starts in the first stage with no value; your team sets those. Moving a deal to another stage is only done by your team from the dashboard, never from a customer conversation.
- **Custom events** (only with event tracking set up): record an event such as `requested_callback` so your automations can react to it.

Tags, events and new deals can start automations you built in ActiveCampaign, so a playbook step like "tag the contact `wants-demo`" can trigger your follow-up emails.

## Privacy and approvals

The agent only reads or changes the contact of the customer it is talking to, identified by the email Hay has verified for the conversation (a signed-in webchat customer, or the sender's address on an email channel). It won't act on an email someone simply types into the chat; anonymous visitors who want to stop emails are pointed to the unsubscribe link at the bottom of any email.

Unsubscribes and sign-ups count as **customer updates** in your action approval settings. That category runs without approval by default, so opt-outs are honoured straight away. We recommend leaving it that way.

## Limits

- ActiveCampaign allows 5 API requests per second per account. When it's busy the agent waits briefly or asks the customer to try again in a moment.
- Someone who unsubscribed from a list can only be subscribed again through the API if the ActiveCampaign user has the resubscribe permission. Otherwise the agent asks them to sign up through your website form.
- Won or lost deals aren't moved; the agent hands those to your team.
- Only deals where the customer is the primary contact are shown and changed.

For technical detail, see the [plugin README on GitHub](https://github.com/hay-chat/hay-core/tree/master/plugins/core/activecampaign).
