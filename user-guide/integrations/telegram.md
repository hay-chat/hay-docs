---
layout: docs.njk
title: Telegram
description: Connect a Telegram bot so Hay's AI agent answers your customers' Telegram messages automatically.
section: user-guide
---

## What is Telegram?

Telegram is a messaging app used by hundreds of millions of people. Businesses talk to customers on Telegram through a **bot**: an account your business owns that people can find by its @username and message like any contact. Connecting a bot to Hay routes the messages it receives into your Hay inbox, where your AI agent answers them, and the replies land straight back in the customer's Telegram chat.

## How to Connect Telegram

You need a Telegram account to create the bot. It takes about two minutes.

1. In Telegram, open a chat with **@BotFather** (Telegram's official bot for creating bots) and send `/newbot`
2. Choose a display name (for example "Acme Support") and a username ending in `bot` (for example `acme_support_bot`)
3. BotFather replies with a **token** that looks like `123456789:AAH…`. Copy it, and keep it private: anyone with it can control the bot
4. In the Hay dashboard, go to **Integrations** → **Marketplace**
5. Find **Telegram** and install it
6. Paste the token into **Bot token** and save. Hay checks the token with Telegram and connects the bot straight away
7. Message your bot from Telegram to try it: your Hay assistant answers. Pressing **Start** on its own gets no reply; write a question

Use a bot that only Hay answers for. Connecting a bot points all of its messages at Hay, which replaces any other system that was answering for it. A bot can be connected to only one Hay workspace: if it is already connected to another one, Hay refuses the token and says so. Disconnect it there first, or create a new bot for this workspace.

To change bots, paste the new token and save. If you think the token leaked, open @BotFather, send `/mybots`, pick your bot, choose **API Token** → **Revoke current token**, and paste the new token into Hay.

## What Hay Can Do with Telegram

- **Receive messages** — every new message someone sends your bot in a private chat appears as a conversation in your Hay inbox, with the customer's Telegram name and @username attached
- **Account lookups** — If a sender has neither a verified email address nor a phone number, the agent can't look up their account data, such as orders or bookings. It can hand the conversation to your team.
- **AI replies** — the Hay assistant answers automatically in the same chat, with bold, italics, links and lists shown as Telegram formatting. Long replies are split into several messages
- **Human takeover** — your team can step in on any Telegram conversation from the Conversations view, just like any other channel
- **Verified delivery** — Hay only accepts messages Telegram sends with your bot's secret, so no one else can post into your inbox

**Current limitations (worth knowing):**

- **Text only.** When a customer sends a photo, voice message, file or sticker, the AI sees a note saying so (plus any caption) and can ask them to describe it in text. Hay's replies are sent as text; files attached to a reply are not sent to Telegram yet
- **Private chats only.** Messages in groups and channels the bot belongs to are ignored
- **Customers write first.** Telegram bots can only message people who have started a chat with them, and a customer who blocks the bot no longer receives replies
- **One bot per workspace, one workspace per bot**
- **Commands and old messages are skipped.** The `/start` Telegram sends when someone opens the bot, and commands with nothing after them (like `/help`), do not start a conversation. Messages older than five minutes when they reach Hay (for example after an outage) are not answered, and changing the token skips messages Telegram was still holding for the old setup

Telegram has no reply window: Hay can answer whenever the customer last wrote, as long as they have not blocked the bot.
