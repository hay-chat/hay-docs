---
layout: docs.njk
title: Pipedrive
description: Connect your Pipedrive CRM so your AI agent can recognise customers, keep their contact and deals up to date, log notes, schedule follow-ups for your sales team and turn chats into leads.
section: user-guide
---

## What is Pipedrive?

Pipedrive is a sales CRM built around a visual pipeline of deals. Connecting it to Hay.chat lets your AI agent see who it is talking to in your CRM and leave a clean trail for your sales team: new contacts, leads from the chat, notes about what the customer asked, and follow-ups on the right person's calendar.

## How to Connect Pipedrive

1. Go to **Integrations** → **Marketplace** in the Hay.chat dashboard
2. Find **Pipedrive** and click **Connect**
3. Click **Connect with Pipedrive**, sign in to Pipedrive and approve the Hay.chat app

Hay.chat works with your Pipedrive company as the user who approved the app, and sees only what that user can see. The connection renews itself. It ends if you uninstall the Hay.chat app in Pipedrive or if it goes unused for 60 days, in which case you click **Connect** again.

**Using an API token instead:** if the one-click connection is not available on your installation, set **Connection mode** to **API token**. Copy your personal API token in Pipedrive (click your account name at the top right → **Company settings** → **Personal preferences** → **API**) and enter your **Company domain**: the part before `.pipedrive.com` in your Pipedrive address, for example `acme` for `acme.pipedrive.com`. Hay.chat checks the token when you save. The agent acts as the user who owns the token, so consider a dedicated Pipedrive user for it.

## What Hay.chat Can Do with Pipedrive

The integration gives the agent 7 tools.

### Recognise the customer

- Look up the customer by email or phone: their contact details, organization (name, address, website), deals with their stage and value, open leads and upcoming activities
- When your team uses the agent from the dashboard, it can also read the last three internal notes. Customers never get your internal notes
- This only runs for a customer whose identity is verified, and only returns their own record

### Keep the contact up to date

- Create a contact, with their company, when the customer is not in Pipedrive yet
- Add a new name, email, phone number or company to an existing contact. Existing emails and phone numbers are kept
- Changing an existing contact only works for that verified customer. For anyone else the agent records the new details as a note marked as unverified, and its answer does not say whether the contact already existed

### Deals

- Open a deal for a verified customer, or reuse their open deal with the same title instead of creating a duplicate. A deal opened from a customer chat always starts in the first stage of its pipeline, without a value: your team decides what it is worth and how far it has got
- Your team (using the agent from the dashboard) can also choose the stage and value, move a deal to another stage, or mark it won or lost with a reason. Customers cannot move or close a deal, even their own

### Notes and follow-ups for your team

- Add a note to the customer's contact, and to their deal or lead, with what they asked or what was promised
- When the customer is not verified, their notes and follow-ups start with **[Unverified chat input: …]**, so your team knows the sender was not confirmed as that contact. If nobody in Pipedrive has the email or phone they gave, a contact is created for it
- Schedule a call, email, meeting or task ("call her back tomorrow at 3pm"), assigned to the deal's owner or the contact's owner. Times are read in the customer's time zone when the agent knows it

### Turn a chat into a lead

When a visitor asks about pricing, a demo or a quote, the agent creates a lead in **Leads Inbox** with a note summarising the request. It links the lead to the visitor's existing contact, or creates the contact and company. If the contact already has an open lead with the same title, the request is added to it.

This works for any visitor, verified or not. An existing contact is linked but never changed. For a visitor who is not verified, the agent is not told whether the contact or lead already existed, and the note is marked as unverified.

## Limits

- The agent cannot delete or merge records, convert leads to deals, manage products, send emails or edit custom fields
- It does not browse your whole pipeline: everything it does starts from one customer's email or phone
- Pipedrive limits API use per company per day, depending on your plan. The agent's lookups count towards it like any other app
- When two contacts share the same email, the agent uses the first one Pipedrive returns
