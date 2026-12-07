---
layout: docs.njk
title: Mailchimp
description: Connect Mailchimp to Hay.chat so your AI agent can tell customers whether they are subscribed, sign them up, unsubscribe them, manage their tags and check which emails they were sent.
section: user-guide
---

## What is Mailchimp?

Mailchimp is an email marketing platform: you keep your contacts in **audiences** (mailing lists) and send them newsletters, campaigns and automated emails. Connecting Mailchimp to Hay.chat lets your AI agent answer the questions customers ask about your emails inside the conversation: "am I on your newsletter?", "sign me up", "stop sending me emails", "did you send me the discount code?".

Mailchimp sends its usual emails for everything the agent does, for example the confirmation email when an audience uses double opt-in.

## How to Connect Mailchimp

1. Go to **Integrations** → **Marketplace** in the Hay.chat dashboard
2. Find **Mailchimp** and click **Connect**
3. Click **Connect with Mailchimp**, sign in to your Mailchimp account and approve Hay.chat

The Mailchimp user who approves needs the **Manager** or **Admin** role. The connection does not expire. It ends if you revoke Hay.chat's access in your Mailchimp account or if that user is removed from the account.

If you have more than one audience, set **Default audience** to the name of the one customers should join when they do not say which, for example `Newsletter`.

**Using an API key instead:** if the one-click connection is not available on your installation, set **Connection mode** to **API key**. In Mailchimp open the [API Keys page](https://us1.admin.mailchimp.com/account/api/) (Account → **Extras** → **API keys**), click **Create New Key**, copy the whole key (it ends with your data center, like `-us6`) and paste it into Hay.chat. Hay.chat checks the key when you save. An API key gives full access to your Mailchimp account, so the one-click connection is the better choice when you have it.

## What Hay.chat Can Do with Mailchimp

The integration gives the agent 6 tools.

### Audiences and subscriptions

- **List Audiences**: see your audiences with their size, whether new subscribers must confirm by email (double opt-in) and the link to each signup form
- **Subscribe Contact**: sign the customer up to an audience, with their name and other contact fields if they give them. If the audience uses double opt-in, Mailchimp emails a confirmation link and the customer is subscribed once they click it. If the customer is already on the audience, the agent updates their details instead.
- **Unsubscribe Contact**: unsubscribe the customer from one audience, or from every audience they are subscribed to. Unsubscribing always waits for a person's approval in Hay.chat while approvals are on, because it cannot be undone through Mailchimp's API.

### The customer's contact

- **Get Subscriber**: see on which audiences the customer is, their status on each (subscribed, waiting to confirm, unsubscribed, bounced, archived), their tags and contact fields
- **Update Tags**: add or remove tags on the customer's contact, for example `vip`. A tag that does not exist yet is created. Tags can start Mailchimp automations you have set up.
- **Get Contact Activity**: see the latest emails sent to the customer and whether they opened them, clicked, bounced or unsubscribed

Get Subscriber, Unsubscribe Contact, Update Tags and Get Contact Activity only work for a customer whose identity Hay.chat has verified (for example a signed-in customer on your website chat), and only on that customer's own contact. The agent never reads or changes a contact by an email someone types in the chat.

Anyone can be signed up to an audience, as with your own signup form, but only the verified owner of an email address is subscribed straight away. For any other address (one a visitor types, or one your team enters in the dashboard), Mailchimp emails a confirmation link first, even on audiences without double opt-in, so the person who owns the address decides. The agent only changes an existing contact for its verified owner, and a visitor who is not verified gets the same answer whether or not the address is already on your audience.

Your team's notes on a contact and the VIP flag are never shown to customers.

## Limits

- **People who unsubscribed are never signed up again by the agent.** Mailchimp does not allow it: the agent sends the customer your audience's signup form link so they opt in again themselves. The same happens for addresses Mailchimp removed because emails to them bounced.
- **Archived contacts** who ask to join again get a confirmation email, even on audiences without double opt-in, because their earlier consent is not known.
- **Contact fields** the agent can fill are the ones your audience has (First Name, Last Name, Phone Number, Birthday and any you added). If a field is required in Mailchimp and the customer did not give it, the agent asks for it.
- **Several audiences:** without a default audience the agent asks the customer which list they mean. The agent searches at most 10 audiences at once; with more, it asks which one.
- The agent does not send campaigns, edit audiences or delete contacts.
