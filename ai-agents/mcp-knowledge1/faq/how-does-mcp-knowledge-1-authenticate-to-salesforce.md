---
title: "How does MCP Knowledge 1 authenticate to Salesforce?"
type: "FAQ"
feature: "MCP Knowledge1"
category: "AI Agents"
published: "2026-10-24"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AZCbKAO"
keywords: "MCP Knowledge1 authentication, Salesforce CLI session, sf CLI MCP, no token MCP, runs as signed-in user, Salesforce Knowledge MCP auth"
---

# How does MCP Knowledge 1 authenticate to Salesforce?

> MCP Knowledge 1 signs in once through your browser and runs as you, the signed-in user, with no separate token to store.

*FAQ · [MCP Knowledge1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AZCbKAO)*

---

## Question

How does MCP Knowledge 1 authenticate to Salesforce?

## Answer

MCP Knowledge 1 authenticates using your own Salesforce CLI (sf) session. It reuses the org you are already logged into with the sf command-line tool, so there is no separate token to create, paste, or store. Every operation runs as you, the signed-in user, and is bound by your permissions, field-level security, and sharing. For example, if your sf session targets a sandbox, MCP Knowledge 1 acts only on that sandbox until you point your session somewhere else.

Question: How does MCP Knowledge 1 authenticate to Salesforce? Answer: MCP Knowledge 1 signs in once through your browser: run node mcp-knowledge1.mjs login, sign in to Salesforce, and the sign-in is stored on your computer and renews itself. It uses your org's Klient MCP Local app, whose Consumer Key comes from your Salesforce admin, so there is no separate token to create, paste, or store. Every operation runs as you, the signed-in user, and is bound by your permissions, field-level security, and sharing. For example, if you sign in to a sandbox, MCP Knowledge 1 acts only on that sandbox until you sign in to another org. It does not use the Salesforce CLI: current CLI versions hide the access token.
