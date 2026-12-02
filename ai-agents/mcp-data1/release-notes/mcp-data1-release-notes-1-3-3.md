---
title: "MCP Data1 - Release Notes - 1.3.3"
type: "Release Notes"
feature: "MCP Data1"
category: "AI Agents"
published: "2026-10-29"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dbvl0AA"
keywords: ""
---

# MCP Data1 - Release Notes - 1.3.3

> On Track C, Copilot can now renew each person's Salesforce sign-in instead of asking them to sign in again every day.

*Release Notes · [MCP Data1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dbvl0AA)*

---

Release 1.3.3 — Fix

# MCP Data1 — What's New in 1.3.3

On Track C, Copilot can now renew each person's Salesforce sign-in instead of asking them to sign in again every day. Salesforce never says how long a token lasts, so Copilot kept using it until the Salesforce session ended, and every tool call then failed while the connection still showed Connected.

- **Token relay on your own server.** With the new setting `KLIENT_MCP_TOKEN_RELAY=1`, Copilot sends its token requests to your MCP Data1 server, which passes them to your Salesforce unchanged and adds how long the token lasts (one hour by default, `KLIENT_MCP_TOKEN_EXPIRES_IN`). Nothing is stored or logged, and the server only ever forwards to your own org.
- **A clear signal when a token is no longer valid.** The server now answers a token Salesforce rejects with a standard "invalid token" response instead of a tool error. Copilot Studio can still list the tools before anyone signs in.
- **Track B (Claude):** token replies also carry how long the token lasts. Nothing to change.

The 35 operations are unchanged.

#### 🚨 Upgrade Considerations 🚨

- **Admin action (Track C, Copilot):** upgrade the server and turn on the token relay, then set the Copilot tool's Token URL and Refresh URL to your server's `/token` address. If Copilot Studio does not let you change them, create the tool again and redo Step C4. See **To upgrade Track C** in the MCP Data1 Admin Guide.
- **Users will notice:** one more Salesforce sign-in after the switch.
- **No admin action required:** Track A (local) and Track B (Claude).

*Release 1.3.3 — October 29, 2026*
