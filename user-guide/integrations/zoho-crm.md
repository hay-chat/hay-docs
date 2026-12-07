---
layout: docs.njk
title: Zoho CRM
description: Connect Zoho CRM so your AI agent can recognise customers, capture leads, move deals along and leave notes and follow-up tasks for your sales team.
section: user-guide
---

## What is Zoho CRM?

Zoho CRM is a customer relationship platform that keeps your leads, contacts, companies and deals in one place. Connecting it to Hay.chat lets your AI agent see who it is talking to, keep their details up to date, and hand sales questions to your team inside Zoho, without anyone leaving the conversation.

## How to Connect Zoho CRM

1. Go to **Integrations** → **Marketplace** in the Hay.chat dashboard
2. Find **Zoho CRM** and click **Connect**
3. Optionally fill in **Lead source** (for example `Chat`) so leads from conversations are easy to find in Zoho. It must be one of the Lead Source values in your Zoho CRM
4. Click **Connect with Zoho CRM**, sign in with a Zoho user who can see your Leads, Contacts and Deals, and approve the permissions Hay.chat asks for
5. You are sent back to Hay.chat and the connection is checked

There are no API keys to copy. The agent acts as the Zoho user who connected, so it sees and changes only what that user can. The connection renews itself; it ends if you revoke Hay.chat in your Zoho account settings under **Sessions** → **Connected Apps**.

Hay.chat asks to read and search leads, contacts, companies and deals, to create and update leads, contacts and deals, to create companies, notes and tasks, and to read your deal stages and organization settings. It never asks to delete anything.

**Data centers:** Zoho keeps each account in one data center (US, EU, India, Australia, Japan, Canada, Saudi Arabia or China). You don't need to choose: when you sign in, Zoho tells Hay.chat which one your account lives in, and Hay.chat connects and sends every request there.

**Pipelines:** if your Zoho CRM uses pipelines, open the **Advanced** tab and set **Default pipeline** to the pipeline new deals should go into, exactly as it is named in Zoho.

## What Hay.chat Can Do with Zoho CRM

The integration gives the agent 7 tools.

### Recognise the customer

- **Get customer**: find the customer by email or phone, as a contact or, if they are not a contact yet, as a lead. The agent sees their name, company, job title, phone and address, their deals with stage, amount and closing date, and on request the last few internal notes
- **Update contact details**: change the customer's own name, email, phone, mobile, job title, company or address. When the email changes, the old one is kept as the secondary email

### Sales

- **Create lead**: turn a sales question (pricing, a demo, a quote) into a new lead with what the visitor asked. If the person is already a contact or lead, the request is added to their record as a note instead of creating a duplicate
- **Find or create deal**: open a deal for the customer's contact, linked to their company. If they already have an open deal with that name, the agent uses it. A deal opened from a customer chat always starts in the first stage and without an amount: those are your team's call. When your team uses the agent from the dashboard, they can name the stage and amount
- **Update deal stage**: move a deal to another stage. The stage is matched to your own stage names, so "proposal" finds "Proposal/Price Quote". Only your team can use it, for example from the dashboard; when a customer says they accept a proposal or are not buying, the agent saves that as a note for your team instead

### Notes and follow-ups

- **Add note**: leave an internal note on the customer's contact, lead or deal
- **Create follow-up task**: create a task for your team (call back, send a quote) with a due date, linked to the customer and optionally their deal. "Tomorrow" or "Friday" are read in your Zoho CRM's time zone

## Privacy and limits

- The agent only reads or changes a customer's record, deals and stages when Hay.chat has verified who the customer is (for example a signed-in customer on your website chat), and only their own record. Your team can look anyone up from the dashboard playground
- Anyone chatting can leave a lead, a note or a follow-up request, because those only add information for your team. The agent never reveals details of an existing record to someone who is not its verified owner, and gets the same answer whether or not that person is already in Zoho CRM (if nobody is, a lead is created to hold the note). Notes, tasks and leads from a visitor whose identity is not verified are marked "Unverified chat input" so your team checks them before acting
- Deals belong to contacts in Zoho CRM. When a customer is still a lead, the agent records the request as a note and your team converts the lead
- Closed deals are reopened only by your team
- The agent never deletes records, converts leads, sends emails or touches quotes and invoices
- Zoho limits how many API calls an account can make per day. If the limit is reached, the agent says so and hands off instead of retrying endlessly
