---
title: "How does MCP Data1 authenticate to Salesforce?"
type: "FAQ"
feature: "MCP Data1"
category: "AI Agents"
published: "2026-10-29"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ASPdKAO"
keywords: "MCP for Salesforce PSA, MCP Data1, Klient PSA MCP, Model Context Protocol Salesforce, AI project management Salesforce, Agentforce PSA, OAuth flow, web server flow, user-agent flow, hybrid user-agent flow, PKCE, OAuth retirement, External Client App"
---

# How does MCP Data1 authenticate to Salesforce?

> MCP Data1 signs you in under your own Salesforce login with a one-time browser sign-in (OAuth). The Salesforce CLI is optional, kept only as a fallback.

*FAQ · [MCP Data1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ASPdKAO)*

---

## Question

How does MCP Data1 authenticate to Salesforce?

## Answer

MCP Data1 signs you in under your own Salesforce login with a one-time browser sign-in (OAuth) — no Salesforce CLI required. Your admin sets up a small OAuth "External Client App" once, and each person signs in once via the login command; single sign-on and multi-factor authentication work normally, and the connection is kept and refreshed automatically, so there is no separate password or API token to manage. Every operation then runs as that authenticated Salesforce user, so sharing rules and field-level security apply. (The Salesforce CLI still works as a fallback.)

On a hosted deployment — one Claude organization connector, or Microsoft Copilot Studio — there is no login command: the AI client signs each person in to Salesforce in the browser the first time and sends that person's own token with every request. The same rule applies: every operation runs as that person, with no shared service account.

Which OAuth flows does it use? The local install and both hosted setups (one Claude organization connector, or Microsoft Copilot Studio) sign each person in with Salesforce's OAuth 2.0 web server flow (authorization code), and keep them signed in with the refresh token flow. The local install also uses PKCE. MCP Data1 never uses the user-agent flow, the hybrid user-agent flow or the username-password flow, so Salesforce retiring those flows does not affect it.

Question: How does MCP Data1 authenticate to Salesforce? Answer: MCP Data1 signs you in under your own Salesforce login with a one-time browser sign-in (OAuth) — no Salesforce CLI required. Your admin sets up a small OAuth "External Client App" once, and each person signs in once via the login command; single sign-on and multi-factor authentication work normally, and the connection is kept and refreshed automatically, so there is no separate password or API token to manage. Every operation then runs as that authenticated Salesforce user, so sharing rules and field-level security apply. (The Salesforce CLI still works as a fallback.) On a hosted deployment — one Claude organization connector, or Microsoft Copilot Studio — there is no login command: the AI client signs each person in to Salesforce in the browser the first time and sends that person's own token with every request. The same rule applies: every operation runs as that person, with no shared service account. Which OAuth flows does it use? The local install and both hosted setups (one Claude organization connector, or Microsoft Copilot Studio) sign each person in with Salesforce's OAuth 2.0 web server flow (authorization code), and keep them signed in with the refresh token flow. The local install also uses PKCE. MCP Data1 never uses the user-agent flow, the hybrid user-agent flow or the username-password flow, so Salesforce retiring those flows does not affect it.
