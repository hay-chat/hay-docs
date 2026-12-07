---
layout: docs.njk
title: Magalu
description: Connect your Magalu marketplace store so your AI agent can look up orders, follow each delivery and its tracking, and read and answer buyers' SAC tickets.
section: user-guide
---

## What is Magalu?

Magalu (Magazine Luiza) is one of Brazil's largest marketplaces. If you sell there, connecting your store to Hay.chat lets your AI agent see your real orders, deliveries and SAC tickets (*atendimentos*), so it can answer "where is my order?" or "what happened with my complaint?" with facts instead of guesses.

This integration gives the agent tools. It does not bring Magalu tickets into your Hay.chat inbox: the agent uses the tools when a buyer contacts you on another channel (your website chat, WhatsApp, email), or when your team asks it in the playground.

## How to Connect Magalu

1. Go to **Integrations** → **Marketplace** in the Hay.chat dashboard
2. Find **Magalu** and click **Connect**
3. Click **Connect with Magalu** and sign in to ID Magalu with your **store's login** (the one you use in the Portal do Seller), not a personal one
4. Choose the store that grants access and allow the permissions asked: reading orders and deliveries, and reading and answering SAC tickets

Your store must be a **Magalu Marketplace** seller. Hay.chat renews the connection automatically; if Magalu ever stops accepting it (you revoked the access, or changed the store's login), click **Connect** again.

Optional: under **Advanced**, set **Name on ticket replies**, the author name Magalu records on the replies the agent posts (for example your support team's name). It defaults to "Atendimento".

## What Hay.chat Can Do with Magalu

The integration gives the agent 6 tools.

### Orders and deliveries

- **Open an order** by the number the buyer sees in *Meus pedidos*: items, amounts, payment, each delivery (package) with its status and delivery deadline, and any SAC ticket on the order
- **Track a delivery**: status of each package (approved, invoiced, shipped, delivered…), carrier, tracking link, the date it must ship by and be delivered by, when it shipped or arrived, the latest status updates, and whether it is late or has had no update for days. The buyer's address is never shown to the agent
- **Search your orders** by number, status or purchase date. Only for your own team (playground), never for customers

**How the agent checks it is talking to the buyer:** Magalu shares the buyer's email and phone with you on the order. Before the agent opens an order for a customer, it asks for the **order number and the email or phone used on it** and checks them against the order (a customer Hay.chat already verified does not need to repeat them). If they do not match, it shares nothing. The buyer's CPF, birth date and address are never shown.

### SAC tickets

- **Open a ticket** by its protocol number or by the order number: the type (delivery, cancellation, exchange…), the reason, the status, who has to act next (you, the buyer or Magalu), the answer deadline, the items and the latest messages. A customer only sees the messages exchanged with them, never your messages with Magalu's SAC, blocked messages or your team members' names
- **List your tickets**, by default the ones waiting for your answer, soonest deadline first. Only for your own team
- **Answer a ticket**, to the buyer or to Magalu's SAC team. Only your own team can ask the agent to post a reply (in the playground). A customer chatting with the agent cannot get it to post in a ticket, even after their identity is checked

When answering, the agent follows Magalu's rules:

- **Open tickets only.** Magalu does not accept messages on a closed ticket; the agent says so and sends nothing
- **Up to 3,000 characters, no contact details.** The agent does not send emails or phone/WhatsApp numbers: Magalu blocks contact data outside Magalu. Tracking links and order numbers are fine
- **Magalu reviews every reply.** A reply is queued and moderated before the buyer sees it. The agent tells you to check the ticket a little later instead of sending it again

## Approvals

Reading tools run straight away. Answering a ticket only works for your own team, and runs without approval by default because it moves no money and the tool checks Magalu's rules before posting. You can require approval for it in [Action approvals](/docs/user-guide/action-approvals/).

## Limits

- Magalu Marketplace stores only, on the Magalu sales channel
- The agent cannot cancel orders, issue refunds, approve returns, send attachments, or change products, prices or stock
- Pre-sale questions (*Perguntas e Respostas*) and the buyer chat are not covered yet
- Magalu keeps SAC tickets searchable for 3 years
- Tickets can only be filtered by the types "delivery" and "cancellation" in the list; open a ticket to see any type
