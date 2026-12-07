---
layout: docs.njk
title: monday.com
description: Connect monday.com to Hay so your AI agent can find items on the boards you allow, read their latest updates, and open requests, add updates and change statuses on the boards you let it change.
section: user-guide
---

## What is monday.com?

monday.com is a work management platform where teams track support requests, leads, orders, bug reports and projects on boards. Connecting monday.com to Hay lets your AI agent answer questions from those boards during a conversation ("what's the status of my request 1042?", "did the team reply?"), and, if you allow it, open a new item (a support request, a lead, a bug report), add an update your team sees on the item, and change its status (for example to "Waiting for customer").

You decide which boards the agent can read and, separately, which ones it can change. Every other board stays invisible to it.

## How to Connect monday.com

1. In the Hay dashboard, go to **Integrations** → **Marketplace**, find **monday.com** and click **Connect**.
2. Choose a **Connection mode**:
   - **Connect with monday.com** (recommended): click **Connect**, sign in to monday.com and approve Hay.chat. The agent acts as the person who approved it, so it sees the boards that person can see.
   - **API token**: in monday.com, click your profile picture → **Developers** → **API token** → **Show**, copy the token and paste it into **API token** (it's stored encrypted).
3. In **Boards the assistant may read**, list the boards, one per line. The easiest way is to open each board in your browser and paste its link (it looks like `https://your-team.monday.com/boards/1234567890`). You can also type the board's exact name.
4. Optional: in **Boards the assistant may change**, list the boards where the agent may create items, add updates and change statuses. Leave it empty to keep monday.com read-only.
5. Optional but recommended for customer data: in **Customer email column**, type the title of the column that holds the customer's email (for example `Email`). See "Keeping customer items private" below.
6. Optional: in **Hidden columns**, list columns the agent must never see or change, separated by commas (for example `Internal notes, Deal value`).
7. Save. Hay checks the connection and that every board you listed is visible to the connected user. If a board isn't found, check the link and that the user can open that board in monday.com.

For technical details, see the plugin page on GitHub: [https://github.com/hay-chat/hay-core/tree/master/plugins/core/monday](https://github.com/hay-chat/hay-core/tree/master/plugins/core/monday)

## What Hay Can Do with monday.com

Once connected, your agent gets 6 monday.com tools:

- **List Boards**: see the boards it may use, their groups, columns and the labels of status and dropdown columns.
- **Find Items**: find items by a column value the customer gives, such as a ticket number, order number, email or item name.
- **Get Item**: read one item with all its columns and its latest updates, to tell the customer where their request stands.
- **Create Item**: open an item (a support request, a lead, a bug report) in a group of a board it may change, after confirming the details with the customer. Status and dropdown columns must use one of their existing labels, so the agent never invents new ones.
- **Add Update**: add an update to an item, such as what the customer said or a summary of the chat. Your team sees it on the item like any other update.
- **Change Status**: set a status column to one of its existing labels (for example "Waiting for customer" or "Done"). It reports the old and new status, so a mistake is easy to undo. Only your team can use it, for example from the dashboard: where a request or lead stands is your call, so when a customer asks for a change the agent adds an update for your team instead.

The agent never deletes items, boards or updates, and never changes board settings.

## Keeping customer items private

Boards like Support requests or Orders hold your customers' details, and anyone in a chat can type a ticket number. When you set **Customer email column**, every board that has that column is treated as customer data:

- The agent only finds, shows or changes items whose email matches the customer Hay verified in the conversation (for example a customer signed in on your website's chat).
- If the customer isn't verified, the agent can't open those items and offers to hand the conversation to your team instead.
- When it creates an item for a verified customer, their email is filled in for them.
- An email typed by a customer who isn't verified is never put in that column, because the item would then show up as that person's own. The agent adds it as an update on the new item, marked "Unverified chat input", and items opened by an unverified customer start with "[Unverified]".
- You and your team, testing in the playground, can see every item.

Boards without that column (a product roadmap, a public status board) can be read by anyone in the chat, so only list boards there that you're happy to share. If you let the agent change such a board, updates it adds for a customer are marked "Unverified chat input", since the item isn't theirs.

## Limits

- Searches match the whole value of a column (text columns ignore capital letters; email columns need the exact address). Some column types can't be searched, such as formulas, mirrors, files and tags.
- The agent can set text, long text, numbers, status, dropdown, date, email, phone, link and checkbox columns. It can't set people, files, connected boards, formulas or other calculated columns.
- Phone numbers need a country code (for example `+55 11 98765-4321`).
- monday.com limits how much each account can do through its API per minute and per day, depending on your plan. When a limit is reached the agent tells the customer it will come back to them, and tries again after the wait monday.com gives.
- Each search returns up to 20 items; the agent asks the customer for more detail when there are more.
