---
title: "MCP Knowledge1 - Quick Start Guide"
type: "Quick Start Guide"
feature: "MCP Knowledge1"
category: "AI Agents"
published: "2026-10-27"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AYgLKAW"
keywords: "MCP Knowledge 1, quick start, install, Salesforce Knowledge"
---

# MCP Knowledge1 - Quick Start Guide

> Connect your AI assistant to your live Salesforce Knowledge base and search, write, publish, and version articles by talking to it. Set up in minutes.

*Quick Start Guide · [MCP Knowledge1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AYgLKAW)*

---

Quick Start Guide

# MCP Knowledge1

MCP Knowledge1 connects your AI assistant to your live Salesforce Knowledge base, so you can search, write, publish, and version Knowledge Articles just by talking to it. This guide walks you through your first tasks, from setup to attaching an image.

### In This Guide

- [1. Before You Begin](#getting-started)
- [2. Connect and Install](#connect)
- [3. Confirm Your Assistant Can See Your Knowledge Base](#confirm)
- [4. Your First Wins](#first-wins)
- [Quick Reference](#quick-reference)
- [Troubleshooting](#troubleshooting)

---

## 1. Before You Begin

### Prerequisites

Make sure the following are in place before you set up MCP Knowledge1:

- **Node.js 18 or later** installed on your machine.
- The **Consumer Key** of your org's **Klient MCP Local** app and your **My Domain** address, from your Salesforce admin.
- **Lightning Knowledge enabled** in your Salesforce org.
- An **API-enabled Salesforce user** with Knowledge permissions (to read, create, and manage articles).

## 2. Connect and Install MCP Knowledge1

1. Download your MCP Knowledge1 product zip from the **Klient Feature Hub**, in the **My Products** section.
2. Install it, sign in once and connect your AI tool by following the [**MCP Knowledge1 Admin Guide**](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AYlBKAW).

## 3. Confirm Your Assistant Can See Your Knowledge Base

### Run a quick check

1. Open your AI assistant.
2. Ask it to **search the knowledge base** for a topic you know exists, for example "Search our knowledge base for onboarding."
3. If it returns matching articles, you are connected and ready to go.

Q1

Pending capture

**Title:** MCP Knowledge1 returning Salesforce Knowledge search results inside an AI assistant chat

**Alt:** AI assistant listing matching Salesforce Knowledge Articles after a search via MCP Knowledge1

**Filename:** mcp-knowledge1-search-ai-assistant.png

**Location:** [XXX - MCP client chat after searching the knowledge base]

## 4. Your First Wins

### Find and read

1. **Search the knowledge base.** Ask "Search our knowledge base for password reset" to find articles by topic.
2. **Find an article by its URL name.** Ask "Open the article with URL name getting-started-guide" to pull up a specific article directly.

### Write and publish

1. **Draft a new article.** Ask "Draft a new Knowledge Article titled How to Reset Your Password" and the assistant creates it in Draft for you to review.
2. **Publish it to the right audience.** Ask "Publish that article to our Community" — you can publish to **Community** (signed-in customers), **Public** (anyone, without signing in), or **Partner** channels. Internal visibility is always on. Name every channel the article should appear in: any channel you leave out is switched off.

### Version and review history

1. **Create a new version of a published article.** Ask "Create a new version of the password reset article so I can update it" — the published version stays live while you edit the draft.
2. **View version history.** Ask "Show me the version history of the password reset article" to see how it has changed over time.

### Add an image

1. **Upload an image to CMS and attach it.** Ask "Upload this screenshot to CMS and attach it to the password reset article" — the assistant uploads the image and links it into the article body.

MCP Knowledge1 is read and write only. To retire an article, ask the assistant to **archive** it — there is no hard delete, so archived content can be restored.

## Key Features

#### Plain-language knowledge work

Search, find, draft, publish, version, and attach images to Knowledge Articles just by asking.

#### Runs as you

Works under your own Salesforce login, so it respects exactly what you can see and do.

#### Publish where it counts

Send articles to Community, Public, or Partner channels, and version them safely while the live copy stays online.

#### Safe by design

Read and write only — articles are archived, never hard deleted, so nothing is lost.

## Quick Reference

| Action | What to ask your assistant |
| --- | --- |
| Search the knowledge base | **"Search our knowledge base for password reset."** |
| Find an article by URL name | **"Open the article with URL name getting-started-guide."** |
| Draft a new article | **"Draft a new Knowledge Article titled How to Reset Your Password."** |
| Publish to a channel | **"Publish that article to our Community."** |
| Create a new version | **"Create a new version of the password reset article."** |
| View version history | **"Show me the version history of the password reset article."** |
| Upload and attach an image | **"Upload this screenshot to CMS and attach it to the password reset article."** |
| Retire an article | **"Archive the old password reset article."** |

## Troubleshooting

### Common Issues

#### Issue: The assistant cannot find your articles

**Cause:** The server may not be connected to your Salesforce org yet, or Lightning Knowledge is not enabled.

**Solution:**

1. Run the one-time sign-in again: **node mcp-knowledge1.mjs login** (MCP Knowledge1 Admin Guide, Step 3).
2. Confirm Lightning Knowledge is enabled and your user has Knowledge permissions, as covered in the **MCP Knowledge1 Admin Guide**.

#### Issue: You cannot publish an article

**Cause:** Your Salesforce user may not have permission to publish to the chosen channel, or the article is not in Draft.

**Solution:**

1. Make sure the article is a Draft, then publish it to a channel you are allowed to manage (Community, Public, or Partner).

#### Issue: You cannot edit a published article directly

**Cause:** Published articles are read only. Edits are made on a new version.

**Solution:**

1. Ask the assistant to **create a new version** first, edit the draft, then publish it when ready.
