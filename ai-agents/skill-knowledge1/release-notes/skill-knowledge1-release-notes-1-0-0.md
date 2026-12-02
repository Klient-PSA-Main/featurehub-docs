---
title: "SKILL Knowledge1 - Release Notes - 1.0.0"
type: "Release Notes"
feature: "SKILL Knowledge1"
category: "AI Agents"
published: "2026-09-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AYq1KAG"
keywords: "SKILL Knowledge1, Knowledge Articles, KAV, publish, version, archive, bulk import"
---

# SKILL Knowledge1 - Release Notes - 1.0.0

> Meet SKILL Knowledge1: a conversational AI playbook that creates, governs, and bulk-migrates Salesforce Knowledge Articles on any org.

*Release Notes · [SKILL Knowledge1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AYq1KAG)*

---

Release 1.0.0 - New

# SKILL Knowledge1

An AI Knowledge skill that creates, maintains, governs, and bulk-migrates Salesforce Knowledge Articles through a simple conversation.

#### What's New

This first release of the Klient Knowledge skill brings conversational, AI-powered article management to Lightning Knowledge. Instead of clicking through the Knowledge console to draft, version, and publish, you describe what the article should say and the skill runs the safe lifecycle for you: find the article, create a draft, edit it, publish it to the right audience, version it, and archive it when it is time. It works on any Knowledge org because it uses only standard Lightning Knowledge fields, and it adds a repeatable playbook for migrating a whole batch of existing HTML or Markdown content into Knowledge Articles.

### Key Capabilities

- **Run the full article lifecycle safely:** Find an article, create a draft, edit it, publish it to the right audience, version a published article, and archive it on purpose - each step using only standard Lightning Knowledge fields, so it works on any Knowledge org.
- **Built-in Knowledge governance:** The skill respects the rules Lightning Knowledge enforces - one draft at a time, version-versus-edit decisions, stuck or orphaned draft recovery, and a strict archive policy - so nothing gets published to the wrong audience or lost.
- **Plan who can see each article:** Choose the right channel - Community (public), Internal, or Partner - deliberately at publish time, with audience planning applied consistently across a batch.
- **Repeatable bulk import and migration:** Migrate an existing body of HTML or Markdown content into Knowledge Articles with an idempotent, resumable playbook that derives stable URL slugs and applies audience policy across the batch.

#### Access

SKILL Knowledge1 requires the **MCP Knowledge 1** server - a skill is inert without its MCP server. Install the skill by dropping its folder into **~/.claude/skills/**, then simply ask Claude to write, update, or migrate a Knowledge Article. The skill works as a conversation in Claude, so there is no new Salesforce screen to learn. You bring the article content; the skill brings the operational judgment and routes every Salesforce write through MCP Knowledge 1. Because it never publishes to the wrong audience and never archives or deletes as part of a normal update, it is a safe companion for everyday Knowledge management.

*Release 1.0.0*
