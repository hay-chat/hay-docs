---
layout: docs.njk
title: Bot protection (Cloudflare Turnstile)
description: Block automated bots from opening webchat conversations by requiring a Cloudflare Turnstile challenge before a chat can start.
section: user-guide
---

## What is Cloudflare Turnstile?

Cloudflare Turnstile is a CAPTCHA alternative that verifies visitors are human without intrusive puzzles. When enabled in Hay, the webchat widget presents a Turnstile challenge before a visitor can start a conversation, keeping bots and spam out of your inbox.

## How to Enable Turnstile

1. In the Hay dashboard, go to **Integrations** → **Marketplace**.
2. Find **Bot protection (Cloudflare Turnstile)** and click to open its detail page.
3. Click **Connect**.
4. Create a Turnstile widget in your [Cloudflare dashboard](https://dash.cloudflare.com/) if you haven't already:
   - Go to **Turnstile** and click **Add site**.
   - Set the widget type to **Managed** (recommended).
   - Add your website's domain to the allowed hostnames.
   - Copy the **Site Key** and **Secret Key**.
5. Paste both keys into the Hay configuration fields and save.

Once enabled, the webchat widget will show a brief Turnstile check before the visitor's first message is sent. The challenge runs in the background for most real visitors and only shows an interactive puzzle if Cloudflare needs extra verification.

## Tips

- Turnstile only applies to the [webchat](/docs/user-guide/webchat/) widget. Channel integrations like WhatsApp and Messenger have their own bot-prevention measures.
- If you're seeing legitimate visitors blocked, check that your website's domain is listed in the Turnstile widget's allowed hostnames in the Cloudflare dashboard.
