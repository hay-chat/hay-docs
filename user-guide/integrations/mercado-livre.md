---
layout: docs.njk
title: Mercado Livre
description: Connect your Mercado Livre seller account so your AI agent can find sales, track Mercado Envios shipments, answer pre-sale questions, look up listings, check claims and returns, and reply to buyers' post-sale messages within Mercado Livre's rules.
section: user-guide
---

## What is Mercado Livre?

Mercado Livre (Mercado Libre outside Brazil) is Latin America's largest marketplace. If you sell there, connecting your seller account to Hay.chat lets your AI agent see your real sales, shipments, questions and claims, so it can answer "where is my order?" or "do you have it in size L?" with facts instead of guesses.

This integration gives the agent tools. It does not bring Mercado Livre questions or messages into your Hay.chat inbox: the agent uses the tools when a buyer contacts you on another channel (your website chat, WhatsApp, email), or when your team asks it in the playground.

## How to Connect Mercado Livre

1. Go to **Integrations** → **Marketplace** in the Hay.chat dashboard
2. Find **Mercado Livre** and click **Connect**
3. Click **Connect with Mercado Livre**, sign in with your seller account and allow access

Sign in with the account's **main user**. Operator or collaborator logins cannot authorize apps. Hay.chat renews the connection automatically. It ends if you change your Mercado Livre password, revoke the app's access, or nobody uses it for four months; then click **Connect** again.

## What Hay.chat Can Do with Mercado Livre

The integration gives the agent 10 tools.

### Sales and shipments

- **Open a sale** by the number the buyer sees in *Minhas compras* (a single order or a cart with several orders): items, amounts, payment status, shipment status and any open claim
- **Track the shipment**: Mercado Envios status, logistics type (Full, Coleta, Flex…), tracking number and carrier link, estimated delivery, the date after which the buyer may cancel if the package has not arrived, delays and the latest updates. The buyer's address is never shown to the agent
- **Search your sales** by number, product, buyer nickname, status or date. Only for your own team (playground), never for customers

**How the agent checks it is talking to the buyer:** Mercado Livre does not share buyers' email or phone with sellers. So before the agent opens a sale for a customer, it asks for the **sale number and the buyer's Mercado Livre nickname** (*apelido*) and checks both against the sale. If they do not match, it shares nothing.

### Pre-sale questions

- **List questions** on your listings, unanswered first
- **Open a question** with everything needed to answer it: price, real stock per variation, shipping, warranty, attributes, description and your earlier answers on the same listing
- **Answer a question**. Answers are public on the listing and cannot be edited, so only your own team can ask the agent to answer (in the playground), every answer waits for a person to approve it, and the agent only answers questions still waiting for an answer, keeps to 2,000 characters, and never includes emails, phone numbers or links (Mercado Livre removes those). A buyer chatting with the agent cannot get it to publish an answer

### Listings

- **Look up a listing** by its link, code (MLB…), SKU or words from the title: price, stock, status (active, paused, closed), condition, free shipping, Full and warranty

### Claims and returns

- **Check claims, mediations and returns** for a sale: the reason (not received, different or defective), whether Mercado Livre is mediating, who has to act next and by when, the resolution, and where a return and its money are

The agent cannot act on a claim. Refunds, return labels, evidence and messages to the mediator stay with your team in Mercado Livre.

### Post-sale messages

- **Read** a sale's conversation with the buyer, without marking it as read, and see whether you can reply
- **Reply to the buyer** in that conversation. Only your own team can ask the agent to send a reply (in the playground). A customer chatting with the agent cannot get it to post in a buyer-seller conversation, even with the sale number and nickname

Mercado Livre limits post-sale messaging, and the agent follows its rules:

- **Sellers cannot start a conversation.** The agent only replies when the buyer has written first. Mercado Livre's "contact reasons" (*motivos para se comunicar*) for seller-initiated messages are not used: send those yourself from Mercado Livre
- **One message at a time.** The agent replies once to each buyer message and then waits for the buyer
- **Blocked conversations stay blocked.** When Mercado Livre has blocked messaging (open mediation, Full sale not yet delivered, payment not confirmed, cancelled sale, 30 days without messages, buyer blocked messages…), the agent says why and sends nothing
- **Short, plain text.** At most 350 characters, no emoji, no attachments, no emails, shortened links, payment links or social-network/WhatsApp links. Mercado Livre may still review or moderate a message; the agent reports that honestly

Since February 2026, in Brazil and Chile, Mercado Livre's own messaging assistant sits between buyer and seller in some conversations (starting with Full sales). The agent handles this automatically.

## Orders bought on Mercado Livre and your store plugins

Your store plugins (Shopify, Nuvemshop, WooCommerce and others) recognise order numbers that look like Mercado Livre sales (long numbers starting with 2000). Without this integration, the agent tells the shopper that the order was bought on Mercado Livre and points them to *Minhas compras*. With Mercado Livre connected, the agent can look that sale up with the Mercado Livre tools instead.

## Approvals

Reading tools run straight away. Answering a question publishes a permanent public answer in your name, so it always waits for a person's approval while action approvals are on. Replying to a buyer in a sale's conversation only works for your own team, and runs without approval by default because it moves no money and the tool checks Mercado Livre's rules before posting. See [Action approvals](/docs/user-guide/action-approvals/).

## Limits

- Brazilian accounts (mercadolivre.com.br). Other countries' accounts are not supported yet
- Mercado Livre keeps sales for 12 months; older sales cannot be found
- Questions and messages from Mercado Livre do not arrive in your Hay.chat inbox; the agent works with them when asked
- The agent cannot cancel sales, issue refunds, change listings or prices, or send attachments
