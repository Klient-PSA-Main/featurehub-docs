---
title: "MCP Knowledge1 - eLearning"
type: "eLearning"
feature: "MCP Knowledge1"
category: "AI Agents"
published: "2026-06-30"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AYhxKAG"
keywords: "MCP Knowledge 1, eLearning, training, Salesforce Knowledge"
---

# MCP Knowledge1 - eLearning

> Interactive course on MCP Knowledge1: CLI authentication and the standard-fields-only, no-hard-delete safety model, searching and querying articles, the four-step authoring lifecycle and the articleId versus versionId di

*eLearning · [MCP Knowledge1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AYhxKAG)*

---

MCP Knowledge1 lets an assistant work with Salesforce Knowledge directly — search articles, draft new ones, version and publish them, and attach images — without you clicking through the Knowledge UI for every step.

It is deliberately conservative: standard fields only, and nothing is ever destroyed.

## In this course you'll learn

- How it connects and what bounds it
- How to find an article by search or by URL name
- The four-step authoring lifecycle, and the ID that trips everyone up
- How versions and archiving work
- How images get into an article via the CMS

## Connecting, and What Bounds It

It runs as a local server that drives the Salesforce CLI against your org, authenticating **under your own login** — there is no separate credential to manage, and your existing access applies unchanged.

#### Standard Lightning Knowledge fields only

Every operation works against standard Lightning Knowledge fields — title, URL name, body, and the usual metadata.

That constraint is what makes it portable: it works on **any** Knowledge org rather than only one that has been shaped a particular way. The trade-off is that org-specific custom fields are outside its reach.

#### No hard deletes — ever

There is no destroy operation. Articles are created, edited, versioned and published; retirement happens through **archiving**, which takes an article out of the live Knowledge base without destroying it.

Published documentation is institutional memory. Making deletion impossible rather than merely discouraged is the right default.

#### Requirements

A local Node runtime and the Salesforce CLI authenticated to your org. If the server cannot reach the org, nothing else in this course will work — check that first.

## Finding an Article

Two ways in, for two different situations.

- **Search articles** — a full-text search across titles and bodies. Use it when you know roughly what the article says but not what it is called.
- **Query knowledge article** — looks up one article by its **URL name** and returns its record Ids, version number and publish status. Use it when you know exactly which article you mean.

The query route is the one to reach for before editing, because it hands you the identifiers the rest of the lifecycle needs — and tells you whether the article is currently Draft, Online or Archived, which determines what you can do next.

## The Authoring Lifecycle

Four operations, in a fixed order.

1. **Create knowledge article** — makes a brand-new article in **Draft**, with its record type, title, URL name, body and metadata. New articles always start as drafts.
2. **Create article version** — for an article that is already published, starts a **new draft version** of it. This is how you edit live documentation without taking it down.
3. **Update draft** — edits the content and metadata of a draft.
4. **Publish knowledge article** — publishes the draft to its channels: **Community**, **Internal** and **Partner**.

### The ID that trips everyone up

These operations do not all take the same identifier, and mixing them up is the most common failure.

- **Create article version** takes the **article** Id — the thing that persists across versions.
- **Update draft** takes the **version** Id — the specific draft you are editing.

One identifies the article across its whole life; the other identifies one revision of it. When an update fails with an unhelpful error, check you have passed the right one — query knowledge article returns both, which is why it is the natural first step.

## Versions and Archiving

**Get article version history** lists an article's **Draft**, **Online** and **Archived** versions together — the audit trail of how a piece of documentation evolved.

It is also the diagnostic for the most common confusion in Knowledge: an article can have a draft and a published version at the same time, and edits to the draft change nothing for readers until it is published. If someone says "I updated it but it still shows the old text", version history shows you why.

### Archiving is break-glass

**Archive knowledge article** retires an Online article, taking it out of the live Knowledge base. Treat it as deliberate retirement, not routine tidying.

Publishing a new version already supersedes the old one automatically — you do not archive to update something. Archiving is for content that should no longer be found at all.

## Images, via the CMS

Images live in a CMS workspace rather than being pasted into the article body. Three operations cover the flow:

1. **Query CMS content** — search the workspace for content that already exists. Do this first; reusing an existing image beats uploading a near-duplicate.
2. **Upload CMS content** — upload an image with a **title and alt text**. The alt text is not optional politeness; it is what makes the documentation usable by people relying on screen readers.
3. **Link CMS content to article** — attach one or more CMS images to the article.

Because images are managed content rather than embedded blobs, the same screenshot can illustrate several articles and be updated in one place.

You need to correct a typo in an article that is already published. What is the correct sequence?

- Archive the article, then create a new one with the corrected text
- Create an article version to open a new draft, update the draft, then publish it
- Update the draft directly — published articles are editable in place
- Delete the article and recreate it

Published articles are edited by opening a new draft version, changing that, and publishing it — the live article stays up throughout. Archiving is for retiring content, not updating it, and there is no delete operation at all.

An update-draft call keeps failing even though the article definitely exists. What is the most likely cause?

- The article Id was passed where the version Id was needed — update draft identifies a specific draft version
- The article is published to the wrong channel
- The CMS workspace has not been configured
- The article uses a custom record type

Create article version takes the *article* Id; update draft takes the *version* Id. They are different identifiers for different things, and confusing them is the classic failure. Query knowledge article returns both.

MCP Knowledge1 can permanently delete an article that was published by mistake.

- True
- False

False. There is no hard-delete operation. Articles are created, edited, versioned and published; the way to take something out of circulation is to archive it, which retires it without destroying the record or its history.

Why does MCP Knowledge1 restrict itself to standard Lightning Knowledge fields?

- Custom fields are not supported by the Salesforce CLI
- So it works against any Knowledge org, rather than only one shaped a particular way
- To keep article bodies under the size limit
- Because custom fields cannot be published to Community

Sticking to standard fields makes the server portable across orgs. The trade-off is real — org-specific custom fields are out of reach — but it means the same tooling works everywhere rather than needing configuration per org.

You are adding a screenshot to an article. Which steps are involved? Select all that apply.

- Query CMS content first, in case a suitable image already exists
- Upload the image with a title and alt text
- Link the CMS content to the article
- Paste the image directly into the article body
- Archive the previous version of the article

Images are managed CMS content rather than embedded blobs, which is what lets one screenshot illustrate several articles and be updated in one place. Checking for an existing image first avoids near-duplicates, and alt text is what makes the article usable with a screen reader.
