---
title: "SKILL Migration1 - Quick Start Guide"
type: "Quick Start Guide"
feature: "SKILL Migration1"
category: "AI Agents"
published: "2026-11-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dk4b0AA"
keywords: "data migration, PSA data migration, Salesforce data migration, migrate to Klient PSA, Certinia migration, Smartsheet migration, timesheet migration, Klient migration template, Claude Code"
---

# SKILL Migration1 - Quick Start Guide

> Start a migration into Klient PSA in Claude Code, see the migration map, decide what comes over, check the sandbox pilot and go live.

*Quick Start Guide · [SKILL Migration1](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dk4b0AA)*

---

Quick Start Guide

# SKILL Migration1

Move your projects, plans, people and timesheets into Klient PSA with a guided migration in Claude Code. This guide takes you from your first request to go-live.

### In This Guide

- [1. Getting Started](#getting-started)
- [2. Basic Usage](#basic-usage)
- [3. Key Features](#key-features)
- [4. Quick Reference](#quick-reference)
- [5. Troubleshooting](#troubleshooting)

---

## 1. Getting Started

### Before You Start

Your administrator sets up SKILL Migration1 once, following the [SKILL Migration1 Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dk1N0AQ). You need:

- Claude Code on your computer, with SKILL Migration1 added.
- The Salesforce CLI logged in to your Klient PSA sandbox and production.
- Access to the data you are leaving: an export, an API token, or the Klient migration template filled in.

### Start a Migration

1. Open **Claude Code** in a terminal or in VS Code.
2. Type what you want, for example: *"Migrate our Smartsheet projects and Harvest timesheets into Klient"*.
3. Answer the first questions: who is running the migration, your customer name, and a short code for this migration (for example `SS`).
4. Claude checks your tools, creates a private workspace folder on your computer and lists the nine stages of the migration.

You can stop at any time. In a new session, say *"continue the migration"* and Claude picks up where you left off.

## 2. Basic Usage

### See the Migration Map

1. Ask *"Show me the migration from Smartsheet"*, using the name of your tool.
2. Claude draws a one-page map: your tool's columns on the left, the Klient PSA fields they land in on the right.
3. Click a column to see where it goes and how its values are handled.
4. Check the list of columns that stay behind, with the reason for each.

![Migration map with the Task Status column selected, showing its line to the Klient PSA task Status field and how values are mapped](https://klient.com/wp-content/uploads/2026/11/klient-skill-migration1-migration-map-column-detail-task-status.png)

Columns marked with a question mark are not yet confirmed on a real account. They become exact once your data is extracted.

### Decide What Comes Over

1. Choose a scope:

  - **Open work only**: plans and assignments of active projects. History starts at go-live.
  - **Open work plus a history window**: for example 12 to 24 months of time and expenses. The usual choice.
  - **Everything**: when contracts, audits or revenue recognition need it.

2. Confirm how each value maps, for example: *"Complete (312 tasks) becomes Completed"*.
3. Confirm each person. Email matches are automatic. For everyone else, choose **create**, **placeholder** (for people who left) or **skip**.
4. Review the counts Claude shows you, including every row that is dropped and why.

### Check the Pilot in Your Sandbox

1. Pick one to three real projects: a simple one, one with a deep plan, one with a lot of time.
2. Claude runs the checks and loads them into your sandbox.
3. Open those projects in Klient PSA and check them as a project manager, a team member and finance.
4. Tell Claude what is wrong. Fixes are made in the source or the mapping, and the load runs again in place.
5. When the pilot is right, say so. Claude records your sign-off.

### Rehearse, Then Go Live

1. Claude runs the whole migration in the sandbox and times it. You get the real duration of the cutover.
2. Agree a cutover date and a freeze of the old tool with your team.
3. On the day, give your go-ahead. Claude loads production, reconciles the totals and walks you through a sample.
4. Sign off. The old tool stays read-only for the period you agreed.

## 3. Key Features

#### Sandbox First

Production is loaded only after the sandbox pilot, the full rehearsal and your go-ahead are recorded.

#### No Duplicates

Every record keeps a key back to its source. Running a load again updates the same records.

#### Totals That Match

Every load ends with a reconciliation of counts, hours and amounts, project by project.

#### A Way Back

A rollback removes exactly what the migration created and keeps what your team added.

## 4. Quick Reference

| Action | Say to Claude |
| --- | --- |
| Start a migration | *"Migrate our [tool] data into Klient"* |
| Import the Klient template | *"Import this Excel into Klient"* |
| See the migration map | *"Show me the migration from [tool]"* |
| Pick up where you left off | *"Continue the migration"* |
| Undo a load | *"Roll back the migration in the sandbox"* |

## 5. Troubleshooting

### Common Issues

#### Issue: The build stops before anything loads

**Cause:** A value or a person has no decision yet, or a new value appeared in the source.

**Solution:**

1. Ask Claude which decisions are missing.
2. Answer them, then ask Claude to build again.

#### Issue: The load stopped partway

**Cause:** The org reached the reserve of its daily API allowance, or the session was interrupted.

**Solution:**

1. Say *"continue the migration"*. Claude resumes the load and skips everything that already succeeded.

#### Issue: A project appears twice in production

**Cause:** Your team created the project by hand during onboarding, and the source holds it too.

**Solution:**

1. The checks flag these before the load. For each, choose: skip it from the source, or load it and retire the hand-made one.
