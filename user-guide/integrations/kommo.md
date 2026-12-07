---
layout: docs.njk
title: Kommo
description: Connect your Kommo CRM (formerly amoCRM) so your AI agent can recognise customers, hand sales conversations to your team as leads, move leads through your pipeline, and leave notes and tasks for your team.
section: user-guide
---

## What is Kommo?

Kommo (formerly amoCRM) is a sales CRM built around messaging and a visual pipeline of leads. Connecting it to Hay.chat lets your AI agent see who it is talking to in your CRM and leave a clean trail for your sales team: new leads from the chat, notes about what the customer asked, and tasks for the right person.

## How to Connect Kommo

Kommo connects with a long-lived token from a private integration in your own Kommo account. You need to be a Kommo account administrator.

1. In Kommo, go to **Settings** → **Integrations** and click **Create integration**
2. Choose **Private**, give it a name (for example "Hay.chat") and leave **Redirect URL** empty. Save
3. Open the integration's **Keys and scopes** tab and click **Generate long-lived token**
4. Pick an expiry date (from 1 day up to 5 years) and copy the token. Kommo shows it only once
5. In the Hay.chat dashboard, go to **Integrations** → **Marketplace**, find **Kommo** and click **Connect**
6. Enter your **Kommo subdomain**: the part before `.kommo.com` in your Kommo address, for example `acme` for `acme.kommo.com`
7. Paste the **Long-lived token** and save. Hay.chat checks the token with Kommo when you save

The agent works with the rights of the administrator who created the token. When the token expires, or if you click **Revoke access** on the integration's **Authorization** tab, the agent loses access until you generate a new token and paste it into Hay.chat.

## What Hay.chat Can Do with Kommo

The integration gives the agent 7 tools.

### Recognise the customer

- Check whether the customer is in Kommo, by email or phone number in any format
- Look up their contact details and their leads, with pipeline, stage, value and whether each lead is open, won or lost
- This only runs for a customer whose identity is verified, and only returns their own record. Your team can look up anyone when using the agent from the dashboard

### Hand a sales conversation to your team

When a customer asks about pricing, a quote or a demo, the agent creates a lead linked to their contact, with a note summarising the request. If nobody in Kommo has that email or phone, the contact is created too. The lead goes to the first stage of your main pipeline, or of another pipeline the playbook names; the agent can list your pipelines and stages to pick the right one. A lead opened from a customer chat always starts in the first stage and without a value: those are your team's call. When your team uses the agent from the dashboard, they can name the stage and value.

This works for any visitor, verified or not. An existing contact is linked but never changed. For a verified customer, an open lead with the same name is reused instead of creating a duplicate. For a visitor who is not verified, the agent is not told whether the contact already existed, and the note starts with **[Unverified chat input]** so your team knows the sender was not confirmed.

### Move a lead through the pipeline

- Move a lead to another stage by name, for example "Proposal sent", or to a stage in another pipeline, or close it as won or lost
- This is for your team only, when they use the agent from the dashboard. When a customer says they want to go ahead or are not buying, the agent saves that as a note for your team instead of moving the lead

### Notes and tasks for your team

- Add a note to the customer's contact or to one of their leads, with what they asked or what was promised
- Create a task ("call her back tomorrow at 3pm"): a follow-up or a meeting, with a deadline, assigned to the person responsible for the lead or contact. Without a time, the task is due at the end of the day
- Notes and tasks from a visitor who is not verified start with **[Unverified chat input]**

## Limits

- The agent cannot delete or merge records, manage companies, tags, products or custom fields, or reply in Kommo chats
- It does not browse your whole pipeline: everything it does starts from one customer's email or phone, or a lead the agent already found
- Kommo allows 7 API requests per second per account, and can block integrations that keep going over it. The agent's requests count towards it like any other integration
- When two contacts share the same email, the agent uses the first one Kommo returns
- Tasks use Kommo's two built-in task types, follow-up and meeting
