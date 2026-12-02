---
title: "MCP Knowledge1 - Release Notes - 1.0.1"
type: "Release Notes"
feature: "MCP Knowledge1"
category: "AI Agents"
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AvxtKAC"
keywords: "publish an article without author apex, knowledge management rest api publish, archive an article permission, execute anonymous no longer needed, mcp knowledge more robust publish, manage articles permission, content type fix, agent skill publishing articles, drop-in update 1.0.1"
---

# MCP Knowledge1 - Release Notes - 1.0.1

> MCP Knowledge 1 v1.0.1 publishes and archives through the Knowledge Management REST API instead of anonymous Apex, so Author Apex is no longer required.

*Release Notes · [MCP Knowledge1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AvxtKAC)*

---

Release 1.0.1 — Update

# MCP Knowledge 1 — More Robust Publish & Archive

Publishing and archiving now run through the Salesforce Knowledge Management REST API.

**What's New in 1.0.1**

MCP Knowledge 1 now publishes and archives articles through the Salesforce **Knowledge Management REST API** instead of running anonymous Apex. It is more robust, and it no longer requires the Author Apex (execute-anonymous) permission — only standard Knowledge permissions. This is a drop-in update: the 11 tools and their parameters are unchanged.

### What Changed

- **Publish & archive via the Knowledge Management REST API** — `publishKnowledgeArticle` and `archiveKnowledgeArticle` no longer run anonymous Apex; they call the standard Knowledge REST endpoints.
- **No Author Apex permission needed** — the user needs only their normal Knowledge permissions (Manage Articles); execute-anonymous is no longer required.
- **Reliability fix** — REST requests now send the correct `Content-Type`.

**Upgrade**

Drop-in update — no changes to tools, parameters, or setup. Download MCP Knowledge 1 v1.0.1 from the Klient Customer Community (My Products) and reinstall it in your MCP client. If your admin previously granted Author Apex just for MCP Knowledge 1, that is no longer needed.

*Release 1.0.1 — July 22, 2026*
