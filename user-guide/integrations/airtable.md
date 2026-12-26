---
layout: docs.njk
title: Airtable
description: Connect Airtable to Hay so your AI agent can look up orders, bookings or customers in your tables, add new rows and update fields, only in the tables you allow.
section: user-guide
---

## What is Airtable?

Airtable is a spreadsheet-style database that many businesses use to track orders, bookings, customers, stock and requests. Connecting Airtable to Hay lets your AI agent answer questions from those tables during a conversation ("where is order 1042?", "is my booking for Saturday confirmed?"), and, if you allow it, add rows (a booking request, a lead, a return) and update fields (a new delivery date, a changed phone number).

You decide which tables the agent can see and which ones it can change. Every other table stays invisible to it.

## How to Connect Airtable

1. In Airtable, open [airtable.com/create/tokens](https://airtable.com/create/tokens) and click **Create token**.
2. Give it a name (for example "Hay") and add these scopes:
   - `schema.bases:read`, so Hay can read your tables' names and fields
   - `data.records:read`, so the agent can look up rows
   - `data.records:write`, only if you want the agent to add or change rows
3. Under **Access**, add the bases the agent may use, then create the token and copy it (it starts with `pat`).
4. In the Hay dashboard, go to **Integrations** → **Marketplace**, find **Airtable** and click **Connect**.
5. Paste the token into **Personal Access Token** (it's stored encrypted).
6. In **Tables the assistant may read**, list the tables, one per line, as `Base name / Table name` (for example `Shop / Orders`). You can also paste the table's link from your browser's address bar.
7. Optional: in **Tables the assistant may change**, list the tables where the agent may add rows and update fields. Leave it empty to keep Airtable read-only.
8. Optional but recommended for customer data: in **Customer email field**, type the name of the field that holds the customer's email (for example `Email`). See "Keeping customer rows private" below.
9. Optional: in **Fields customers may change**, list the fields a customer may change on an existing row through the agent, separated by commas (for example `Date, Guests`). Leave it empty and customers can't change rows at all; your team still can. Keep status, payment and price fields out of this list.
10. Optional: in **Hidden fields**, list fields the agent must never see or change, separated by commas (for example `Internal notes, Cost price`).
11. Save. Hay checks the token and that every table you listed exists. If a table isn't found, check its spelling and that its base was added to the token. If you set **Customer email field**, at least one listed table must have a field with that exact name.

For technical details, see the plugin page on GitHub: [https://github.com/hay-chat/hay-core/tree/master/plugins/core/airtable](https://github.com/hay-chat/hay-core/tree/master/plugins/core/airtable)

## What Hay Can Do with Airtable

Once connected, your agent gets 4 Airtable tools:

- **List Tables**: see the tables it may use, their fields and the options of select fields. When you try it in the playground, it also lists the tables your token can see that aren't enabled yet, to help you pick.
- **Find Rows**: look up rows by any field, using the value the customer gives: an order number, a booking reference, an email, a product name. Matching ignores capital letters and extra spaces, and can also look for part of a value.
- **Add Row**: add a row to a table it may change, after confirming the details with the customer. Select fields must use one of their existing options, so the agent never invents new ones.
- **Update Row**: change one or more fields on a single row of a table it may change. Only the fields it names change, and it reports the old and new values so a mistake is easy to undo. For a customer, only the fields listed in **Fields customers may change** can be changed; anything else (for example a Status or Paid field) is passed to your team.

The agent never deletes rows.

## Keeping customer rows private

Tables like Orders or Bookings hold your customers' details, and anyone in a chat can type an order number. When you set **Customer email field**, every table that has that field is treated as customer data:

- The agent only finds, shows or changes rows whose email matches the customer Hay verified in the conversation (for example a customer signed in on your website's chat).
- If the customer isn't verified, the agent can't open those rows and offers to hand the conversation to your team instead.
- When it adds a row for a verified customer, their email is filled in for them. A customer who isn't verified can still add a row (a booking request, say), but can't put an email in the customer email field, so the row never shows up as someone else's.
- You and your team, testing in the playground, can see every row.

Tables without that field (a product catalog, opening hours, an FAQ table) can be read by anyone in the chat, so only list tables there that you're happy to share.

Give every table in **Tables the assistant may change** the customer email field. A changeable table without it has rows that belong to nobody: any visitor can add rows, and the fields customers may change can be changed on any row. When you try **List Tables** in the playground, the agent warns you about such tables.

## Limits

- Airtable allows 5 requests per second per base. On a busy base the agent may be told to wait about 30 seconds and try again.
- The agent can't write attachments, collaborator fields, or fields Airtable calculates (formulas, rollups, lookups, counts, auto numbers, created/modified times).
- Linked-record fields take the linked row's id, which the agent gets by looking that row up first.
- Each search returns up to 20 rows; the agent asks the customer for more detail when there are more.
- Airtable's knowledge import (bringing a whole table into your knowledge base as documents) isn't available yet. Use Find Rows for lookups.
