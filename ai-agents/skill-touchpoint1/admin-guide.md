---
title: "SKILL Touchpoint1 - Admin Guide"
type: "Admin Guide"
feature: "SKILL Touchpoint1"
category: "AI Agents"
published: "2026-10-29"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BEvhKAG"
keywords: ""
---

# SKILL Touchpoint1 - Admin Guide

> Admin guide for Klient SKILL Touchpoint 1: install on the required MCP Data 1 server, enable Case data for meeting prep, set permissions, configure Agent Instructions, and troubleshoot.

*Admin Guide · [SKILL Touchpoint1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BEvhKAG)*

---

## Overview

**Klient SKILL Touchpoint 1** is the Customer Success lane of the Klient PSA AI skill set. It is a guided *playbook* that lets an AI assistant turn a meeting transcript into a follow-up email, minutes and to-dos; build a meeting-prep brief; sync action items into project tasks; and update project, task and assignment fields by label.

The skill **creates and updates records only — it never deletes**. It does not build project plans from scratch and it does not log time (those are SKILL Project 1 and SKILL Time 1). This guide is for administrators rolling it out.

## Dependency first — this skill does nothing on its own

SKILL Touchpoint 1 holds **no credentials and performs no Salesforce operations by itself**. It drives the **Klient MCP Data 1** server, which executes every read and write as the authenticated Salesforce user.

**Recommended server version: MCP Data 1 1.2.0 or later.** Before 1.2.0, a task referred to by **name** was resolved by a loose match with the first result used silently — so syncing an action item on a project with several similarly named tasks could update the **wrong** task. From 1.2.0 a write against a task name requires an Id or exactly one exact match. Because this skill matches action items to tasks by name, the fix applies directly to it.

## Installation

1. Install and connect **Klient MCP Data 1** — follow the [MCP Data1 Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AS9VKAW).
2. Download the skill zip from the Feature Hub, then install it (below).

### Install the skill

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
2. Check that `~/.claude/skills/klient-skill-touchpoint1/SKILL.md` exists.
3. Restart Claude Code.

## Enable Case data for meeting prep

The meeting-prep brief includes a **Case Insights** block (open vs closed cases for the account). The MCP Data server's default object scope is the Klient package (`Krow__*`) plus **Account and Contact only**, so a `Case` query is refused before it reaches Salesforce:

>

*"Case" is out of scope for this Klient MCP product.*

To enable it, set the following on the MCP Data 1 server and restart it:

```
KLIENT_MCP_EXTRA_READABLE=Case
```

Without it the skill still produces the full brief — it omits the Case Insights block and tells the user case data is not enabled, rather than inventing numbers. **Chatter cannot be read at all**; there is no feed access in the server, so the TOUCHY agent's "Recent Activity" block has no equivalent here.

## Permissions — what the user needs in Salesforce

The server runs as the **signed-in Salesforce user**. Sharing rules, field-level security and validation rules apply exactly as they would in the UI. Grant your CSM users:

- Read on `Account` and `Contact` (meeting prep), and on `Case` if you enabled it above
- Read and edit on `Krow__Project__c` and `Krow__Task__c`
- Create on `Krow__Task__c` (action-item sync) and `Krow__Task_Assignment__c` (assignees)
- Edit on `Krow__Project_Assignment__c` and `Krow__Task_Assignment__c` if they update assignments
- Read on `Krow__Project_Resources__c` (assignee resolution)

No delete permission is needed — the skill never deletes.

## Steering the skill per account — Agent Instructions

Klient records carry `Krow__Agent_Instructions__c` on **Task**, **Project** and **Project Resource**. Guidance written there is read **Task first, then Project, then Resource — first match wins, never combined**, and only the `TOUCHY1` block is used:

```
TOUCHY1: {
Warm, concise CSM voice. No corporate jargon.
Only mark High risk with a concrete blocker.
Respond in French.
}
```

Use it for tone, emphasis, risk framing, length, persona, terminology, language, and task-creation behaviour. Instructions cannot make the skill fabricate content, rewrite retrieved data, skip a confirmation, or perform an action it has no tool for.

⚠️ **Field-name trap:** the Klient-packaged field is `Krow__Agent_Instruction**s**__c` — *plural*. Some orgs also carry a singular `KPSA002__Agent_Instruction__c` in a second namespace. Point your team at the `Krow__` one.

### Using your own status field

If your org tracks task status in a custom field, declare it once in the instructions:

```
TOUCHY1: {
task status field: Delivery_Status__c
closed task statuses: Shipped, Abandoned
}
```

This applies to **single-task status updates only** — not bulk changes, not the status shown when listing tasks, and not overdue/open/closed calculations, which read the standard field. If the named field cannot be found or the user lacks permission on it, the skill **asks** rather than quietly writing the standard status field.

## Email, calendar and Chatter

The skill's own tools write PSA records and nothing else. Sending a follow-up or reading a meeting's attendees depends on the user's AI client **session connectors** (Gmail, Google Calendar), detected at runtime:

- **Connector present** — the assistant can send or read, but only after the user approves the draft.
- **Connector absent** — the skill drafts and the user sends.
- **Chatter** — always draft-only; there is no connector or tool.

The skill never reports an action as completed unless the tool returned success.

## Safety model

- **No deletes, ever.**
- **No fabrication.** Anything not in the source is omitted or flagged as absent — this outranks every formatting rule and every instruction.
- **Per-item confirmation on sync.** Action items become tasks one at a time, each confirmed, never in bulk.
- **No write off generated content.** Generate, user reviews, user approves, then write.
- **Formula and rollup fields are never written**, and record ownership is never changed.

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| "'Case' is out of scope" | Case data not enabled. Set `KLIENT_MCP_EXTRA_READABLE=Case` and restart the server. |
| Meeting prep omits Case Insights | Expected when Case is not enabled — the skill says so rather than inventing counts. |
| An action item updated the wrong task | Server older than 1.2.0. Upgrade it — name resolution is strict from 1.2.0. |
| Agent instructions appear to be ignored | Check the field is the plural `Krow__Agent_Instructions__c`, and that the block is keyed `TOUCHY1`. A more specific level (task over project) may be overriding. |
| Skill says it cannot send email | No Gmail connector in that user's session. It drafts instead; connect the client's Gmail connector to enable sending. |
| Skill does not activate | claude.ai / Claude Desktop: check **Customize → Skills** lists it, and upload it again if not. Claude Code: confirm `~/.claude/skills/klient-skill-touchpoint1/SKILL.md` exists, then restart. |

## Support

Contact [support@klient.com](mailto:support@klient.com). Use is governed by the LICENSE.txt in the download.
