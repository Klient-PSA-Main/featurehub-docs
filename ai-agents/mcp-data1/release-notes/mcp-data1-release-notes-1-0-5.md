---
title: "MCP Data1 - Release Notes - 1.0.5"
type: "Release Notes"
feature: "MCP Data1"
category: "AI Agents"
published: "2026-08-10"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B205KAC"
keywords: "MCP Data1, release notes, 1.0.5, Copilot Studio, no tools showing, tools list, hosted mode, per-user OAuth"
---

# MCP Data1 - Release Notes - 1.0.5

> MCP Data1 1.0.5 fixes hosted mode hiding its tools from Microsoft Copilot Studio. Tools can now be listed before a user signs in, while running a tool still requires that user's own Salesforce token.

*Release Notes · [MCP Data1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B205KAC)*

---

Release 1.0.5 — Fix

# MCP Data1 — What's New in 1.0.5

Copilot Studio can now see the tools when you add the server.

#### What's Fixed

In **hosted** mode the server refused any request that did not carry a signed-in user's token — and that included simply **asking which tools exist**. Microsoft Copilot Studio lists a server's tools at the moment a maker adds it, before anyone has signed in, so the connection appeared to succeed while **no tools ever appeared**. Listing the tools now works without a sign-in, so they show up as soon as the server is added.

### Details

- **Who is affected:** hosted deployments only (the shared server used with Copilot Studio). **Local, per-machine installs are unaffected.**
- **Symptom it removes:** the server connects successfully, its logs show the tools loaded, but Copilot Studio shows an empty tool list.
- **Security is unchanged.** Listing tools reveals only their names and input fields — the same information published in this documentation, and never any of your Salesforce data. **Running** a tool still requires the signed-in user's own Salesforce token, and every action continues to run as that individual user with their own permissions and audit trail.
- **Clearer message when a token is missing:** attempting to run a tool without one now explains exactly what is absent and points to the per-user OAuth setting in Copilot Studio, instead of failing silently.

#### Upgrade Considerations

None beyond replacing the file. Download 1.0.5, rebuild your container image, and redeploy. No new settings, no permission changes, and no change to how anyone signs in. This release also includes the 1.0.4 fix for hosted servers that were unreachable from outside their container.

*Release 1.0.5 — August 10, 2026*
