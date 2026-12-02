---
title: "MCP Knowledge1 - Release Notes - 1.0.4"
type: "Release Notes"
feature: "MCP Knowledge1"
category: "AI Agents"
published: "2026-09-10"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BJovKAG"
keywords: ""
---

# MCP Knowledge1 - Release Notes - 1.0.4

> MCP Knowledge 1 v1.0.4 restores the Content-Type header on REST writes, fixing "Missing Content-Type HTTP header" failures on createArticleVersion and publishKnowledgeArticle. Drop-in update.

*Release Notes · [MCP Knowledge1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BJovKAG)*

---

Release 1.0.4 — Fix

# MCP Knowledge 1 — Publishing & Versioning Restored

Fixes a "Missing Content-Type HTTP header" error that blocked article publish and version-create in v1.0.3.

**What's Fixed in 1.0.4**

v1.0.3 introduced a regression: `createArticleVersion` and `publishKnowledgeArticle` failed with **"Missing Content-Type HTTP header."** v1.0.4 restores the missing header, so publishing and versioning work again. It is a drop-in update: the 11 tools and their parameters are unchanged.

### What Changed

- **Fixes "Missing Content-Type HTTP header"** — v1.0.3's authentication rework replaced the shared connection layer and inadvertently dropped the `Content-Type: application/json` header on REST `POST`/`PATCH` requests. The Salesforce Knowledge Management endpoints reject a JSON body without it, so `createArticleVersion` and `publishKnowledgeArticle` failed.
- **One-line, one-place fix** — the header is restored on every REST write, repairing version-create, publish, and archive together.
- **Unaffected tools** — `updateDraft` and the read tools were never impacted; they do not go through the REST write path.

**Upgrade**

Recommended for anyone on v1.0.3. Drop-in update — no changes to tools, parameters, or setup. Download MCP Knowledge 1 v1.0.4 from the Klient Customer Community (My Products) and reinstall it in your MCP client.

*Release 1.0.4 — September 10, 2026*
