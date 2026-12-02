---
title: "MCP Knowledge1 - Release Notes - 1.0.2"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B7B3KAK"
keywords: "article published to the wrong audience, community vs internal visibility bug, public knowledge base channel, visible to customer setting, publish article to guest users, mcp knowledge channel mapping fix, why did my article show to customers, knowledge rest api publish, opt-in channels list, agent skill knowledge publishing"
---

# MCP Knowledge1 - Release Notes - 1.0.2

> MCP Knowledge 1 v1.0.2 fixes an inverted channel mapping in publishKnowledgeArticle: Community now correctly means the customer community, and a new Public channel targets the guest knowledge base.

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B7B3KAK)*

---

Release 1.0.2 — Fix

# MCP Knowledge 1 — Channel Mapping Fix

Publishing to “Community” now reaches the customer community, as the name says.

**Fixed**

`publishKnowledgeArticle` mapped its channel names to the wrong Salesforce visibility fields. **Community** wrote the public guest knowledge base and **Internal** wrote *Visible to Customer* — so publishing to “Internal” actually exposed the article to customers, and publishing to “Community” alone removed it from the customer community without reporting an error.

### Channel names now match the Salesforce fields

| Channel | Salesforce field | Audience |
| --- | --- | --- |
| `Community` (or `Customer`) | Visible to Customer | Signed-in customer community users |
| `Public` *(new)* | Visible In Public Knowledge Base | Anyone, without signing in |
| `Partner` | Visible to Partner | Partner portal users |
| `Internal` | Visible In Internal App | Internal users — always on, and read-only in Salesforce |

### Also in this release

- **Unknown channel names are rejected** — previously an unrecognised name silently turned every channel off.
- **Publishing now reports what it did** — the response returns the exact visibility written, and warns you by name when a publish removes a channel.

**🚨 Action Required 🚨**

`channels` is a full opt-in list: **any channel you do not name is switched off.** Because the names now point at the correct fields, an existing call that passes `["Community", "Internal"]` publishes to the customer community only — where it previously also reached the public knowledge base.

If you have saved prompts, scripts, or automations that publish articles, add `"Public"` wherever the article should stay readable without signing in. When updating an article that is already live, check its current visibility first and pass the channels that match, so a content update never changes who can see it.

*Release 1.0.2 — August 19, 2026*
