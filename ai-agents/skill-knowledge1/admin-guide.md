---
title: "SKILL Knowledge1 - Admin Guide"
type: "Admin Guide"
feature: "SKILL Knowledge1"
category: "AI Agents"
published: "2026-10-24"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AYurKAG"
keywords: "SKILL Knowledge1, admin, setup, permissions, governance"
---

# SKILL Knowledge1 - Admin Guide

> Install, connect, and govern SKILL Knowledge1 - the Knowledge Article lifecycle skill powered by the Klient MCP Knowledge 1 server.

*Admin Guide · [SKILL Knowledge1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AYurKAG)*

---

Admin Guide

# SKILL Knowledge1

How to install, connect, and verify the SKILL Knowledge1 skill and the Klient MCP Knowledge 1 server that powers it - plus the permissions it needs and the governance it enforces.

### In This Guide

- [1. Dependency: MCP Knowledge 1 First](#dependency)
- [2. Setup Steps](#setup)
- [3. Permissions Checklist](#permissions)
- [4. Governance the Skill Enforces](#governance)
- [5. Bulk Import / Migration](#bulk-import)
- [6. Troubleshooting](#troubleshooting)

---

## 1. Dependency: MCP Knowledge 1 First

### The skill is inert on its own

SKILL Knowledge1 is just a playbook - a set of instructions you add to Claude. It brings the operational judgment for running Salesforce Knowledge safely, but it performs no Salesforce work itself. Every article read and write is driven through the **Klient MCP Knowledge 1** server.

That server **must be installed, connected, and working first.** The skill connects to nothing on its own and holds no credentials. All Salesforce access and permissions come from MCP Knowledge 1 running as the signed-in user - it signs in once with that user's own Salesforce login. If the server is not present or not connected, the skill's actions report the tools as unavailable.

## 2. Setup Steps

Step 1: Install and connect the Klient MCP Knowledge 1 server ▼

**Why:** The skill drives this server. Without it connected, every article action fails because the underlying tools are unavailable.

1. Sign in to the **Customer Community**.
2. Open the **My Products** page.
3. Locate **Klient MCP Knowledge 1** and follow its listed steps to install and connect the server.
4. Sign it in once with the user's own Salesforce login (**node mcp-knowledge1.mjs login**) - the server acts as the signed-in user, so it inherits exactly that user's Knowledge permissions.
5. Confirm the server is connected and working before installing the skill.

Step 2: Install SKILL Knowledge1 ▼

**Why:** Installing the skill makes the Knowledge lifecycle playbook available and auto-activating inside Claude.

**Use Claude Desktop or Claude Code.** MCP Knowledge 1 runs only on each person's own machine and has no hosted option, so Claude in a web browser cannot reach it. The skill can still be uploaded through claude.ai (options A and B); it then appears in Claude Desktop.

Download the SKILL Knowledge1 zip from the Feature Hub, then install it.

Pick the one option that matches how you use Claude.

**A. Whole Claude organization** (Team or Enterprise plan, Owner or Admin role)

1. In claude.ai, open **Admin settings → Plugins & skills**.
2. Click **Add → Upload a skill** and pick the zip exactly as downloaded. Do not unzip it.
3. Everyone in the organization finds it under **Customize → Skills → From your organization**.

Full steps: [How do I add Klient Skills to Claude for my whole team?](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cb4z0AA)

**B. Just you, in claude.ai or Claude Desktop**

1. Open **Customize → Skills → Add → Upload skill**.
2. Pick the zip exactly as downloaded. Do not unzip it.

**C. Claude Code**

1. Unzip the download into `~/.claude/skills/` (Windows: `%USERPROFILE%\.claude\skills\`). For one project only, unzip into `<your-project>/.claude/skills/` instead.
2. Check that `~/.claude/skills/klient-skill-knowledge1/SKILL.md` exists.
3. Restart Claude Code.

Step 3: Verify activation ▼

**Why:** This confirms the skill loaded and the MCP Knowledge 1 server is connected and reachable.

1. Ask Claude **What Klient skills do I have?** and confirm SKILL Knowledge1 is listed.
2. For a safe, read-only smoke test, ask Claude to **find the Knowledge Article about [some topic]**. It should run a search/lookup without writing anything.

Step 4 (optional): Use in other MCP-capable clients (Cursor, Copilot) ▼

**Why:** The skill works anywhere the MCP Knowledge 1 server runs, even where skills do not auto-activate.

1. Confirm the Klient MCP Knowledge 1 server is installed and connected in your client (see Step 1).
2. Add the skill's **SKILL.md** to the assistant's context or rules.
3. Invoke the skill explicitly in your prompts, since it will not auto-activate in these clients. The knowledge inside works anywhere; only the auto-activation is Claude-specific.

## 3. Permissions Checklist

### Same permissions as MCP Knowledge 1

The skill adds no permission set of its own. It requires exactly what the MCP Knowledge 1 server requires, because it acts entirely through that server as the signed-in user.

- **Lightning Knowledge enabled** on the Salesforce org, with a rich-text body field on the Knowledge object.
- An **API-enabled user** with **Knowledge permissions** - **Manage Articles** is required to create, publish, version, and archive articles.
- The user signs in through the **Klient MCP Local** app; its Consumer Key comes from your Salesforce admin (MCP Data1 Admin Guide, Step A1).
- Read-only lookups (search / query) work with read access, but any create / publish / version / archive needs Manage Articles.

The skill uses **standard Lightning Knowledge fields only** (Title, UrlName, Summary, Language, channel-visibility flags, and the rich-text body), so it works on any standard Knowledge org with no custom fields, picklists, or record types required.

## 4. Governance the Skill Enforces

### Safe-by-default lifecycle rules

The MCP server owns correctness; the skill owns the operational judgment that keeps a Knowledge base clean and nothing published to the wrong audience.

- **One draft at a time.** Lightning Knowledge allows exactly one Draft per article. The skill always finds the article first and reads its state before creating or editing, so it never triggers a second-draft conflict.
- **Version, never edit a published article in place.** A live (Online) article is versioned into a new draft; the current version stays live until the new one is published.
- **Archive, not delete.** Publishing a new version auto-archives the prior one. Explicit archive is break-glass only - to retire an article on purpose, after the user confirms. Version records are never deleted as a shortcut.
- **Channel / visibility planning at publish.** Publishing is the consequential step that exposes content. The skill picks channels deliberately - Community (public/guest), Internal (authenticated users), Partner - and asks the user when the audience is unclear rather than defaulting to public.
- **Stuck-draft recovery.** When an article is locked (for example by an approval process) or has an orphaned draft, the skill stops, reports the real state, and never runs destructive recovery Apex or deletes version history on its own.

## 5. Bulk Import / Migration

### A repeatable playbook for migrating existing content

Moving a batch of existing HTML or Markdown content into Knowledge Articles (KAVs) is a distinct, repeatable job. The skill runs it idempotently so it is safe to re-run and resumable if interrupted.

- **Idempotent per item:** it resolves each article's current state first, so a re-run never double-creates or hits a draft conflict.
- **Stable slugs:** derives a unique, URL-safe **urlName** per item and reuses it on re-runs.
- **Clean HTML:** normalizes Markdown to HTML, strips scripts/styles and document wrappers, and uploads images rather than inlining them.
- **Gated publish:** imports as Drafts for review by default and confirms with the user before any bulk publish, since publishing exposes the whole batch at once.

**Rate and scope considerations:** large migrations run in confirmed batches with a run log, never silently truncated. Each item's action (created / versioned / updated / skipped) and any warning is recorded honestly, and the run reports the true outcome rather than implying a clean 100%.

## 6. Troubleshooting

### Common Issues

#### Issue: The skill does nothing / actions report tools unavailable

**Cause:** The Klient MCP Knowledge 1 server is not installed or not connected, so the skill has nothing to drive. The skill does nothing without MCP Knowledge 1 connected.

**Solution:**

1. Re-download the Klient MCP Knowledge 1 server from the Customer Community **My Products** page.
2. Sign the server in again: **node mcp-knowledge1.mjs login**.
3. Retry the skill action.

#### Issue: "already exists" when creating an article

**Cause:** An article with that urlName already exists.

**Solution:** Switch to the version/update flow - create a new version of the existing article (the error includes the existing IDs), or edit its open draft.

#### Issue: "A draft version already exists" when creating a version

**Cause:** The one-draft rule - an open draft is already present on the article.

**Solution:** Edit that existing draft instead of creating a new version.

#### Issue: "You can't perform this action" when versioning

**Cause:** An approval process is likely locking the article.

**Solution:** Stop. The user or an admin must approve or recall the record in Salesforce first. Do not delete versions or run recovery Apex - that destroys version history.

#### Issue: "No rich-text (HTML) field found"

**Cause:** The org's Knowledge object has no body field yet.

**Solution:** An admin must add a Rich Text Area field to the Knowledge object. This is an org setup step, not something the skill can work around.

#### Issue: Insufficient access on create / publish / version / archive

**Cause:** The signed-in user lacks the **Manage Articles** Knowledge permission.

**Solution:** Grant the user Manage Articles (and confirm Lightning Knowledge is enabled and the user is signed in to the server), then retry.
