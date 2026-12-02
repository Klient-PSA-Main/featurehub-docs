---
title: "MCP Data1 - Release Notes - 1.3.2"
type: "Release Notes"
feature: "MCP Data1"
category: "AI Agents"
published: "2026-10-24"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dOk10AE"
keywords: ""
---

# MCP Data1 - Release Notes - 1.3.2

> The hosted Claude connector now renews an expired Salesforce session on its own, and queries can list child records inline.

*Release Notes · [MCP Data1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dOk10AE)*

---

Release 1.3.2 — Fix

# MCP Data1 — What's New in 1.3.2

The hosted Claude connector keeps working when a member's Salesforce session times out. Before 1.3.2, every tool call then failed with "Session expired or invalid" until the member clicked **Reconnect**.

- **Expired sessions renew themselves.** The server now tells Claude when the Salesforce session has expired, and Claude signs the member in again on its own. Agents that run unattended no longer stop when their login expires.
- **Queries can list child records inline.** A query such as `SELECT Id, (SELECT Id FROM Contacts) FROM Account` was refused. It now runs.
- **A clear message instead of a sign-in error.** Current Salesforce CLI versions hide the access token, so signing in through the CLI ended in `INVALID_AUTH_HEADER`. The server now says to run the one-time sign-in instead.
- **INSTALL.md in the download matches the Admin Guide.** It covers the three tracks, the sign-in with prompts and Claude Code.

The 35 operations are unchanged.

#### 🚨 Upgrade Considerations 🚨

- **Admin action (Track B, Claude):** redeploy the new release as your cloud's setup guide describes. No setting changes.
- **Users will notice:** on a local install (Track A) that signed in through the Salesforce CLI, the tools now ask for the one-time sign-in (Admin Guide, Step A3).
- **No admin action required:** Copilot Studio deployments (Track C) work exactly as before.

*Release 1.3.2 — October 24, 2026*
