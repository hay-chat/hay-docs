---
layout: docs.njk
title: Brevo
description: Connect Brevo (formerly Sendinblue) to Hay so your AI agent can look up a customer's contact, handle newsletter sign-ups and opt-outs, update their details, open CRM deals, leave notes and record events.
section: user-guide
---

## What is Brevo?

Brevo (formerly Sendinblue) is an email and SMS marketing platform with contacts, lists, automations and a sales CRM. Connecting it to Hay lets your AI agent work with the customer's contact during a conversation: telling them which lists they're on, unsubscribing them when they ask, signing them up for the newsletter, updating their details, leaving a note for your team, or opening a deal when they ask for a quote.

## How to Connect Brevo

1. In Brevo, open **Settings → SMTP & API → API keys** and click **Generate a new API key**. Give it a name such as "Hay" and copy the key (it starts with `xkeysib-`). Brevo only shows it once.
   Use an API key, not an SMTP key or an MCP key.
2. In the Hay dashboard, go to **Integrations** → **Marketplace**, find **Brevo** and click **Connect**.
3. Paste the key into **API Key**. It is stored encrypted.
4. Save. Hay checks the key against your account and tells you if it is wrong.

If you have turned on **Block unknown IP addresses** under **Security → Authorized IPs** in Brevo, Brevo will refuse Hay's requests until you authorize the addresses Hay connects from. Ask Hay support for them, or leave the blocking off for API keys.

## What Hay Can Do with Brevo

- **Look up the customer**: name, phone, whether they're unsubscribed from all emails (blocklisted) and the lists they're on or left. Their other contact attributes are your own data, so the agent only sees them when your team tries it in the dashboard.
- **Update their details**: first and last name, phone (with country code) and any other contact attribute in your account, named as it appears in Brevo. Hay checks the value fits the attribute (a date, a number, one of your options). Creates the contact if the email is new. The email address itself can't be changed.
- **Newsletter sign-ups**: add the customer to a list they asked for, creating the contact if needed. A sign-up is only recorded for the verified customer's own email, never for an address typed in the chat or in the dashboard.
- **Leave one list**: take them off one list while their other lists keep sending.
- **Opt-outs**: when someone says "stop emailing me", Hay blocklists their email so they get no more marketing emails. It takes effect immediately.
- **Deals**: open a deal in your Brevo CRM when someone asks for a quote or demo, in the pipeline your playbook names (if they already have a deal with the same name, Hay uses that one), optionally with a note for your sales team. A customer's deal always starts in the first stage with no amount; your team sets those.
- **Notes**: leave a note on the contact, or on one of their deals, so your team sees what happened.
- **Custom events**: record an event such as `requested_callback` so your Brevo automations can react to it.

## Privacy and approvals

The agent only reads or changes the contact of the customer it is talking to, identified by the email Hay has verified for the conversation (a signed-in webchat customer, or the sender's address on an email channel). It won't act on an email someone simply types into the chat; anonymous visitors who want to stop emails are pointed to the unsubscribe link at the bottom of any email.

Opt-outs only go one way. Hay never removes someone from the blocklist and never re-subscribes a person who unsubscribed from all emails; if they want your emails again, the agent asks them to sign up through your website form. Your team can still lift a blocklist in Brevo.

Unsubscribes, list changes and detail updates count as **customer updates** in your action approval settings. That category runs without approval by default, so opt-outs are honoured straight away. We recommend leaving it that way. New deals and events count as other actions; notes as notes.

## Limits

- Brevo allows 10 contact requests per second on most plans. CRM requests (deals, notes, pipelines) may have a much lower hourly limit. When Brevo is busy the agent waits briefly or asks the customer to try again in a moment.
- Calculated attributes can't be set, and only deals linked to the customer's contact are visible to the agent.
- Events are recorded only for customers who are already contacts in Brevo.

For technical detail, see the [plugin README on GitHub](https://github.com/hay-chat/hay-core/tree/master/plugins/core/brevo).
