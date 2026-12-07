---
layout: docs.njk
title: Google Sheets
description: Connect Google Sheets to Hay so your AI agent can look up orders, bookings or prices in a spreadsheet, log requests such as leads or returns as new rows, and update the columns you allow.
section: user-guide
---

## What is Google Sheets?

Google Sheets is Google's online spreadsheet. Many businesses keep orders, bookings, price lists or a log of customer requests in one. Connecting Google Sheets to Hay lets your AI agent answer questions from those tabs during a conversation ("where is order 1042?", "how much is the blue shirt?"), log new requests as rows (a lead, a return, a callback), and, if you allow it, update a few columns on a customer's own row (a new phone number, a note).

You decide which tabs the agent can see, where it can add rows and which columns it can change.

## Hay.chat's own spreadsheet

For your privacy, Hay asks Google only for access to the files it creates itself. When you connect, Hay creates a spreadsheet called **Hay.chat customer service** in your Google Drive, with a **Requests** tab (Date, Email, Name, Phone, Request, Details) ready for the agent to log requests. Hay can't open any other file in your Drive.

To let the agent use data you already keep in another spreadsheet, copy that tab into Hay's spreadsheet: in your spreadsheet, right-click the tab at the bottom → **Copy to** → **Existing spreadsheet** → choose **Hay.chat customer service**. You can rename the spreadsheet, move it to another folder and share it with your team as usual.

Row 1 of each tab must hold the column names (the headers): the agent finds columns by their header.

## How to Connect Google Sheets

1. In the Hay dashboard, go to **Integrations** → **Marketplace**, find **Google Sheets** and click **Connect**.
2. Click **Connect with Google**, sign in with the Google account whose Drive should hold the spreadsheet, and allow access.
3. Click **Test the connection**. Hay creates the **Hay.chat customer service** spreadsheet in that account's Google Drive (or finds it, if it already exists).
4. Open the spreadsheet in Google Drive and copy in the tabs the agent should use (see above).
5. In **Tabs the assistant may read**, list those tabs, one per line (for example `Orders` and `Prices`). The agent can't see any other tab.
6. In **Tabs the assistant may add rows to**, list the tabs where it may log requests. It's `Requests` by default; leave it empty so the agent never adds rows.
7. In **Customer email column**, type the header of the column that holds the customer's email (`Email` by default). See "Keeping customer rows private" below.
8. Optional: in **Columns the assistant may change**, write one line per tab with the columns the agent may change, for example `Bookings: Phone, Notes`. Leave it empty so no row is ever changed. Keep status, payment and price columns out of this list.
9. Optional: in **Hidden columns**, list columns the agent must never see or fill, separated by commas (for example `Internal notes, Cost price, Status`).
10. Save and click **Test the connection** again. Hay checks that every tab you listed is in the spreadsheet.

For technical details, see the plugin page on GitHub: [https://github.com/hay-chat/hay-core/tree/master/plugins/core/google-sheets](https://github.com/hay-chat/hay-core/tree/master/plugins/core/google-sheets)

## What Hay Can Do with Google Sheets

Once connected, your agent gets 4 Google Sheets tools:

- **List Sheets**: see the tabs it may use, their columns, where it may add rows and which columns it may change. When you try it in the playground, it also shows the spreadsheet's link and the tabs that aren't enabled yet.
- **Find Rows**: look up rows by any column, using the value the customer gives: an order number, a booking reference, a product name. Matching ignores capital letters, accents and extra spaces, and can also look for part of a value.
- **Add Row**: log a request as a new row in a tab it may add to, after confirming the details with the customer. A Date column is filled in with the current date and time.
- **Update Row**: change the columns you listed on one row, and report the old and new values so a mistake is easy to undo.

The agent never deletes rows, and anything it writes is saved as plain text or numbers, never as a formula.

## Keeping customer rows private

Tabs like Orders or Bookings hold your customers' details, and anyone in a chat can type an order number. Every tab that has the **Customer email column** is treated as customer data:

- The agent only finds, shows or changes rows whose email matches the customer Hay verified in the conversation (for example a customer signed in on your website's chat).
- If the customer isn't verified, the agent can't open those rows and offers to hand the conversation to your team instead.
- When it adds a row for a verified customer, their email is filled in for them. A customer who isn't verified can still log a request, but the email they typed is saved followed by "(identity not verified)", so the row never shows up as someone else's.
- Only a verified customer's own rows can be changed, and only in the columns you listed. Rows in tabs without the email column (a price list, say) can only be changed by your team.
- You and your team, testing in the playground, can see every row.

Tabs without the email column can be read by anyone in the chat, so only list tabs there that you're happy to share.

## Limits

- Hay can only open spreadsheets it created. Pasting the link of a spreadsheet you made yourself won't work; copy its tabs into Hay's spreadsheet instead.
- Google allows about 60 reads and 60 changes per minute for each connected account. On a very busy day the agent may be told to wait a minute and try again.
- To stop a chat from filling your sheet with junk rows, customer conversations can only add a few rows in a short time: in any 10 minutes, 10 rows per verified customer and 30 rows in total from customers who aren't verified. Past that, the agent hands the conversation to your team instead. Your team in the playground has no limit.
- The agent reads up to 5,000 rows per tab. Split bigger tabs or archive old rows.
- Each search returns up to 20 rows; the agent asks the customer for more detail when there are more.
- Columns without a header, and hidden columns, are ignored.
