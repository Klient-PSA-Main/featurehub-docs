---
title: "MCP Knowledge1 - Release Notes - 1.0.0"
type: "Release Notes"
feature: "MCP Knowledge1"
category: "AI Agents"
published: "2026-06-30"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AYejKAG"
keywords: "MCP Knowledge 1, Salesforce Knowledge, KAV lifecycle, publish, version, archive, CMS"
---

# MCP Knowledge1 - Release Notes - 1.0.0

> MCP Knowledge1 connects your AI assistant to your Salesforce Knowledge base with the full article lifecycle — search, draft, publish, version, archive — plus CMS images.

*Release Notes · [MCP Knowledge1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AYejKAG)*

---

Release 1.0.0 — New

# MCP Knowledge1 — MCP for the Salesforce Knowledge Lifecycle

Run your whole Knowledge base by talking to your AI.

#### What's New

MCP Knowledge1 is the first release of the MCP server for the Salesforce Knowledge lifecycle. It connects AI assistants — Claude, Cursor, or any MCP client — to your org's Knowledge base with the full article lifecycle the official Salesforce MCP servers lack: search, create, draft, publish, version, and archive, plus CMS image management. It uses only standard Lightning Knowledge fields, so it works on any Knowledge org, and it authenticates through your own Salesforce CLI session — no separate token to manage. Writers and admins can now move articles through their entire lifecycle in a normal conversation, without clicking through screens.

### Key Capabilities

- **Find and read articles in plain language** — Full-text search across your Knowledge base and look up any article by its URL name, checking both Online and Draft states.
- **Run the full article lifecycle** — Create a draft, edit it, publish it to the right audience, version a published article, and archive what you want to retire — all by describing what you want.
- **Manage article images through CMS** — Upload images with title and alt text, query existing CMS content, and link images into your articles.
- **Works on any Knowledge org, safe by design** — Standard Lightning Knowledge fields only, your own Salesforce CLI session for auth, and read/write only — no hard deletes, because archive is the retire path.

R1

Pending capture

**Title:** MCP Knowledge1 publishing a Salesforce Knowledge article from an AI assistant chat

**Alt:** AI assistant using MCP Knowledge1 to take a Salesforce Knowledge article from draft to published

**Filename:** mcp-knowledge1-publish-article-ai-assistant.png

**Location:** [XXX - MCP client chat after asking to publish a Knowledge article]

### The 11 Tools

- **`searchArticles` (Search)** — SOSL full-text search across your Knowledge base.
- **`queryKnowledgeArticle` (Search)** — Finds an article by URL name, checking both Online and Draft states.
- **`createKnowledgeArticle` (Lifecycle)** — Creates a new Draft article.
- **`createArticleVersion` (Lifecycle)** — Starts a new draft version of an already-published article.
- **`updateDraft` (Lifecycle)** — Edits a draft article.
- **`publishKnowledgeArticle` (Lifecycle)** — Publishes to Community, Internal, or Partner channels.
- **`getArticleVersionHistory` (Lifecycle)** — Lists Draft, Online, and Archived versions of an article.
- **`archiveKnowledgeArticle` (Lifecycle)** — Retires an Online article — the safe alternative to deletion.
- **`queryCMSContent` (CMS)** — Finds existing CMS image content.
- **`uploadCMSContent` (CMS)** — Uploads images with title and alt text.
- **`linkCMSContentToArticle` (CMS)** — Links CMS images into an article.

#### Access

Download MCP Knowledge1 from the Klient Customer Community in the My Products section, then connect it to your AI assistant — full steps are in the Admin Guide. You will need Lightning Knowledge enabled, an API-enabled Salesforce user with Knowledge permissions, plus Node.js 18+ and the Salesforce CLI on your computer. MCP Knowledge1 authenticates through your existing Salesforce CLI session, so there is no separate token to set up.

*Release 1.0.0 — June 30, 2026*
