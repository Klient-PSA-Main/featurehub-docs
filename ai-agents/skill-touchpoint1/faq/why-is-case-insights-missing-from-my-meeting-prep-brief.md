---
title: "Why is Case Insights missing from my meeting-prep brief?"
type: "FAQ"
feature: "SKILL Touchpoint1"
category: "AI Agents"
published: "2026-09-03"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFerKAG"
keywords: ""
---

# Why is Case Insights missing from my meeting-prep brief?

> Case data sits outside the MCP server's default scope. An administrator enables it with KLIENT_MCP_EXTRA_READABLE=Case; until then the block is omitted rather than invented.

*FAQ · [SKILL Touchpoint1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BFerKAG)*

---

**Question:** Why is Case Insights missing from my meeting-prep brief?

**Answer:** Because case data sits outside the MCP Data server's default object scope. That default is the Klient package (`Krow__*`) plus Account and Contact only, so a Case query is refused before it ever reaches Salesforce with "'Case' is out of scope for this Klient MCP product." This is configuration, not a fault. An administrator enables it by setting `KLIENT_MCP_EXTRA_READABLE=Case` on the server and restarting it. Until then the skill **omits the block and tells you case data is not enabled** — it will not invent counts, and it will not drop the section silently. Everything else in the brief is unaffected. Chatter is a separate matter: the server cannot read a feed at all, so there is no Recent Activity block here.
