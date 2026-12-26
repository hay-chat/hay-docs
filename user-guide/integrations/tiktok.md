---
layout: docs.njk
title: TikTok
description: Connect your TikTok business account so Hay's AI agent can answer your direct messages automatically.
section: user-guide
---

## What is TikTok?

TikTok is where many shoppers discover products, and a growing number of them ask their questions right there in a direct message. Connecting TikTok to Hay routes the direct messages sent to your TikTok business account into your Hay inbox, where your AI agent answers them automatically and replies land straight back in the customer's TikTok chat.

Hay connects through TikTok's own Business Messaging API. No third-party messaging provider sits in between.

**Availability:** TikTok approves each messaging platform before it can handle direct messages. Hay's approval is in progress, so the TikTok integration may not be in your Marketplace yet.

## Before you start

TikTok decides which accounts can use business messaging:

- **A business account.** Your TikTok account must be a **Verified Business Account** or have **Advanced Access**. A general (personal) account can't be connected. You can upgrade it in the TikTok app
- **A supported region.** TikTok does not offer business messaging for accounts registered in the **European Economic Area, Switzerland or the United Kingdom**. Accounts registered elsewhere, including Brazil, are supported. The region is where the account was signed up, not where your customers are
- **Messages from everyone.** In the TikTok app, set your account to accept direct messages from **Everyone**. Otherwise each new customer's message waits as a request you have to accept in the app before Hay sees it
- **An adult owner.** TikTok requires the account owner to be over 18

## How to Connect TikTok

1. In the Hay dashboard, go to **Integrations** → **Marketplace**
2. Find **TikTok** and install it
3. Click **Connect TikTok**
4. You'll be taken to TikTok to sign in. Log in with the business account you want Hay to manage
5. Approve the requested permissions: reading your account type and profile, and reading, managing and sending direct messages
6. You're returned to Hay with the connection saved. There are no tokens or keys to copy and paste, and Hay keeps the connection refreshed automatically

Incoming direct messages are then answered by your Hay assistant. There is no per-channel assistant to pick.

**Self-hosted?** TikTok uses a shared Hay-managed developer app, so self-hosted deployments need their own approved TikTok developer app configured at the platform level. See the [plugin README on GitHub](https://github.com/hay-chat/hay-core/tree/master/plugins/core/tiktok) for details.

## What Hay Can Do with TikTok

- **Receive direct messages:** new messages to your connected account appear as conversations in your Hay inbox, with the sender's TikTok username on the customer record
- **Account lookups:** If a sender has neither a verified email address nor a phone number, the agent can't look up their account data, such as orders or bookings. It can hand the conversation to your team.
- **AI replies:** the Hay assistant answers automatically, and its replies are delivered back into the customer's TikTok chat
- **Human takeover:** your team can step in on any TikTok conversation from the Conversations view. If you reply from the TikTok app instead, Hay notices and the AI stops answering in that conversation

**Current limitations (worth knowing):**

- **Text only.** Hay reads and sends text messages. When a customer sends a photo, video, sticker or shared post, the conversation shows a short note that something was sent, but not the content itself. Reactions are not shown
- **Customers write first.** TikTok does not allow a business to start a conversation. You can only reply to someone who has messaged you
- **48-hour reply window.** After a customer's first message you can send up to 10 messages in the next 48 hours. Each time the customer writes again, you can reply freely for 48 hours. Once 48 hours pass without a message from the customer, TikTok allows only 3 more messages until they write again. These are TikTok's rules, not Hay settings. The AI answers right after each customer message, so its replies fall inside the window
- **Customers in Europe.** When someone in the European Economic Area, Switzerland or the UK writes to your account, TikTok does not pass the message on to connected platforms. Answer those in the TikTok app
- **Not TikTok Shop.** Messages from TikTok Shop buyers use a separate TikTok system and don't arrive through this integration. Comments on your videos are not covered either

If a reply can't be delivered because the window has closed, the conversation stays in your inbox so you can follow up as soon as the customer writes back.
