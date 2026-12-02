---
title: "MCP Knowledge1: The Salesforce Knowledge Lifecycle, Driven by AI"
type: "Feature Spotlight"
feature: "MCP Knowledge1"
category: "AI Agents"
published: "2026-06-30"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AYoPKAW"
keywords: "MCP Knowledge1, Salesforce Knowledge MCP, Lightning Knowledge AI, run Knowledge lifecycle with AI, draft and publish Knowledge articles by talking, Model Context Protocol Salesforce Knowledge, knowledge base AI assistant, version Knowledge articles, archive Knowledge articles, bulk migrate Knowledge articles, Salesforce CMS images AI"
---

# MCP Knowledge1: The Salesforce Knowledge Lifecycle, Driven by AI

> Official Salesforce MCP servers can read Knowledge but can't run it. MCP Knowledge1 gives your AI the full lifecycle: draft, publish, version, archive.

*Feature Spotlight · [MCP Knowledge1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AYoPKAW)*

---

Klient Feature Spotlight

# MCP Knowledge1: The Salesforce Knowledge Lifecycle, Driven by AI

MCP Knowledge1 lets your AI assistant run the entire Salesforce Knowledge lifecycle — search, draft, publish, version and archive articles, plus manage their images — on any Knowledge org, under your own login.

Published on June 30, 2026

On This Page

- [What Is MCP Knowledge1?](#what-is-mcp-knowledge1)
- [Reading Knowledge vs Running It](#read-vs-run)
- [What MCP Knowledge1 Can Do](#what-it-can-do)
- [Works on Any Knowledge Org](#standard-fields)
- [Built to Be Safe](#built-to-be-safe)
- [What You Can Do With It](#use-cases)

MCP Knowledge1 is a Model Context Protocol server for Salesforce Lightning Knowledge, built for support teams, knowledge managers and documentation owners who would rather write, publish and maintain their knowledge base by talking to their AI assistant than by clicking through the Knowledge editor. It connects your assistant to your real Knowledge org, so you describe what you want and the article work happens in Salesforce.

The problem it solves is specific. The official Salesforce MCP servers can *read* Knowledge, but they cannot *run* it. They let an assistant look up an article; they do not let it create a draft, publish it to the right audience, cut a new version, or retire it. The lifecycle — the part that actually takes your time — stays manual.

MCP Knowledge1 closes that gap. It carries the rules Lightning Knowledge enforces — one draft at a time, version-versus-edit, channel visibility, archive-as-retire — so you express the intent and the server runs the full lifecycle correctly against your live articles, including the CMS images that go with them.

## What Is MCP Knowledge1?

MCP Knowledge1 is a Model Context Protocol server that links AI assistants such as Claude, Cursor or any MCP client to your Salesforce Lightning Knowledge org. Model Context Protocol is the open standard that lets an assistant talk to an outside system in a structured, reliable way.

Because the Knowledge governance rules live inside the server, the assistant does not have to guess how a draft becomes a published article, or what happens when you edit something that is already live. You stay in the AI chat you already use, and your articles stay in Salesforce where they belong.

## Reading Knowledge Is Easy. Running It Is the Hard Part.

Knowing an article exists is easy. Knowing whether to edit the live version or cut a new one, which channels an audience can see, and how to retire something without breaking links — that is the hard part, and it is exactly what MCP Knowledge1 handles for you.

### It runs the lifecycle, not just the lookup

Search, create, draft, publish, version and archive are all first-class operations. Where a read-only connection stops at finding an article, MCP Knowledge1 takes it all the way through to published and maintained.

### It keeps humans in the lead

MCP Knowledge1 is attended and headless. It works alongside a person inside their AI chat, with no separate console to open. You lead the conversation, and the server delivers the result into Knowledge.

### How a request becomes a safe change in Salesforce

A typical request flows through a clear, predictable sequence:

1. **You describe the intent** — Ask in plain language, for example to draft a new article or publish an updated one.
2. **MCP Knowledge1 applies the rules** — It maps your request onto Lightning Knowledge's draft, version and visibility model.
3. **It proposes the change** — For any write, it shows you exactly what it is about to do.
4. **You confirm** — Nothing is written until you approve it.
5. **It runs under your login** — The operation executes in Salesforce with your permissions, sharing rules and audit trail applied.

## What MCP Knowledge1 Can Do

MCP Knowledge1 offers 11 tools spanning the full Knowledge lifecycle, so you can move from a blank page to a published, versioned, image-rich article without leaving your AI assistant.

### Find what already exists

Search the knowledge base or query a specific article before you touch anything, so you build on what is there instead of creating duplicates. Finding the right article becomes a question you ask, not a filter you configure.

### Create, draft and publish

Spin up a brand-new article as a draft, refine the body and fields through conversation, then publish it to the audience you choose. The server respects the one-draft-at-a-time rule so the article moves through its states correctly the first time.

### Version and archive

When a published article needs real changes, cut a new draft version rather than editing live content, then review the full version history. When an article has run its course, archive it to retire it cleanly. Archive means retire — there is no hard delete — so your content is never destroyed.

### Manage the images, not just the words

Knowledge articles are rarely text alone. MCP Knowledge1 reaches into Salesforce CMS so your assistant can query existing content, upload a new image, and link it to the article — the screenshots and diagrams stay managed alongside the words.

### The Full Tool List (11 Tools)

Every operation is a single, predictable action. Here is the full set, grouped by area:

#### Find (2)

- `searchArticles` — Search the knowledge base for articles by term
- `queryKnowledgeArticle` — Look up a specific article and its fields

#### Create & Draft (3)

- `createKnowledgeArticle` — Create a brand-new article in Draft
- `createArticleVersion` — Cut a new draft version of a published article
- `updateDraft` — Edit the title, body and fields of a draft

#### Publish & Version (2)

- `publishKnowledgeArticle` — Publish a draft to the chosen audience
- `getArticleVersionHistory` — Review the full version history of an article

#### Retire (1)

- `archiveKnowledgeArticle` — Retire a published article (archive, never hard delete)

#### CMS Images (3)

- `queryCMSContent` — Find existing Salesforce CMS content
- `uploadCMSContent` — Upload a new image into CMS
- `linkCMSContentToArticle` — Attach CMS content to an article

**Read and write only** — archive retires an article, and there is no hard-delete operation anywhere in MCP Knowledge1.

## Works on Any Knowledge Org — Standard Fields Only

MCP Knowledge1 uses only standard Lightning Knowledge fields — title, URL name, summary, language, channel visibility and the rich-text body. There are no custom fields to install and no managed package to deploy.

That single design choice is what makes it portable. Because it never assumes a field that only your org has, it works on **any** Salesforce org with Lightning Knowledge enabled — yours, a customer's, a sandbox you are testing in — the same way every time. The article model it speaks is the one Salesforce ships.

## Built to Be Safe in Your Salesforce Org

#### Runs under your own login

Every action executes with your Salesforce user through your CLI session, so existing permissions and sharing rules are enforced. The standard audit trail captures what changed, just as it would for any user.

#### Archive, never hard delete

MCP Knowledge1 retires articles by archiving them. It has no ability to permanently delete an article, so your published knowledge cannot be destroyed through it.

#### Every write is confirmed first

Before any change is saved — a new draft, a publish, a new version, an archive — MCP Knowledge1 shows you what it intends to do and waits for your approval.

## What You Can Do With It

Once your assistant can run the lifecycle, everyday knowledge work turns into conversation:

#### Draft and publish a KB article by talking

Describe the article you need, refine the draft in the chat, then publish it to the right audience — without opening the Knowledge editor.

#### Bulk-migrate existing content

Point your assistant at a batch of existing HTML or Markdown docs and have it create the matching draft articles, ready for review and publish.

#### Manage versions with confidence

Cut a new version for real edits, review the history, and retire what is stale — the governance rules applied for you on every step.

### What Changes

Instead of switching between your AI assistant and the Salesforce Knowledge editor, you run the knowledge base from one place: the conversation. You describe the outcome, and MCP Knowledge1 carries the lifecycle rules so the result is correct, published to the right people, and safe.

Adoption is straightforward because there is no new tool to learn and nothing to install in the org. MCP Knowledge1 plugs into the AI assistant your team already uses, speaks only standard Knowledge fields, and is offered as a one-time, per-company license rather than a recurring subscription.

The result is a faster, calmer way to maintain your knowledge base. Knowledge managers and support teams spend less time clicking through editor screens and more time deciding what to say, with the confidence that every write was confirmed and every Knowledge rule was respected.

### Screenshots

S1

Pending capture

**Title:** MCP Knowledge1 drafting a new Salesforce Knowledge Article inside an AI assistant chat

**Alt:** AI assistant creating a Lightning Knowledge draft article via MCP Knowledge1 and asking for confirmation before writing

**Filename:** mcp-knowledge1-create-draft-ai-assistant.png

**Location:** [XXX - MCP client chat creating a Knowledge draft]

S2

Pending capture

**Title:** MCP Knowledge1 publishing an article and showing its version history in an AI chat

**Alt:** AI assistant publishing a Lightning Knowledge article to a channel and listing the article's version history

**Filename:** mcp-knowledge1-publish-version-history.png

**Location:** [XXX - MCP client chat after publishing an article]

MCP Knowledge1 Feature Spotlight — Klient PSA
