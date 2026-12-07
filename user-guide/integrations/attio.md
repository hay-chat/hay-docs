---
layout: docs.njk
title: Attio
description: Connect your Attio CRM so your AI agent can recognise customers, keep their record, company and deals up to date, log notes, create tasks for your team and add leads from the chat to a list.
section: user-guide
---

## What is Attio?

Attio is a flexible CRM built around people, companies, deals and lists. Connecting it to Hay.chat lets your AI agent see who it is talking to in your CRM and leave a clean trail for your team: new contacts and companies, leads from the chat on the list you use as your pipeline, notes about what the customer asked, and follow-up tasks for the right person.

## How to Connect Attio

1. Go to **Integrations** → **Marketplace** in the Hay.chat dashboard
2. Find **Attio** and click **Connect**
3. Click **Connect with Attio**, sign in to Attio and approve the Hay.chat app

Only a workspace admin can approve the app. Hay.chat then works with the whole workspace, not as one member.

**Using an access token instead:** if the one-click connection is not available on your installation, set **Connection mode** to **Access token**. In Attio, open **Workspace settings** → **Developers**, create an integration and give it these scopes:

- Records: read and write
- Object configuration: read
- List configuration: read
- List entries: read and write
- Notes: read and write
- Tasks: read and write
- User management: read

Copy the integration's access token into Hay.chat. Hay.chat checks the token when you save.

### Settings

- **Default owner**: the email of the Attio member who owns deals the agent creates and is assigned the tasks it creates. Attio needs an owner for every deal. If you leave it empty, Hay.chat uses the member who connected Attio; with an access token, set it, or the agent cannot open deals.
- **Lead list**: the name of the list chat leads go to, for example `Inbound leads`. If you leave it empty, the agent has to name a list each time.

## What Hay.chat Can Do with Attio

The integration gives the agent 8 tools.

### Recognise the customer

- Look up the customer by email or phone: their name, emails, phone numbers and job title, their company, their deals with stage and value, and the lists they are on
- This only runs for a customer whose identity is verified, and only returns their own record

### Keep the contact up to date

- Create a person, with their company, when the customer is not in Attio yet
- Add a new name, email, phone number, job title or company to an existing person. Existing emails and phone numbers are kept
- Find the customer's company by its website, or add it. Email providers such as Gmail are never added as a company
- Changing an existing person only works for that verified customer. For anyone else the agent records the new details as a note, marked as unverified chat input

Attio stores phone numbers with their country code. When a customer gives a number without one, the agent asks for it.

### Deals

- Open a deal for a verified customer, or reuse their open deal with the same name instead of creating a duplicate. A deal the customer opens always starts at the first stage, and any amount they mention is not used: the stage and value are your team's call
- Move a deal to another stage, including won or lost, only when a team member asks (for example from the dashboard). When a customer says they want to go ahead or are not buying, the agent saves that as a note for your team instead

Deals are switched off in new Attio workspaces. A workspace admin turns them on in Attio's workspace settings, under objects. Until then the agent uses lists and notes instead.

### Notes and tasks for your team

- Add a note to the customer's record, or to one of their deals, with what they asked or what was promised
- Create a task ("call her back tomorrow at 3pm") linked to the customer and their deal, assigned to the deal's owner or your default owner. Times are read in the customer's time zone when the agent knows it

### Turn a chat into a lead

When a visitor asks about pricing, a demo or a quote, the agent adds them to your lead list, at a stage if you use one, and saves a note summarising the request. It links the visitor's existing record, or creates the person. For a list of companies it adds their company instead.

This works for any visitor, verified or not. An existing person is linked but never changed, an existing list entry keeps its stage, and the agent is not shown anything about them: it gets the same answer whether or not the visitor was already in Attio. Notes, tasks and leads from a visitor whose identity is not verified are marked "Unverified chat input" so your team checks them before acting.

## Limits

- The agent cannot delete or merge records, read emails or call recordings, edit custom objects or attributes, or complete tasks
- It does not browse your whole CRM: everything it does starts from one customer's email or phone
- Attio limits API use to 100 reads and 25 writes per second. The agent's requests count towards it like any other app
- When two people share a phone number, the agent uses the first one Attio returns
