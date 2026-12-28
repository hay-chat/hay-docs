---
layout: docs.njk
title: Claude and MCP
description: Connect Claude, or another AI app that supports MCP, to your Hay organization so it can read conversations, improve playbooks, add documents and run test conversations.
section: user-guide
navGroup: Platform Features
navOrder: 60
---

## What is the MCP server?

Hay has an MCP server: an address you add to Claude (or any app that supports the Model Context Protocol) so it can work in your Hay organization for you. You sign in to Hay and approve the connection; there is no token to copy.

A connected app acts as **you**, with your role. It can never do more than you can do in the dashboard.

## Connect an app

1. Open **Settings** → **Developers** → **Claude and MCP** and copy the **Server URL**.
2. In Claude, add it as a custom connector. In other apps, add it as a remote MCP server.
3. The app opens Hay in your browser. Sign in if asked, check the organization, and click **Allow**.

On the approval screen, **Also make changes** decides whether the app may change things. It is off by default, which gives a read-only connection; switch it on to allow changes. The app's name is shown as unverified, so only continue if you started the connection from that app.

If you belong to several organizations, pick the one to connect on the approval screen. A connection works in one organization; connect again for another.

## What a connected app can do

Read only:

- List and read conversations, with the tools the AI called and the documents and playbook it used
- List and read playbooks, including unpublished drafts
- List the actions your integrations provide
- Search, list and read knowledge base documents

With **Also make changes**:

- Create playbooks and save new drafts of existing ones
- Publish a playbook draft
- Add documents, and change or archive documents that were not written in the Hay editor
- Run test conversations, including against a playbook draft

Playbook changes are saved as a draft first. Publishing a playbook and creating or updating a document are marked as destructive, so your app may ask you to confirm them. Test messages are limited to 20 a minute, and request limits are shared across all your connections. Nothing changes for your customers until the draft is published. Test conversations never reach a customer, and actions that would change something in a connected system are simulated.

A connected app cannot delete anything, manage people, change settings or reply to real customers.

## Things to ask

- "Read yesterday's conversations that were handed to a person and tell me what the AI was missing."
- "Improve the returns playbook so it asks for the order number first. Test the draft before you publish."
- "Add our new shipping times to the knowledge base."

## Disconnect an app

**Settings** → **Developers** → **Claude and MCP** lists the apps you have connected to the current organization, with their access and when they were last used. Click the bin icon to disconnect one. It loses access right away.

A connection lasts 90 days from the day you approve it, however often it is used. After that, your app asks you to approve it again. It also ends when you change your password or leave the organization.
