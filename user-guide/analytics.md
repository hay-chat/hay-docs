---
layout: docs.njk
title: Quality - Feedback, Insights and Tests
description: Find out where your AI assistant gets things wrong and fix it. Rate replies, review the patterns Hay finds each night, and replay past conversations before you publish a change.
section: user-guide
navGroup: Platform Features
navOrder: 40
navTitle: Analytics
---

## The Quality section

**Quality** in the left sidebar groups four pages:

- **Tests** - replay past conversations against your assistant and save test cases. See [Tests](/docs/user-guide/tests/).
- **Analytics** - report-style breakdowns of AI resolution rate, CSAT, hand-offs, topics, and playbook outcomes. Not shown to the **Agent** role.
- **Insights** - patterns across your conversations and your team's ratings, updated every night. See [Insights](/docs/user-guide/insights/). Not shown to the **Agent** role.
- **Feedback** - the ratings your team and your web chat visitors gave to AI replies (this page). Not shown to the **Agent** role.

The [Dashboard](/docs/user-guide/dashboard/) shows live operational metrics (total conversations, resolution rate, sentiment). The **Analytics** page provides deeper, report-style breakdowns on closed conversations with period comparison.

### The Analytics page

**Quality** → **Analytics** has five tabs:

- **Overview** — AI resolution rate trend by day and close-outcomes breakdown.
- **CSAT** — average score, distribution, and a table of low-scoring conversations.
- **Hand-offs** — reasons why the AI escalated to a human, grouped by category.
- **Topics** — topic coverage across conversations.
- **Playbooks** — playbook-level outcome stats.

Each tab has a **date range selector** and compares the selected period with the period of the same length just before. Admins and Owners can **Export CSV** per tab.

## Rating AI replies

Feedback comes from two places:

- **Your team** — when a dashboard user reviews a conversation, each AI message shows thumbs up / thumbs down controls.
- **Your website visitors** — in the [Webchat](/docs/user-guide/webchat/#in-a-conversation), the latest AI answer has thumbs up and thumbs down buttons. A thumbs up is recorded as `good`, a thumbs down as `bad`. Visitors can't leave a comment, and rating again replaces their earlier rating.

When a team member clicks a thumb, a dialog opens with:

- **Good** / **Bad** buttons
- An optional comment ("What could be improved?")

Once submitted, the message shows "Feedback recorded" with an **Edit** link to change it later.

Ratings are **good** or **bad** (a neutral value exists, but the controls only offer good and bad). There is no star rating. A visitor's rating shows on the Feedback page next to your team's, without a "Rated by" line; in the CSV export the **Given By** column says `operator` (your team) or `visitor`.

If **Ask visitors to rate the conversation** is on in the Webchat **Content** tab, visitors are also asked to rate the whole conversation when it ends, with five faces from Very bad to Great; the **Satisfaction** column in Conversations shows it. That end-of-chat rating is separate from Feedback.

## The Feedback page

**Quality** → **Feedback** ("Ratings your team gave to AI replies. Open any rating to see the reply in its conversation.").

**Stat cards:** **Total Feedback**, **Positive**, **Negative** and **Positive Rate**.

**Filters:** **Rating** (All ratings, Good, Bad, Neutral), **Source** (the channel the rated message came from), **Start date** and **End date**.

**Feedback History:** each entry shows the rating, the source channel, any comment and, for your team's ratings, "Rated by" the reviewer's email. Click **Open conversation** to jump to the rated reply. The list shows 20 entries per page with **Previous** and **Next**.

**Export CSV** downloads `feedback-export-<date>.csv`. The export respects the **Rating**, **Start date** and **End date** filters; the **Source** filter is not applied to it.

## Using feedback to improve

1. Check the **Positive Rate** weekly - is it trending up?
2. Filter by **Bad** and read the comments
3. Look for patterns: a topic the assistant keeps getting wrong usually means a missing or outdated document, or a playbook that needs a step
4. Use **Improve playbook** or **Improve knowledge** from a conversation to get a suggested fix you can review
5. After changing documents or playbooks, watch whether negative feedback on that topic drops

While testing a new setup, rate its messages liberally - the feedback history becomes your quality log.

## Common questions

### Can customers rate my assistant's responses?

On web chat, yes: visitors can give the latest AI answer a thumbs up or thumbs down, and those ratings appear on the Feedback page. Web chat can also ask for a rating of the whole conversation when it ends (**Ask visitors to rate the conversation** on the Webchat **Content** tab). Other channels have no customer rating.

### Can I export this data?

Yes: **Export CSV** on the Feedback page, **Export as PDF** / **Export as CSV** on a conversation, and the resolution ledger on the Usage page. PDF exports of the Dashboard and scheduled reports do not exist.

## Next steps

- Review real metrics on your [Dashboard](/docs/user-guide/dashboard/)
- Read the nightly [Insights](/docs/user-guide/insights/)
- Replay past conversations with [Tests](/docs/user-guide/tests/)
- Add [Documents](/docs/user-guide/documents/) for topics with negative feedback
