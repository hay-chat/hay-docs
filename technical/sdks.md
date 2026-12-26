---
layout: docs.njk
title: SDKs
description: The ways to put Hay in your website, app or backend, and which one to pick.
section: technical
navGroup: SDKs
navOrder: 1
---

Hay has one chat, and each SDK is a way to reach it from a different place. Pick by where your customers are.

| SDK                                                  | Use it for                                    | How you get it                                                         |
| ---------------------------------------------------- | --------------------------------------------- | ---------------------------------------------------------------------- |
| [JavaScript (web)](/docs/technical/webchat-embed/)   | Any website, including ones with no build step | A script tag, copied from **Channels** → **Webchat** → **Install**    |
| [Web (npm)](/docs/technical/web-sdk/)                | Web apps built with a bundler: React, Next.js, Vue, Nuxt... | `npm install @hay-chat/web`                              |
| [React Native](/docs/technical/react-native-sdk/)    | iOS and Android apps built with React Native or Expo | `npm install @hay-chat/react-native react-native-webview`       |
| [Server (Node.js)](/docs/technical/server-sdk/)      | Your backend: attach context and secrets to a conversation or customer | `npm install @hay-chat/server-sdk` |

All four talk to the same organization, so the assistant, playbooks, documents, languages and inbox are shared. A setting changed in the dashboard reaches the website and the app without a release.

## JavaScript (web)

A small loader script, `widget.js`, configured through `window.HayChat.config`. It works the same in plain HTML, React, Vue, Next.js or any other web stack. In a single-page app, add the snippet once in the page shell.

- [Webchat Embed Reference](/docs/technical/webchat-embed/): the snippet, every config option and the `window.HayChat` browser API.
- [Webchat user guide](/docs/user-guide/webchat/): the dashboard settings.

## Web (npm)

`@hay-chat/web` is the same chat for apps built with a bundler. `init()` loads it and the `window.HayChat` methods become typed imports. It does nothing during server-side rendering. There are no framework-specific packages: it is used the same way in React, Vue or any other framework.

- [Web SDK](/docs/technical/web-sdk/): install, usage with server-side rendering, functions and types.

## React Native

A `HayChat` component for React Native and Expo apps. It shows the web chat inside your app, full size in whatever screen or modal you put it in.

- [React Native SDK](/docs/technical/react-native-sdk/): install, usage, props and how it works.

There are no native Swift or Kotlin packages yet.

## Server (Node.js)

A small client for your backend. It attaches data to a conversation or a customer with your API key: public context the assistant can read, and secrets that are never shown to the model and are only passed to tool calls.

- [Server SDK](/docs/technical/server-sdk/): install, options, methods and errors.
- [Context API](/docs/technical/context-api/): when to use context and secrets, with examples.

It pairs with every chat SDK: the chat tells your code when a conversation starts (`onConversationStarted`), your code tells your backend, and your backend attaches what the assistant needs.

## Signed-in customers

On the website and in the app, a visitor is anonymous unless you identify them. Pass your own ID for the user together with a signature computed on your server: the hex HMAC-SHA256 of the ID, keyed with the identity secret from **Install** → **Signed-in customers**. The secret stays on your server. It must never be in a web page or inside an app, because anything shipped to a device can be read out of it.
