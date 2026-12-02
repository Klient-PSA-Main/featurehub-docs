---
title: "SKILL Knowledge1 - Quick Start Guide"
type: "Quick Start Guide"
feature: "SKILL Knowledge1"
category: "AI Agents"
published: "2026-10-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AYwTKAW"
keywords: "SKILL Knowledge1, quick start, install, Knowledge Articles"
---

# SKILL Knowledge1 - Quick Start Guide

> Run Salesforce Knowledge the right way: describe what an article should say and this AI skill handles the full lifecycle, governance and bulk import.

*Quick Start Guide · [SKILL Knowledge1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AYwTKAW)*

---

Quick Start Guide

# SKILL Knowledge1

Manage Salesforce Knowledge just by describing what you need. This guide walks you through getting set up and six everyday tasks the skill handles for you, from searching the knowledge base to migrating a whole batch of existing docs.

**SKILL Knowledge1** is an AI-powered, conversational Klient skill for running Salesforce Lightning Knowledge. There is no new screen to learn: you tell it in plain language what an article should say or what you want done, and it handles the lifecycle - find, draft, publish to the right audience, version and archive - while enforcing the governance rules Lightning Knowledge expects (one draft at a time, version-vs-edit, archive-not-delete). You bring the content; the skill brings the safe process. It only ever creates or updates - it never deletes your published work behind your back.

### In This Guide

- [Before You Start](#prereqs)
- [Install the Skill](#install)
- [1. Search the Knowledge Base](#search)
- [2. Draft and Publish to the Right Channel](#publish)
- [3. Cut a New Version of a Published Article](#version)
- [4. Recover a Stuck Draft](#recover)
- [5. Archive (Retire) an Old Article](#archive)
- [6. Bulk-Import Existing Docs](#import)

---

## Before You Start

### Install and Connect MCP Knowledge 1 First

This skill is **inert on its own** - it drives the **Klient MCP Knowledge 1** server. You must **install and connect that server before using the skill** (see the MCP Knowledge 1 install guide). Without it, the skill's actions will simply report that the tools are unavailable.

- The server needs a Salesforce org with **Lightning Knowledge enabled**.
- You need a user with **Knowledge permissions** (Manage / Publish Articles).
- It works on **any standard Lightning Knowledge org** - standard fields only; the server auto-discovers your rich-text body field, so there is no org-specific setup.

**Best experience in Claude** (Claude Code or claude.ai): once installed, the skill **auto-activates** when you ask to work with Knowledge - no setup per session. In other MCP-capable clients (Cursor, Copilot and similar) it will not auto-load, but it is **still usable**: add this skill as context and it follows the same playbook.

## Install the Skill

### Drop the Folder into Your Skills Directory

Download the **klient-skill-knowledge1** folder from the **Klient Feature Hub** (My Products), then:

1. Unzip the **klient-skill-knowledge1/** folder.
2. Move it into your Claude skills directory:

  - **Personal (all your projects):~/.claude/skills/klient-skill-knowledge1/** (Windows: **%USERPROFILE%\.claude\skills\klient-skill-knowledge1\**).
  - **One project only:<your-project>/.claude/skills/klient-skill-knowledge1/**.

3. Make sure **SKILL.md** sits at the top level of that folder.
4. Restart Claude Code (or reload claude.ai) so it picks up the new skill.

To confirm it loaded, ask **"What Klient skills do I have?"** or run a safe, read-only smoke test: **"Find the Knowledge Article about [something]."** It should search without writing anything.

## 1. Search the Knowledge Base

### Ask in Plain Language to Find an Article

Start by finding what is already there. Just describe what you are looking for - by topic or by exact name:

- *"Find the article about rate cards."* - a full-text search across the knowledge base.
- *"Show me the article with the URL name rate-cards-overview."* - an exact lookup that also reports the article's current state (published, draft, or brand-new).

This is read-only - nothing is changed. The skill always finds and reads an article's state before it creates or edits, so it knows the safe next step.

## 2. Draft and Publish to the Right Channel

### Write a New Article and Choose Its Audience

Tell the skill what the article should say and where it should appear. It creates a **Draft** first, lets you review, then publishes to the channel you choose:

- **Community** - the public / guest knowledge base (anyone, signed in or not).
- **Internal** - authenticated internal or portal users.
- **Partner** - partner users.

Creating an article does **not** publish it - that is a deliberate, separate step. If you are not sure who the audience should be, the skill asks before going live, because publishing is the one action that feels irreversible.

## 3. Cut a New Version of a Published Article

### Update Live Content Without Taking It Down

When an article is already published and you want to change it, ask the skill to **version** it - for example *"Update the published rate cards article."* It creates a new draft from the live version while the current one stays online, you refine the draft, and when you publish:

- The new version goes live and the version number bumps automatically.
- The previously published version is **auto-archived** for you - that is correct and automatic, not something you trigger.

The skill knows the difference between **versioning** a published article and **editing** an open draft, so it always takes the path that will not error.

## 4. Recover a Stuck Draft

### Get a Blocked Article Moving Again

Lightning Knowledge allows **exactly one draft per article**, and most Knowledge errors trace back to that rule. If an article seems stuck - a draft is already open, or a new version will not start - just say *"This article is stuck, can you sort it out?"*

The skill checks the article's real state and routes correctly: it edits the existing draft instead of creating a second one, and if an approval process is locking the article, it **stops and tells you** rather than forcing a risky workaround. It never destroys a blocking draft without your explicit confirmation.

## 5. Archive (Retire) an Old Article

### Take an Obsolete Article Down on Purpose

When an article is genuinely out of date, ask the skill to **archive** it - for example *"Retire the old onboarding article."* Archiving removes it from all channels, so:

- The skill **confirms with you first** - this is a deliberate, break-glass action, never part of a normal update.
- It is different from versioning: publishing a new version already auto-archives the old one, so you only archive when you truly want the article gone.

## 6. Bulk-Import Existing Docs

### Migrate a Whole Batch of HTML or Markdown into Knowledge

Moving a body of existing content - a folder of HTML or Markdown, an export, a wiki - into Knowledge is its own repeatable job. Point the skill at the batch and it follows a migration playbook that:

- Builds a work-list and derives safe, consistent **URL names** for each item.
- Decides per item whether to **create** a new article or **version** an existing one, so re-runs are safe and never trip the one-draft rule.
- Applies your **audience** choice consistently across the batch and keeps a resumable run log.

The result is your existing documentation imported cleanly, with the same governance applied to every article.

## Quick Reference

| What You Want | What to Say |
| --- | --- |
| Find an existing article | **"Find the article about rate cards."** |
| Write and publish a new article | **"Draft a community article about X and publish it."** |
| Update a published article | **"Cut a new version of the rate cards article."** |
| Fix a stuck draft | **"This article is stuck - sort it out."** |
| Retire an old article | **"Archive the old onboarding article."** |
| Import a folder of docs | **"Bulk-import these HTML files into Knowledge."** |

## Troubleshooting

### Common Issues

#### Issue: The skill says the Knowledge tools are unavailable

**Cause:** The skill works through the Klient MCP Knowledge 1 server. If that server is not installed or connected, the skill has nothing to drive.

**Solution:**

1. Install and connect **MCP Knowledge 1** first, following its install guide, against a Salesforce org with Lightning Knowledge enabled.
2. Ask **"What Klient skills do I have?"** to confirm the skill is available, then try your request again.

#### Issue: A new version will not start - it says a draft already exists

**Cause:** Lightning Knowledge allows only one draft per article, and an open draft is already in the way.

**Solution:**

1. Ask the skill to **edit the existing draft** instead of starting a new version.
2. If the article appears locked by an approval process, the skill will stop and flag it - follow its guidance rather than forcing a workaround.

### Next Steps

- Keep your published articles current by versioning them - the live article stays up while you edit, and the old version is archived automatically when you publish.
- When you have a backlog of existing docs, ask for a **bulk import** so the whole set lands in Knowledge with consistent URL names and audiences.
