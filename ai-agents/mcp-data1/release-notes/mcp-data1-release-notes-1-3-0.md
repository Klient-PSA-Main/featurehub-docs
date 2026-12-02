---
title: "MCP Data1 - Release Notes - 1.3.0"
type: "Release Notes"
feature: "MCP Data1"
category: "AI Agents"
published: "2026-10-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cbHt0AI"
keywords: ""
---

# MCP Data1 - Release Notes - 1.3.0

> MCP Data1 can now be added to Claude as one connector for your whole organization: an Owner adds it once, and every member works in Klient PSA as themselves.

*Release Notes · [MCP Data1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cbHt0AI)*

---

Release 1.3.0 — Update

# MCP Data1 — What's New in 1.3.0

MCP Data1 can now be added to Claude as one connector for your whole organization: an Owner adds it once, and every member works in Klient PSA as themselves.

- **One connector for the organization.** You run MCP Data1 in your own Google Cloud project and a Claude Owner adds it once. Nothing is installed on anyone's machine, and Klient hosts nothing.
- **Everyone works as themselves.** Each member signs in to Salesforce once, and every action runs under their own login, permissions and audit trail. There is no shared service account.
- **Every Claude surface.** The same connector works in claude.ai, Claude Desktop and Claude Code.

Set it up with **Track B** of the Admin Guide, or **HOSTED-INSTALL-CLAUDE.md** in the download. The Copilot Studio setup is now **Track C**. The 35 operations are unchanged.

#### 🚨 Upgrade Considerations 🚨

- **No admin action required:** local installs (Track A) and Copilot Studio deployments (Track C) work exactly as before after the upgrade.
- **Admin action:** to use Claude centrally, follow Track B on a deployment of its own. Its new setting, `KLIENT_MCP_PUBLIC_URL`, must not be set on a Copilot Studio deployment.

*Release 1.3.0 — October 2, 2026*
