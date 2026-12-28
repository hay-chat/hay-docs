---
layout: docs.njk
title: Inbox
description: The Inbox shows only the conversations that need a person right now, with one-tap take over, quick questions from the AI, and spam you can check.
section: user-guide
navGroup: Core Features
navOrder: 20
---

## What is the Inbox?

**Inbox** sits right below **Dashboard** in the sidebar. It is not a report: it lists only conversations that need a person. On a phone you land on the Inbox when you open Hay; on a desktop you land on the Dashboard.

The headline says how many conversations are waiting for a human ("Nothing is waiting for a human", "3 conversations are waiting for a human") and the line below it shows the longest wait or how many conversations the AI is handling. A badge on the sidebar entry (and the bell in the top bar on phones) shows the waiting count. The page updates live.

![The Inbox with an action waiting for approval, a question for the team and conversations waiting for a human](images/inbox/overview.png)

## The lists

- **Waiting for a human** - conversations the AI handed off, longest wait first. Each row shows the customer, the AI's summary, the channel and how long they have waited. Click **Take over** to pick one up: the AI stops replying and the conversation opens for you. **Open** just opens it.
- **You're handling** - conversations you have taken over.
- **Teammates are handling** - conversations a colleague has taken over, with **Handled by** their name.

When nothing is waiting the page says **All quiet**.

## Questions for the team

When the AI doesn't know a fact, it can ask your team and keep answering the customer's other questions meanwhile. These appear under **Questions for the team** with what the customer wrote. For each one:

![A question for the team, with the answer box (1), the Send as written switch (2), Save to knowledge (3) and Send answer (4)](images/inbox/question-for-the-team.png)

1. Type **Your answer**.
2. Choose how it goes out. With the **Send as written** switch on, your words go to the customer exactly as you wrote them. With it off, the AI passes your answer on in the customer's language, using only what you wrote.
3. **Save to knowledge** is ticked by default, which keeps the answer for next time. Untick it to send the answer without saving it.
4. Click **Send answer**, or **Dismiss**.

If nobody answers in time the customer is told the team will reply and the chat moves to **Waiting for a human**. Team members also get a notification and an email with a link to a page titled **A customer is waiting on this question**, so they can answer without opening the dashboard. Business hours and timing are set under **Quick check with the team**; see [Team alerts, pause and business hours](/docs/user-guide/team-alerts-and-hours/).

## Actions waiting for approval

When the AI asks to run an action that needs a person's yes (such as a refund), it appears in the Inbox too, under **Waiting for your approval**. See [Action approvals](/docs/user-guide/action-approvals/).

## Alerts and pausing the AI

- **Alerts on this device** turns on push notifications for this phone or computer. Details, iPhone steps and **Hide customer details on the lock screen** are in [Team alerts, pause and business hours](/docs/user-guide/team-alerts-and-hours/). The same switch is under **Settings** → **My Profile**.
- **Pause AI everywhere** stops every AI reply on every channel. The status reads **AI is replying** or **AI paused**, and **Resume AI** turns it back on. There is also a link to turn the AI off on one channel only.

## Spam

**Spam** (a link at the bottom of the Inbox) lists conversations Hay held as spam. The AI doesn't answer them, and spam held before it is billed doesn't count toward your bill. Marking a conversation as spam after it was already billed uses your self-serve [exclusion allowance](/docs/user-guide/billing-and-usage/#excluding-a-resolution) (5% of the period's resolutions); once that is used up, it stays billed until Hay.chat reviews it. Each row shows why it was held (for example **Spam detector**, **Marked by your team** or **Found at close**) and the signals, such as **Many links** or **Repeated text**. Click **Not spam** to release one (the AI then answers it) or **Open** to read it. On a conversation you can use **Mark as spam**. Spam protection for web chat is on the **Security** tab of the [Webchat](/docs/user-guide/webchat/#security) page (**Settings** → **Channels**, then the **Webchat** card).

Two other links on the page lead to **Conversations** (the full list) and **Metrics and reports** (the Dashboard).

## Related

- [Conversations](/docs/user-guide/conversations/)
- [Dashboard](/docs/user-guide/dashboard/)
