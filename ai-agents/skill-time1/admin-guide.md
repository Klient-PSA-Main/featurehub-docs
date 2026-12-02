---
title: "SKILL Time1 - Admin Guide"
type: "Admin Guide"
feature: "SKILL Time1"
category: "AI Agents"
published: "2026-10-20"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AZkTKAW"
keywords: "timey admin setup, roll out to a team, deploy the time skill, install mcp data server, permissions for time tracking, troubleshoot skill does nothing, administrator configuration, tools unavailable fix"
---

# SKILL Time1 - Admin Guide

> Admin guide for Klient SKILL Time1: install the time-tracking skill on top of the required MCP Data 1 server, set permissions, and troubleshoot.

*Admin Guide · [SKILL Time1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AZkTKAW)*

---

## Overview

**Klient SKILL Time1** is the time-tracking lane of the Klient PSA AI skill set (the "TIMEY" counterpart, rebuilt as a skill). It is a guided *playbook* that lets Claude log and review time in Klient PSA on the user's behalf: log time entries against a task for any day (with a day comment), correct an existing entry, auto-draft a week from the user's planned PSA schedule, and review timesheets — week status, multi-period history, utilization, work context, and missing weeks.

Critically, the skill **adds and updates time only — it never deletes**. It does not create projects or tasks, and it does not assign resources or set schedules (those are other lanes). This guide is for administrators who are rolling the skill out to a team.

## Dependency first — this skill does nothing on its own

SKILL Time1 holds **no credentials and performs no Salesforce operations by itself**. It is a playbook that drives the **Klient MCP Data 1** server. Every read and write the skill performs is actually a tool call against that server.

**Install and connect Klient MCP Data 1 first.** If that server is not installed and connected, the skill will activate but every action will report its tools as unavailable — the symptom users describe as "the skill does nothing." There is nothing to fix in the skill itself in that case; the fix is always to install and connect MCP Data 1.

- The skill is a set of instructions you add to Claude — not a running service.
- MCP Data 1 is the running server that authenticates to Salesforce and executes the work.
- MCP Data 1 signs each person in to Salesforce under their own login: a one-time browser sign-in on a local install, or the Claude or Copilot connector on a hosted install. See the [MCP Data1 - Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AS9VKAW).

## How it runs — identity & permissions

Because the skill works entirely through MCP Data 1, and MCP Data 1 runs under each person's own Salesforce login, **all actions run as the signed-in Salesforce user** and are constrained by that user's own profile, permission sets, and sharing. There is no separate service account and no elevated access.

The required permissions are simply **whatever MCP Data 1 needs for time tracking** — the same access a user would need to log and review their own time in Klient PSA:

- Read/Create/Edit on the Klient time objects (`Krow__Timesheet__c`, `Krow__Timesheet_Detail__c`, and the per-day `Krow__Timesheet_Split__c`).
- Read on the project/task and schedule objects the skill resolves and drafts against (projects, tasks, and the assignment-schedule objects that hold planned hours).
- Standard Klient PSA user access — if a user can log and review their own time in the Klient UI, they have what the skill needs.

**Cross-user visibility follows org sharing.** A user can only review another person's time if Salesforce sharing already grants it; the skill never bypasses sharing. No new permission set is introduced by the skill — grant access through your existing Klient permission model (or the standard Klient Admin / time-tracking permission sets).

## Safe by design — add and update only

Administrators should know the skill's built-in guardrails before rollout:

- **Never deletes.** There is no delete capability and no delete tool. To remove time, a user must do it in the Klient UI.
- **Add vs. update is explicit.** "Log time" always creates a new entry (Klient allows multiple entries on the same task/day); "correct" overwrites one existing entry by its Id. The skill asks when intent is ambiguous.
- **Approval before every write.** The skill shows exactly what it will write — task, day, hours, comment, billable — and waits for the user's explicit go-ahead before any write, including every row of an auto-drafted week.
- **Never fabricates hours.** Auto-Draft proposes only what the PSA schedule actually contains; reviews report only what queries return. An empty result is reported as "nothing found," never invented.
- **Respects locked weeks.** The server refuses to edit a Submitted or Approved timesheet — an approver must reopen it first. The skill relays this plainly rather than working around it.
- **Cannot submit or approve.** MCP Data 1 has no submit/approval tool, so the skill cannot submit timesheets; it points the user to the Klient UI.

## Installation

### Prerequisites

1. **Install and connect Klient MCP Data 1 first** (see the [MCP Data1 - Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AS9VKAW)). Confirm it is connected to the correct org before proceeding — the skill is inert without it.
2. Claude (claude.ai, Claude Desktop or Claude Code) gives the best experience: the skill auto-activates.

### Steps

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
2. Check that `~/.claude/skills/klient-skill-time1/SKILL.md` exists.
3. Restart Claude Code.

### Other MCP clients

In clients that don't auto-load skills (Cursor, Copilot, …), the skill is still usable: add its `SKILL.md` to the assistant's context/rules and it will follow the same playbook through MCP Data 1. The knowledge works anywhere; only the auto-activation is Claude-specific.

## Verify the install

- Ask Claude: *"What Klient skills do I have?"* — the time lane should appear in the list.
- Ask: *"Log 4 hours on my task in Klient"* — the time lane should activate, resolve the task, and ask you to confirm before writing.
- If the skill activates but reports its tools as unavailable, MCP Data 1 is not installed/connected — fix that first.

## Troubleshooting

| Symptom | Cause | Resolution |
| --- | --- | --- |
| **"The skill does nothing"** / tools report as unavailable | Klient MCP Data 1 is not installed or not connected. | Install and connect MCP Data 1 (see the MCP Data1 Admin Guide), then retry. The skill is inert without it. |
| The skill doesn't auto-activate | Skill not uploaded (claude.ai, Claude Desktop) or not unzipped into the skills folder (Claude Code), or Claude Code not restarted. | claude.ai / Claude Desktop: check **Customize → Skills** lists it, and upload it again if not. Claude Code: confirm `~/.claude/skills/klient-skill-time1/SKILL.md` exists, then restart. In non-Claude clients, add `SKILL.md` to the assistant's context. |
| "Task not found" when logging | Ambiguous or wrong task name; user lacks access to the project/task. | Scope the task by project, or confirm the user can see the task in Klient. Sharing applies. |
| Edit refused — week is Submitted/Approved | The timesheet is locked; the server refuses edits. | An approver must reopen the week in Klient before the entry can be changed. This is expected, safe behavior. |
| Can't see another person's time | Salesforce sharing doesn't grant visibility to that user's records. | Grant sharing through your standard Klient permission model; the skill never bypasses sharing. |
| "Submit my timesheet" doesn't work | MCP Data 1 has no submit/approval tool. | Submit in the Klient UI. The skill can show what's still in Draft first. |
| A "fix" created a second entry | "Log/add" always creates a new entry; only "correct" overwrites an existing one. | Use correction wording ("fix/change my entry"); the skill updates the existing entry by its Id instead of adding another. |

## Support

Support: [support@klient.com](mailto:support@klient.com). Use is governed by the accompanying LICENSE.
