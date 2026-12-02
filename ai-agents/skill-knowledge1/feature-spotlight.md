---
title: "SKILL Knowledge1: Run Your Knowledge Base by Conversation"
type: "Feature Spotlight"
feature: "SKILL Knowledge1"
category: "AI Agents"
published: "2026-09-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AYrdKAG"
keywords: "Salesforce Knowledge management, Lightning Knowledge articles, AI knowledge base, Knowledge article governance, bulk import knowledge articles, KAV migration"
---

# SKILL Knowledge1: Run Your Knowledge Base by Conversation

> An AI Klient skill that creates, governs, and bulk-migrates Salesforce Knowledge Articles by conversation, following every Lightning Knowledge rule for you.

*Feature Spotlight · [SKILL Knowledge1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AYrdKAG)*

---

Klient Feature Spotlight

# SKILL Knowledge1: Run Your Knowledge Base by Conversation

An AI-powered Klient skill that creates, maintains, governs, and migrates Salesforce Knowledge Articles from a plain-language conversation.

Published on June 30, 2026

SKILL Knowledge1 is an AI-powered Klient skill for the authors and admins who keep a Salesforce Knowledge base healthy. You describe what an article should say and who should see it, and the skill handles the lifecycle: it finds the right article, opens a clean draft, edits the body, publishes to the correct audience, versions changes, and retires content safely, all from a conversation.

Running Lightning Knowledge by hand is unforgiving. There can be only one draft per article, editing a published article means versioning rather than overwriting, retiring an article means archiving rather than deleting, and a single misjudged publish can expose internal content to the public. SKILL Knowledge1 knows these rules and applies them for you, so the safe path is the easy path.

Because it uses only the standard Lightning Knowledge fields that every Knowledge org has, the skill works on any Knowledge base without custom setup. You bring the content; the skill brings the operational judgment.

## How the Skill Runs Your Knowledge Base in Salesforce

The skill runs through a conversation in Claude Code or claude.ai, driving the Klient MCP Knowledge 1 server underneath. You explain the intent, the skill picks the right purpose-built action, and Lightning Knowledge correctness is enforced by the server every time, no hand-written SOQL or Apex shortcuts.

### The Safe Article Lifecycle

Every change starts the same disciplined way. The skill finds the article first and reads its state, then chooses the correct move: create a brand-new draft, edit the open draft, or version a published article. It always checks before it commits, so you never trip the one-draft-at-a-time rule by accident.

### Audience Planning Built In

Publishing is the one action that feels irreversible, because it goes live. The skill makes the audience an explicit decision: public community knowledge, authenticated internal users, or partner users. If the right audience is not obvious, it asks before anything is exposed, so internal runbooks never leak to the public knowledge base.

### From Request to Published Article

Working an article with this Klient skill follows a predictable rhythm from request to live page:

1. **Find the article:** the skill locates it by URL name or full-text search and reads whether it is new, drafted, or published.
2. **Open the right draft:** it creates a new draft, edits the existing one, or versions the published article, never both at once.
3. **Write the content:** your wording goes into the rich-text body, summary, and title.
4. **Choose the audience:** you confirm community, internal, or partner visibility before going live.
5. **Publish and version:** publishing the new version auto-archives the previous one, keeping history clean.

## Why Conversational Knowledge Management for Authors and Admins

#### Governance You Cannot Forget

The one-draft rule, version-versus-edit decisions, and archive-not-delete policy are applied on every change. The skill keeps your draft hygiene clean so articles do not get stuck or lost.

#### Published to the Right Audience

Visibility is a deliberate choice, not a default. The skill plans community, internal, and partner channels with you, so the right people see each article and no one else.

#### Works on Any Knowledge Org

It uses only standard Lightning Knowledge fields, with no assumption of custom fields, picklists, or record types. The same skill runs unchanged on any Knowledge base.

## Recover Stuck Drafts and Retire Content Safely

Knowledge bases accumulate problems: a draft left open that blocks the next edit, an article locked by an approval process, or obsolete content that needs to come down. The skill carries the governance playbook for each. It recovers stuck or orphaned drafts, and when an article is genuinely obsolete it archives it on purpose, only after you confirm, because archive removes the article from every channel.

Deletion is never a shortcut. The skill never deletes a version to route around a rule, and it never destroys a blocking draft unless you explicitly confirm that irreversible step. Retiring content is a decision you make, with the skill handling the safe mechanics.

## Bulk-Import and Migrate a Whole Knowledge Base

Moving an existing body of content into Knowledge, a folder of HTML or Markdown, an export, or a wiki, is a distinct, repeatable job, and the skill carries a dedicated bulk-import playbook for it. It builds the work-list, derives safe URL slugs, decides create-versus-version per item so a re-run never fails on the one-draft rule, normalizes the HTML body, batches with confirmation, and applies audience defaults consistently across the whole set.

Because the playbook is idempotent and keeps a resumable run log, a large migration is safe to pause and re-run without creating duplicates or breaking on records that already exist.

## How Authors and Admins Use the Skill

Consider an admin who needs to update a published policy article, then migrate fifty legacy help pages into Knowledge before a launch.

#### Doing It Manually

The traditional Lightning Knowledge workflow looks like this:

1. Hunt for the article and check its publish status.
2. Remember to version rather than overwrite the live one.
3. Set each visibility flag by hand before publishing.
4. For the migration, create each article one at a time and hope none collide.
5. Untangle stuck drafts and approval locks as they appear.

Slow, error-prone, and one wrong publish away from exposing the wrong audience.

#### With the Skill

Conversational governance replaces the manual care:

1. Describe the edit; the skill finds, versions, and confirms the audience.
2. Hand over the batch; the playbook imports it safely and idempotently.
3. Approve each go-live, and history stays clean automatically.

The base stays governed, the right people see the right articles, and migrations re-run without fear.

### What Changes for Your Team

The shift is from remembering Lightning Knowledge's rules to simply describing intent. The skill handles the mechanical discipline, finding state, choosing version-versus-edit, planning audience, keeping history clean, so authors and admins focus on what the content should say and who should read it.

Adoption is low-effort because the experience is a conversation, not another screen to master. Teams describe articles the way they already talk about them, and the skill keeps the knowledge base safe, governed, and migration-ready.

The outcome is a Knowledge base that stays clean, publishes to the right audience every time, and can absorb a whole library of legacy content without manual drudgery.

### Screenshots

SKILL Knowledge1 Feature Spotlight - Klient PSA
