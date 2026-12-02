---
title: "MCP Data1 - Release Notes - 1.3.1"
type: "Release Notes"
feature: "MCP Data1"
category: "AI Agents"
published: "2026-10-21"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dI9x0AE"
keywords: ""
---

# MCP Data1 - Release Notes - 1.3.1

> Reconnecting the hosted Claude connector now works: before 1.3.1, Claude's Reconnect could end on a "Page not found" page.

*Release Notes · [MCP Data1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dI9x0AE)*

---

Release 1.3.1 — Fix

# MCP Data1 — What's New in 1.3.1

Reconnecting the hosted Claude connector now works. Before 1.3.1, when a member's Salesforce sign-in expired (after 30 days without use), Claude's **Reconnect** could end on a "Page not found" page instead of the Salesforce login.

- **Reconnect goes to the Salesforce login.** The server now answers Claude's sign-in lookups itself and sends the member to your org's own login page. The token reply comes straight back from Salesforce; the server stores nothing.
- **The server reports its real version.** It showed 1.0.6.
- **The setup guides in the download match the Admin Guide.** App names without parentheses (Salesforce rejects them), every Flow Enablement box left unticked, and a permission set your org created.

The 35 operations are unchanged.

#### 🚨 Upgrade Considerations 🚨

- **Admin action (Track B, Claude):** redeploy the new release as your cloud's setup guide describes. No setting changes. If Claude shows the connector as disconnected, each member clicks **Reconnect** once.
- **No admin action required:** local installs (Track A) and Copilot Studio deployments (Track C) work exactly as before.

*Release 1.3.1 — October 21, 2026*
