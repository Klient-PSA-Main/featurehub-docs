---
title: "MCP Data1 - Release Notes - 1.0.3"
type: "Release Notes"
feature: "MCP Data1"
category: "AI Agents"
published: "2026-07-22"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AowPKAS"
keywords: "MCP Data1, release notes, 1.0.3, getCurrentUser, hosted mode, CLI-free login, OAuth, PKCE, per-user identity, work schedule"
---

# MCP Data1 - Release Notes - 1.0.3

> MCP Data1 1.0.3 adds getCurrentUser (34 tools), a CLI-free browser sign-in (the Salesforce CLI is now optional), an optional hosted mode for team AI agents with per-user identity, and security hardening.

*Release Notes · [MCP Data1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AowPKAS)*

---

Release 1.0.3 — Feature Update

# MCP Data1 — What's New in 1.0.3

A new "who am I" tool, a CLI-free sign-in, a hosted mode for team agents, and security hardening.

#### What's New

MCP Data1 1.0.3 adds the `getCurrentUser` tool (bringing the total from 33 to 34), a new **CLI-free sign-in** that removes the Salesforce CLI as a requirement, an optional **hosted mode** so a whole team can use MCP Data1 through a shared AI agent (for example in Microsoft Copilot Studio), and a round of security hardening. Existing installs keep working unchanged — the Salesforce CLI still works as a fallback.

### New Capabilities

- **Know who you are — `getCurrentUser`** — A read-only tool that returns the signed-in Salesforce user together with their active timesheet Project Resource and weekly work schedule, so your assistant can scope "my timesheet", "my schedule", and "my resource" with no manual lookup. This is the 34th tool.
- **Sign in without the Salesforce CLI** — A one-time browser sign-in connects MCP Data1 under your own Salesforce identity using OAuth. The Salesforce CLI is now **optional** (kept only as a fallback), so a fresh install needs just Node.js and the product file.
- **Hosted mode for team agents** — MCP Data1 can now run as a shared, remote server that Microsoft Copilot Studio (and other remote-capable AI tools) connect to, so you can publish an agent to your whole team. Every request still runs as the **individual employee's own Salesforce identity** — there is no shared service account.
- **Security hardening** — Per-request isolation so nothing is shared between users, validation of the caller's token before it is used, secret redaction in logs and errors, and a fail-closed default — all covered by an automated test suite.

### Tool Details

- **`getCurrentUser` (Identity — new capability area)** — No inputs, read-only. Returns the authenticated user (id, name, username), their active timesheet Project Resource, and its work schedule (planned hours per weekday plus target utilization). Resolves identity per request, so it is correct in both single-user (local) and multi-user (hosted) mode. Edge cases — no resource, multiple active resources, or no work schedule — are returned in the response rather than raised as errors.

#### Upgrade Considerations

None for existing installs — 1.0.3 is a drop-in update, and the Salesforce CLI you already use keeps working. To adopt the new **CLI-free sign-in**, a Salesforce admin creates a small OAuth "External Client App" once and shares its Consumer Key with the team; each person then runs the one-time browser sign-in. The **hosted mode** (for Copilot Studio and other team agents) is an optional deployment set up with Klient. Full steps are in the MCP Data1 **Admin Guide**.

*Release 1.0.3 — July 22, 2026*
