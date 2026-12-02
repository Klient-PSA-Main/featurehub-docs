---
title: "MCP Knowledge1 - Feature Reference"
type: "Feature Reference"
feature: "MCP Knowledge1"
category: "AI Agents"
published: "2026-10-24"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AYmnKAG"
keywords: "MCP Knowledge 1, Salesforce Knowledge, Lightning Knowledge, KAV, publish, version, archive, CMS, SOSL"
---

# MCP Knowledge1 - Feature Reference

> Complete reference for MCP Knowledge 1: 11 tools for the Salesforce Knowledge lifecycle - search, create, draft, publish, version, archive, plus CMS images.

*Feature Reference · [MCP Knowledge1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AYmnKAG)*

---

Feature Reference

# MCP Knowledge1

MCP Knowledge1 is the Model Context Protocol server for the Salesforce Knowledge lifecycle. It connects any MCP client or Agentforce-style assistant to a Salesforce org's Knowledge base, covering the full article lifecycle - search, create, draft, publish, version, and archive - plus CMS image management, using only standard Lightning Knowledge fields so it works on any Knowledge org.

Connection & Safety Model

[1.1 Salesforce Sign-In](#feature-1-1) [1.2 Standard Fields Only](#feature-1-2) [1.3 No Hard Deletes](#feature-1-3) [1.4 Requirements](#feature-1-4)

Search & Query

[2.1 Search Articles](#feature-2-1) [2.2 Query Knowledge Article](#feature-2-2)

Authoring & Lifecycle

[3.1 Create Knowledge Article](#feature-3-1) [3.2 Create Article Version](#feature-3-2) [3.3 Update Draft](#feature-3-3) [3.4 Publish Knowledge Article](#feature-3-4)

Version History & Archive

[4.1 Get Article Version History](#feature-4-1) [4.2 Archive Knowledge Article](#feature-4-2)

CMS Images

[5.1 Query CMS Content](#feature-5-1) [5.2 Upload CMS Content](#feature-5-2) [5.3 Link CMS Content to Article](#feature-5-3)

---

## 1. Connection & Safety Model

### 1.1 Salesforce Sign-In

MCP Knowledge1 connects to your Salesforce org under your own login, with no separate credential to manage.

#### What it does

The server signs in once through your browser (**node mcp-knowledge1.mjs login**), so Single Sign-On and Multi-Factor Authentication continue to work. The sign-in renews itself.

#### Who it's for

Knowledge authors, documentation teams, and administrators using an MCP client.

#### Why use it

No separate password to store. Every operation runs as the signed-in user, so Knowledge object permissions and field-level security are honored automatically.

#### How It Works

1. Sign in once with **node mcp-knowledge1.mjs login**.
2. MCP Knowledge1 uses that sign-in for all reads and writes, and renews it on its own.
3. Because operations run as **you**, you only see and change articles your profile already permits.

### 1.2 Standard Lightning Knowledge Fields Only

MCP Knowledge1 uses only standard Lightning Knowledge fields, so it works on any Knowledge org.

#### What it does

Every operation works against standard Lightning Knowledge fields - Title, UrlName, Summary, Language, channel visibility, and the rich-text body - with no dependency on org-specific custom fields.

#### Who it's for

Administrators and documentation teams on any Salesforce org with Lightning Knowledge enabled.

#### Why use it

Because it relies only on the standard schema, the same server works across orgs without custom configuration.

#### Notes

- Requires Lightning Knowledge to be enabled and an API-enabled user with Knowledge permissions.

### 1.3 No Hard Deletes

MCP Knowledge1 is read and write only - it never destroys articles.

#### What it does

The product exposes no hard-delete operation. Articles are created, edited, versioned, and published; retirement is handled by archiving an Online article.

#### Who it's for

Administrators who want a safe authoring surface for their Knowledge base.

#### Why use it

Articles can be retired but never destroyed, so content loss through the assistant is impossible.

#### Notes

- To retire an article, archive (unpublish) it rather than deleting it - see **Archive Knowledge Article**.

### 1.4 Requirements

What the org and workstation need for MCP Knowledge1 to run.

#### What it does

Runs as a local MCP server (Node 18+) that calls the Salesforce API as you.

#### Who it's for

Administrators setting up the server for their documentation team.

#### Why use it

A short, predictable prerequisite list makes setup repeatable across machines and orgs.

#### Notes

- Requires **Node 18+**, the Consumer Key of the **Klient MCP Local** app, **Lightning Knowledge** enabled, and an **API-enabled user** with Knowledge permissions.
- Current version: **v1.0.0**.

## 2. Search & Query

### 2.1 Search Articles

Full-text search across the Knowledge base.

#### What it does

The **searchArticles** operation runs a full-text SOSL search across articles, returning matches found in the title and body.

#### Who it's for

Authors and support teams looking for existing content before writing or answering.

#### Why use it

Find relevant articles by topic in conversation, without browsing the Knowledge base by hand.

F1

Pending capture

**Title:** MCP Knowledge1 returning Salesforce Knowledge search results inside an AI assistant chat

**Alt:** AI assistant showing matching Salesforce Knowledge Articles by title and body via MCP Knowledge1

**Filename:** mcp-knowledge1-search-articles-ai-assistant.png

**Location:** [XXX - MCP client chat after a full-text article search]

#### Key Parameters

- Search term - the text to match across article title and body.

#### Klient Behavior

- Uses **SOSL** full-text search, so matches span title and body across articles.

### 2.2 Query Knowledge Article

Find one article by its URL name.

#### What it does

The **queryKnowledgeArticle** operation locates an article by its **urlName**, returning its record Ids, version number, and publish status.

#### Who it's for

Authors and automations that need to resolve a specific article before editing or publishing it.

#### Why use it

Confirm whether an article already exists, and which version is live, before creating or changing it.

#### Key Parameters

- URL name (**urlName**) - the article's URL-safe slug.
- Optional publish status filter.

#### Klient Behavior

- Checks the **Online** version first, then falls back to **Draft**.
- Returns the article Id, version Id, version number, and publish status.

## 3. Authoring & Lifecycle

### 3.1 Create Knowledge Article

Create a brand-new article in Draft.

#### What it does

The **createKnowledgeArticle** operation creates a new article in **Draft** status, with its record type, title, URL name, rich-text body, and metadata.

#### Who it's for

Authors starting a new piece of documentation.

#### Why use it

Stand up a fully populated draft from a single request, ready to review and publish.

#### Key Parameters

- Record type (**recordType**), title (**title**), URL name (**urlName**), body (**articleBody**), summary (**summary**).
- Classification: feature name (**featureName**), feature category (**featureCategory**), keywords (**keywords**).
- Type-specific: FAQ uses **question** and **answer**; Feature Spotlight uses **punchline**; Release Notes uses **release**.

#### Klient Behavior

- Always creates in **Draft** - publishing is a separate, explicit step.

### 3.2 Create Article Version

Start a new draft version of a published article.

#### What it does

The **createArticleVersion** operation creates a new **Draft** version of an existing published article, identified by its article Id.

#### Who it's for

Authors revising a live article without disturbing the published version.

#### Why use it

Edit a copy safely; the current Online version stays live until the new draft is published.

#### Key Parameters

- Article Id (**articleId**) - the published article to version.
- Optional new body and metadata for the draft.

#### Klient Behavior

- The new draft inherits the existing article's fields; supplied body or metadata overrides them.

### 3.3 Update Draft

Edit the content or metadata of a draft.

#### What it does

The **updateDraft** operation updates an existing draft's content and metadata, identified by its version Id.

#### Who it's for

Authors refining a draft before it goes live.

#### Why use it

Make changes to a working draft without recreating it.

#### Key Parameters

- Version Id (**versionId**) - the draft to edit.
- The content and/or metadata fields to change.

### 3.4 Publish Knowledge Article

Publish a draft to its channels.

#### What it does

The **publishKnowledgeArticle** operation publishes a draft to the chosen channels. Each channel name maps to a standard Salesforce visibility field: **Community** (also accepted as **Customer**) is *Visible to Customer*, the signed-in customer community; **Public** is *Visible In Public Knowledge Base*, readable by anyone without signing in; **Partner** is *Visible to Partner*; and **Internal** is *Visible In Internal App*.

#### Who it's for

Authors and editors making content live to the right audience.

#### Why use it

Take a reviewed draft Online and control who can see it, in one step.

#### Key Parameters

- The draft to publish, and the target channels (**Community** / **Customer**, **Public**, **Partner**, **Internal**).
- **The channel list is a full opt-in list** - any channel you do not name is switched off on the published article. Name every channel the article should remain visible in.

#### Klient Behavior

- Publishing promotes the draft to **Online**. Re-publishing an existing article always creates a **new version**: the version number goes up and the prior Online version is **archived** in the article's history, never overwritten in place. The result names the archived version, and the call returns an error if the version did not advance.
- **Community is not the same audience as Public.** Community is the signed-in customer community; Public is the open guest knowledge base. Choosing the wrong one either hides the article from customers or exposes it to the open web.
- **Internal visibility is always on and cannot be changed.** *Visible In Internal App* is read-only in the Salesforce API, so naming the **Internal** channel records intent but does not change anything.
- **Unknown channel names are rejected** rather than silently publishing to nothing.
- **The response reports the visibility it wrote**, and names any channel the publish switched off - so a change of audience is never silent.
- **When re-publishing an article that is already live**, check its current visibility first and pass the channels that match it, so a content update does not change who can see it.

## 4. Version History & Archive

### 4.1 Get Article Version History

List all versions of an article.

#### What it does

The **getArticleVersionHistory** operation lists an article's **Draft**, **Online**, and **Archived** versions.

#### Who it's for

Authors and administrators auditing how an article has changed over time.

#### Why use it

See the full version trail at a glance, including which version is currently live.

#### Key Parameters

- The article reference whose versions you want to list.

#### Klient Behavior

- Returns versions across all three states - Draft, Online, and Archived.

### 4.2 Archive Knowledge Article

Retire a live article. Break-glass.

#### What it does

The **archiveKnowledgeArticle** operation retires (unpublishes) an **Online** article, taking it out of the live Knowledge base.

#### Who it's for

Administrators removing outdated or incorrect content from circulation.

#### Why use it

Retire content safely - the article is archived, not destroyed, so it remains in history.

#### Key Parameters

- The Online article to archive.

#### Klient Behavior

- This is the only way to take an article out of circulation - a deliberate **break-glass** action, since there are no hard deletes.

## 5. CMS Images

### 5.1 Query CMS Content

Search the CMS workspace for content.

#### What it does

The **queryCMSContent** operation searches a CMS workspace for existing content, such as previously uploaded images.

#### Who it's for

Authors reusing images already in the CMS rather than re-uploading them.

#### Why use it

Find existing CMS content to reference before adding new uploads.

#### Key Parameters

- The CMS workspace and the search criteria.

### 5.2 Upload CMS Content

Upload an image to the CMS.

#### What it does

The **uploadCMSContent** operation uploads an image with a title and alt text into the CMS.

#### Who it's for

Authors adding screenshots and diagrams to their documentation.

#### Why use it

Get an image into the CMS, with accessible alt text, ready to link into articles.

#### Key Parameters

- The image, its title, and its alt text.

#### Klient Behavior

- Alt text is captured at upload time so linked images stay accessible.

### 5.3 Link CMS Content to Article

Attach CMS images to an article.

#### What it does

The **linkCMSContentToArticle** operation attaches one or more CMS images to a Knowledge Article.

#### Who it's for

Authors illustrating articles with managed CMS images.

#### Why use it

Reference CMS-hosted images from an article so visuals are managed centrally.

#### Key Parameters

- The Knowledge Article and the CMS image(s) to attach.

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Salesforce Sign-In | Connection & Safety Model | Sign in under your own Salesforce login |
| 1.2 | Standard Lightning Knowledge Fields Only | Connection & Safety Model | Works on any Knowledge org |
| 1.3 | No Hard Deletes | Connection & Safety Model | Retire by archiving, never destroy |
| 1.4 | Requirements | Connection & Safety Model | Node 18+, one-time sign-in, Lightning Knowledge |
| 2.1 | Search Articles (searchArticles) | Search & Query | Full-text SOSL search across articles |
| 2.2 | Query Knowledge Article (queryKnowledgeArticle) | Search & Query | Find an article by URL name |
| 3.1 | Create Knowledge Article (createKnowledgeArticle) | Authoring & Lifecycle | Create a new article in Draft |
| 3.2 | Create Article Version (createArticleVersion) | Authoring & Lifecycle | New draft version of a published article |
| 3.3 | Update Draft (updateDraft) | Authoring & Lifecycle | Edit a draft's content and metadata |
| 3.4 | Publish Knowledge Article (publishKnowledgeArticle) | Authoring & Lifecycle | Publish a draft to its channels |
| 4.1 | Get Article Version History (getArticleVersionHistory) | Version History & Archive | List Draft, Online, and Archived versions |
| 4.2 | Archive Knowledge Article (archiveKnowledgeArticle) | Version History & Archive | Retire an Online article (break-glass) |
| 5.1 | Query CMS Content (queryCMSContent) | CMS Images | Search CMS workspace content |
| 5.2 | Upload CMS Content (uploadCMSContent) | CMS Images | Upload an image with title and alt text |
| 5.3 | Link CMS Content to Article (linkCMSContentToArticle) | CMS Images | Attach CMS images to an article |

**Total Tools: 11**
