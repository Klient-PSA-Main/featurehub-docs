# SKILL Knowledge1

**Category:** AI Agents · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=SKILL%20Knowledge1)

> An AI Klient skill that creates, governs, and bulk-migrates Salesforce Knowledge Articles by conversation, following every Lightning Knowledge rule for you.

| Tab | Articles |
| --- | --- |
| [Feature Spotlight](#feature-spotlight) | 1 |
| [Quick Start Guide](#quick-start-guide) | 1 |
| [Feature Reference](#feature-reference) | 1 |
| [Admin Guide](#admin-guide) | 1 |
| [Release Notes](#release-notes) | 3 |
| [FAQ](#faq) | 7 |

## Feature Spotlight

- [SKILL Knowledge1: Run Your Knowledge Base by Conversation](feature-spotlight.md) — An AI Klient skill that creates, governs, and bulk-migrates Salesforce Knowledge Articles by conversation, following every Lightning Knowledge rule for you.

## Quick Start Guide

- [SKILL Knowledge1 - Quick Start Guide](quick-start.md) — Run Salesforce Knowledge the right way: describe what an article should say and this AI skill handles the full lifecycle, governance and bulk import.

## Feature Reference

- [SKILL Knowledge1 - Feature Reference](feature-reference.md) — Feature reference for SKILL Knowledge1: a conversational skill that drives MCP Knowledge 1 to run the article lifecycle, governance, and bulk import on any org.

## Admin Guide

- [SKILL Knowledge1 - Admin Guide](admin-guide.md) — Install, connect, and govern SKILL Knowledge1 - the Knowledge Article lifecycle skill powered by the Klient MCP Knowledge 1 server.

## Release Notes

- [SKILL Knowledge1 - Release Notes - 1.0.0](release-notes/skill-knowledge1-release-notes-1-0-0.md) — Meet SKILL Knowledge1: a conversational AI playbook that creates, governs, and bulk-migrates Salesforce Knowledge Articles on any org.
- [SKILL Knowledge1 - Publishing Guidance Fix - Release Notes - 1.0.1](release-notes/skill-knowledge1-publishing-guidance-fix-release-notes-1-0-1.md) — Before, the skill offered a "silent fix" publish that could overwrite the live version. Now, re-publishing always creates a new version and archives the previou
- [SKILL Knowledge1 - Hosted Connector Fix - Release Notes - 1.0.2](release-notes/skill-knowledge1-hosted-connector-fix-release-notes-1-0-2.md) — The skill now finds its tools however MCP Knowledge1 is connected, not only by the name a local install gives them.

## FAQ

- [Can SKILL Knowledge1 migrate my existing docs into Knowledge?](faq/can-skill-knowledge1-migrate-my-existing-docs-into-knowledge.md) — Yes — an idempotent, resumable bulk-import playbook turns HTML/Markdown docs into Knowledge Articles, Draft-first with a gated publish.
- [Does SKILL Knowledge1 write the article content for me?](faq/does-skill-knowledge1-write-the-article-content-for-me.md) — No — you bring the content; the skill brings lifecycle and governance judgment and routes every write through MCP Knowledge 1.
- [How is SKILL Knowledge1 different from editing in the Knowledge console?](faq/how-is-skill-knowledge1-different-from-editing-in-the-knowledge-consol.md) — It is conversational and enforces governance — one draft at a time, version-vs-edit, archive-not-delete — so the safe path is the easy path.
- [What do I need installed to use SKILL Knowledge1?](faq/what-do-i-need-installed-to-use-skill-knowledge1.md) — You need the Klient MCP Knowledge 1 server (the skill is inert without it), and Claude Desktop or Claude Code; upload the skill zip in claude.ai or unzip it for
- [Which audiences can SKILL Knowledge1 publish to?](faq/which-audiences-can-skill-knowledge1-publish-to.md) — Community/public, Internal, and Partner — chosen deliberately at publish; multiple channels at once, and never defaulted to public silently.
- [Which Salesforce orgs does SKILL Knowledge1 work on?](faq/which-salesforce-orgs-does-skill-knowledge1-work-on.md) — Any org with Lightning Knowledge enabled — standard fields only, no custom schema required; custom fields are an optional passthrough.
- [Will SKILL Knowledge1 ever delete my articles?](faq/will-skill-knowledge1-ever-delete-my-articles.md) — No. Archive retires an article; publishing a new version auto-archives the prior one; SKILL Knowledge1 never hard-deletes.
