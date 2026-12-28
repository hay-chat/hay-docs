---
layout: docs.njk
title: Twilio SMS
description: Connect your Twilio number so Hay's AI agent answers your customers' text messages (SMS) automatically.
section: user-guide
---

## What is Twilio SMS?

[Twilio](https://www.twilio.com/docs/messaging) is a messaging platform businesses use to send and receive SMS from their own phone numbers. Connecting your Twilio account routes the text messages your number receives into your Hay inbox, where your AI agent answers them, and the replies go back to the customer's phone as SMS from the same number.

You use your own Twilio account: Twilio bills you for every message (incoming and outgoing), and the number, its registration and its compliance stay yours.

## Before You Start

You need:

- A **Twilio account** (a trial account works for testing, but can only text numbers you have verified in Twilio)
- An **SMS-capable Twilio number**, or a **Messaging Service** that has one or more numbers in its sender pool
- Any **registration your country requires** for that number (see [Regulations and sender registration](#regulations-and-sender-registration) below)

## How to Connect Twilio SMS

1. In the [Twilio Console](https://console.twilio.com), open **Account Info** on the dashboard and copy your **Account SID** (starts with `AC`) and **Auth Token**
2. In the Hay dashboard, go to **Integrations** → **Marketplace**, find **Twilio SMS** and install it
3. Paste the **Account SID** and **Auth Token**
4. Under **Twilio number or Messaging Service**, enter either:
   - the number customers will text, in international format with the country code, for example `+5511912345678`, or
   - the SID of a Messaging Service (starts with `MG`), if you send through one
5. Save. Hay checks the credentials with Twilio, and checks that the number (or Messaging Service) belongs to your account
6. The setup checklist now shows step **Point Twilio at Hay.chat** with your **webhook URL**. It looks like `https://…/v1/plugins/hay-channel-sms-twilio/webhook?organizationId=…`. Copy it exactly, then set it in Twilio:
   - **For a number:** in the Twilio Console go to **Phone Numbers** → **Manage** → **Active numbers**, open your number, and under **Messaging Configuration** set **A message comes in** to **Webhook**, paste the URL, choose **HTTP POST**, and save
   - **For a Messaging Service:** go to **Messaging** → **Services**, open the service, choose **Integration**, select **Send a webhook**, paste the URL into **Request URL** with method **HTTP POST**, and save. If the service is set to use each number's own webhook instead, set the URL on each number as above
7. Text your number from a phone: your Hay assistant answers. Once Twilio points at Hay, the checklist marks the step as done

Paste the URL exactly as Hay shows it, including everything after the `?`. Hay checks Twilio's signature on every message, and that signature covers the full URL: if the URL is changed, retyped or shortened, Hay rejects the messages.

### Optional: send with an API key

By default Hay sends messages with your Auth Token. If your team prefers API keys, create one in the Twilio Console (**Account** → **API keys & tokens**), then switch the Hay dashboard to Advanced mode and fill in **API key SID** (starts with `SK`) and **API key secret** on the Advanced tab. Hay still needs the Auth Token: Twilio signs incoming messages with it.

If you rotate the Auth Token in Twilio, paste the new one into Hay straight away; until you do, Hay rejects incoming messages.

## What Hay Can Do with Twilio SMS

- **Receive text messages** — every SMS to your number appears as a conversation in your Hay inbox. The sender's number is not treated as a verified identity: for order questions, the agent asks the customer for the email or phone on the order
- **AI replies by SMS** — the Hay assistant answers from the same number (or Messaging Service). Formatting is removed, since SMS shows plain text, and product suggestions are sent as a short list with links
- **Sensible splitting** — long replies are split at paragraph or sentence boundaries into several texts, each at most 4 SMS segments (about 600 plain characters, or about 260 characters when the text needs accents like ã or ç, or emoji). Curly quotes, long dashes and bullets are swapped for plain ones so a message is not billed at the more expensive Unicode rate for a single quote mark
- **Opt-outs respected** — see below
- **Human takeover** — your team can step in on any SMS conversation from the Conversations view, like any other channel
- **Verified delivery** — Hay only accepts requests signed by Twilio with your Auth Token; anything else is dropped before it reaches your inbox

## STOP, START and HELP

Twilio handles the standard SMS keywords for you and sends the confirmation texts itself. Hay works with that:

- **STOP** (and the other opt-out words: STOPALL, UNSUBSCRIBE, CANCEL, END, QUIT, REVOKE, OPTOUT) is not treated as a customer message. Hay records that the number opted out and **never sends it another reply**, from the AI or from your team, until the customer opts back in. Later messages from that number are not answered either. If Twilio reports that a number had already opted out, Hay records that too
- **START** (or UNSTOP, YES) opts the number back in. Hay does not answer the keyword itself; the next message the customer sends is answered as usual
- **HELP** (or INFO) is answered by Twilio's own help text, not by the AI

The keywords must be the whole message: "please stop my order" is a normal message and the AI answers it. If you turn on **Advanced Opt-Out** in your Messaging Service and add your own keywords (for example Portuguese ones like `PARAR`), Twilio tells Hay which ones are opt-out, opt-in or help keywords, and Hay follows them.

## Regulations and sender registration

Sending SMS to customers is regulated, and the rules depend on the country of your number and of your customers. **Registering your number or sender, and complying with the rules that apply to you, is your responsibility as the Twilio account holder.** Hay does not register senders for you.

- **Brazil:** Brazilian numbers, sender registration and the requirements of Brazilian carriers and of Anatel are your responsibility. Check Twilio's current guidelines for Brazil before going live, including which number types can send to Brazilian mobiles, whether your sender must be registered, and any content rules. Make sure customers have agreed to receive messages from you (LGPD)
- **United States:** numbers used for business texting must be registered (A2P 10DLC for local numbers, verification for toll-free numbers) or Twilio and the carriers block your messages
- **Other countries:** see Twilio's country guidelines for registration, sender ID and opt-out rules

Hay only replies to customers who texted you first, so it never starts a conversation on its own.

## Current Limitations

- **Text only.** When a customer sends a picture or other media (MMS), the AI sees a note saying so, plus any text, and can ask them to describe it. Files attached to a reply are not sent
- **One sender per workspace.** Messages to other numbers in your account are ignored, even if they point at the same webhook URL
- **No WhatsApp.** This integration is for SMS; WhatsApp messages sent through Twilio are ignored
- **Shared-key webhook signatures** (Twilio's Webhooks configuration API) are not supported: leave your number on the default Auth Token signature
- **Conversations close after 12 hours without a reply** from the customer. A new text starts a new conversation
- **Cost.** Every incoming and outgoing segment is billed by Twilio. A long AI answer can be several segments; your agent's instructions can ask for short replies on SMS
