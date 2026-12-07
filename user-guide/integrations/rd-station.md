---
layout: docs.njk
title: RD Station
description: Connect RD Station Marketing and RD Station CRM so your AI agent can capture leads from the chat, keep contacts and tags up to date, and open deals, notes and follow-up tasks for your sales team.
section: user-guide
---

## What is RD Station?

RD Station is a Brazilian marketing and sales suite. **RD Station Marketing** holds your leads, their tags, their lifecycle stage and the conversions that feed your automation flows. **RD Station CRM** holds your deals, sales pipelines, notes and tasks.

Connecting them to Hay.chat lets your AI agent turn a chat into a lead, look up who a customer is, and hand warm leads to your sales team without anyone copying details by hand. You can connect either product on its own, or both.

## How to Connect RD Station

1. Go to **Integrations** → **Marketplace** in the Hay.chat dashboard
2. Find **RD Station** and click **Connect**
3. Follow the setup steps. Each product is optional, so skip the one you don't use.

### RD Station Marketing

Click **Connect RD Station Marketing**, sign in to RD Station Marketing and approve the Hay.chat app. The connection renews itself. Hay.chat gets the same access as the user who approved it, so use an account that can see and edit contacts.

### RD Station CRM

1. In RD Station CRM, open your profile and copy the token under **Token da instância**
2. Paste it into **RD Station CRM token** and save

Deals, notes and tasks the agent creates appear as created by the user who owns the token. Hay.chat checks the token when you save.

### Where leads go

- **Conversion name**: the conversion that leads captured in the chat get in RD Station Marketing (default `hay-chat`). Use it to trigger an automation flow or build a segment of chat leads.
- **CRM sales pipeline**: the pipeline that new deals go to. Leave it empty to use your default pipeline. New deals start in the pipeline's first stage, unless the agent is told a stage.

## What Hay.chat Can Do with RD Station

The integration gives the agent up to 7 tools. Only the tools of the products you connected are available.

### Find a contact (both products)

- Look up a customer by email or phone
- From Marketing: name, company, job title, tags, lifecycle stage (lead, qualified lead, customer), whether they are marked as an opportunity, and their latest conversions
- From CRM: the contact and their deals, with pipeline, stage, owner and whether each is open, won, lost or paused

The agent only looks up a customer whose identity is verified, and only their own contact.

### Capture a lead (Marketing)

**Record conversion** creates or updates the lead in RD Station Marketing with a conversion, so your usual automation flows run. The agent uses it when a visitor leaves their details in the chat, or to mark that a customer talked to support. It can include name, company, phone, tags, custom fields and the visitor's consent to receive marketing communications.

Because capturing new leads is the point, this tool works for visitors who are not verified, with limits so nobody can change someone else's contact by typing their email:

- Only your **Conversion name** is used, and tags and custom fields are left out
- Name, company and the other details are saved only for a new lead. An existing contact's details are not changed
- Consent to marketing is only recorded when the customer's identity is verified and it is their own email or phone

### Update a contact (Marketing)

- **Save contact**: update the customer's name, job title, company, phone, city, state, country, website and your custom fields (the agent can use the field's label, e.g. "Plano de interesse")
- **Tag contact**: add or remove tags

These only change the verified customer's own contact.

### Work with deals (CRM)

- **Create deal**: open a deal for the customer in your pipeline, creating their CRM contact or linking the existing one, with a first note about what they asked for. If they already have an open deal with the same name, the agent uses that one instead of creating a duplicate.
- **Add note to deal**: leave the sales team a note on the customer's open deal
- **Create follow-up task**: schedule a call, email, WhatsApp, meeting or other task on the deal, with a date and time (Brasília time), assigned to the deal's owner

For a visitor who is not verified, the agent can only create a deal, and is only told that the request was passed to your team: it does not learn whether the contact or deal already existed, and it never gets deal IDs. Notes and tasks go only on the verified customer's own deal (or any deal, when your team asks in the dashboard); for anyone else the agent gets the same refusal whether or not a deal exists, and passes the request on with a new deal and a note instead.

When a new deal is linked to an existing CRM contact, Hay.chat reads the whole contact and saves it back with the new deal added, so none of its details are lost.

### Approval

Updating contacts, tags and deals counts as changing customer data, and notes and tasks count as notes. If you turned on approval for those kinds of actions, the agent asks before doing them.

## Limits

- RD Station Marketing allows each contact to be updated or tagged about 24 times a day. If a limit is hit, the agent says so instead of retrying.
- The integration does not send email campaigns, delete contacts or deals, or mark deals as won or lost.
