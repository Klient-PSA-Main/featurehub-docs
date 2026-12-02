---
title: "SKILL Assignment1 - Admin Guide"
type: "Admin Guide"
feature: "SKILL Assignment1"
category: "AI Agents"
published: "2026-10-29"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BEndKAG"
keywords: ""
---

# SKILL Assignment1 - Admin Guide

> Admin guide for Klient SKILL Assignment 1: install the resourcing skill on top of the required MCP Data 1 server 1.2.0, set permissions, and troubleshoot staffing errors.

*Admin Guide · [SKILL Assignment1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BEndKAG)*

---

## Overview

**Klient SKILL Assignment 1** is the resourcing lane of the Klient PSA AI skill set. It is a guided *playbook* that lets an AI assistant staff work in Klient PSA on the user's behalf: create and maintain Project Resources, assign them to projects and tasks, and set, edit, move or swap the weekly planned hours behind those assignments.

The skill **creates and updates records only — it never deletes**. It does not create projects or tasks, and it does not log time (those are SKILL Project 1 and SKILL Time 1). This guide is for administrators rolling the skill out to a team.

## Dependency first — this skill does nothing on its own

SKILL Assignment 1 holds **no credentials and performs no Salesforce operations by itself**. It is a playbook that drives the **Klient MCP Data 1** server. Every read and write the skill describes is executed by that server, as the authenticated Salesforce user.

**Minimum server version: MCP Data 1 1.2.0.** This is a hard requirement. Version 1.2.0 introduced the ability to set a resource's Project Role and to create a Work Schedule through purpose-built tools. On earlier servers those operations are unavailable, and staffing a newly created resource fails. Additionally, before 1.2.0 a task referred to by name was resolved by a loose match with the first result used silently — a write could land on the wrong task.

## Installation

1. Install and connect **Klient MCP Data 1** (version 1.2.0 or later) — follow the [MCP Data1 Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AS9VKAW).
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
2. Check that `~/.claude/skills/klient-skill-assignment1/SKILL.md` exists.
3. Restart Claude Code.

The skill can also be used in other MCP-capable clients by pasting `SKILL.md` into the assistant's instructions; only auto-activation is Claude-specific.

## Permissions — what the user needs in Salesforce

The MCP server runs as the **signed-in Salesforce user**. Sharing rules, field-level security, validation rules and record types all apply exactly as they would in the UI — the skill cannot exceed what that person could do by hand. Grant your resourcing users create and edit rights on:

- `Krow__Project_Resources__c` (Project Resource)
- `Krow__Work_Schedule__c` (Work Schedule)
- `Krow__Project_Assignment__c` and `Krow__Task_Assignment__c`
- `Krow__Project_Assignment_Schedule__c` and `Krow__Task_Assignment_Schedule__c`
- Read on `Krow__Krow_Role__c` (project roles) and `Krow__Holiday_Schedule__c`

No delete permission is needed — the skill never deletes.

## Two prerequisites every resource needs

Klient enforces both. Users will meet them most often on resources the skill has just created, so it is worth understanding what your team will see.

### 1. Project Role

A Project Resource with no `Krow__Project_Role__c` cannot be assigned to anything. Klient returns:

>

*A role is required for each project assignment resource.*
*A Role is required when assigning a resource to a task.*

From MCP Data 1 1.2.0 the skill sets the role when it creates the resource, and can repair an existing resource that lacks one. Roles are records, not free text — make sure the roles your team uses are **active** in `Krow__Krow_Role__c`, or they will not resolve.

### 2. Work Schedule

A Work Schedule is a child of Project Resource holding the person's standard week. Klient needs it whenever it has to build a schedule row. Without one:

>

*Task assignment schedule cannot be created due to the project resource not having a work schedule set up.*

Precisely: assigning to a *project* works without one; a task assignment that carries hours and a date range fails, as does booking hours. Since a real planned task normally has both, treat a Work Schedule as required before any task work.

The skill checks for one and offers to create it, and it will **ask the user what the person's week actually is** rather than defaulting to nine to five — part-time, compressed and four-day weeks are common, and every later booking is shaped from this record. If your org uses a Holiday Schedule, the skill links it.

Most resources created through the Klient UI already have a Work Schedule from onboarding; ones created by the skill do not until it makes one.

## Assignment status is org-specific

Assignments and schedules share one status picklist, and **its values differ between orgs**. The common Klient set is *Pipeline, Soft Booked, Booked, Closed*, but orgs customize it — one live Klient org uses *Booked, Soft Booked, Hold, Closed, Rejected*, with no Pipeline at all.

MCP Data 1 1.2.0 validates every status against your org's real picklist rather than a fixed list, and the skill reads your values before offering choices. If you customize this picklist, no configuration is needed — but be aware that the skill derives a task assignment's status from the task's status, and a mapping that lands on a value your org does not have will be refused. The error is reported rather than silently substituted.

## Safety model

- **No deletes, ever.** Taking someone off work sets the assignment status to Closed; clearing a week sets its hours to zero; a departed employee is deactivated. History is preserved.
- **Preview before write.** The skill shows the week-by-week plan and waits for explicit approval before writing.
- **Formula fields are never written.** Schedule rates, amounts and totals are computed by Klient; the server refuses attempts to set them.
- **Record ownership is never changed.**
- **Duplicate weeks are refused.** Salesforce itself will accept two schedule rows covering the same week, which double-counts the hours; the server's refusal is what prevents it. Users are directed to edit the existing week instead.

## Scope boundary — what to tell your team

The skill reports **planned** hours from schedules and never presents them as logged time. It will report what a person has booked in a window and what their standard week is, but it deliberately **will not rank who is available or recommend who should take work** — genuine availability must subtract approved time off and holiday-calendar hours. That analysis is the STAFFY agent's job inside Klient PSA, and the skill refers users there rather than approximating an answer.

## Troubleshooting

| Symptom | Cause and fix |
| --- | --- |
| "A role is required…" | The resource has no Project Role. Have the user set one, or check that the intended role is active in `Krow__Krow_Role__c`. |
| "…not having a work schedule set up" | The resource has no Work Schedule. The skill can create one — it will ask for the person's standard week. |
| Unrecognised parameter errors | The MCP Data 1 server is older than 1.2.0. Upgrade it. |
| A status value is rejected | The value is not in your org's picklist for that field. Check the picklist; the server validates against the org. |
| "A schedule for that week already exists" | Expected. That week is edited rather than re-created — this is the guard that prevents double-counted hours. |
| Skill does not activate | claude.ai / Claude Desktop: check **Customize → Skills** lists it, and upload it again if not. Claude Code: confirm `~/.claude/skills/klient-skill-assignment1/SKILL.md` exists, then restart. |
| Tools reported unavailable | The MCP Data 1 server is not connected. Verify it is installed and authenticated. |

## Support

Contact [support@klient.com](mailto:support@klient.com). Use is governed by the LICENSE.txt included in the download.
