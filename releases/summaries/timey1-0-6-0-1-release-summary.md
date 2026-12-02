---
title: "TIMEY1 0.6.0.1 — Release Summary"
type: "Release Summary"
feature: ""
category: ""
published: "2026-09-23"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cDCL0A2"
keywords: "release summary, TIMEY1 0.6.0.1, what's new, upgrade, cheat sheet, work management, Agent Instructions, Platform Cache"
---

# TIMEY1 0.6.0.1 — Release Summary

> Create and update project work just by asking, and bound which projects the agent may log to — see what's new in TIMEY1 0.6.0.1.

*Release Summary · [summaries](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cDCL0A2)*

---

## TIMEY1 0.6.0.1

TIMEY1 now creates and updates the projects and tasks it records time against, and you can bound exactly which projects it may suggest and log to.

## What's New

### 🔥 Spotlight

#### [TIMEY1: Work Management and Agent Instructions](https://krowsoftware.my.site.com/featurehub/article?urlName=timey1-work-management-agent-instructions-release-notes-0-3-0)

TIMEY1 no longer only fills timesheets. Ask it to create a project with its first tasks, add a task or subtask, or update any project or task field by its label, custom fields included. Because it can now write to your project data, you can bound what it reaches with rules on the TIMEY1 agent's own resource record: exclude name, exclude status, exclude health and billable only. These rules are enforced in Apex before the agent sees any data. Hours you have already logged are always reported in full, so TIMEY1's totals never disagree with your real timesheet. TIMEY1 also takes today's date and your org's week-start day from the platform at the start of every conversation.

## About this release

TIMEY1 0.6.0 was released on September 10, 2026 and requires Klient PSA 51.11 or above. It gives TIMEY1 write access to your projects and tasks and fixes a long list of issues, from "log my meetings" to calendar drafts that would not save. After upgrading, refresh the agent's topics and allocate Platform Cache. The cheat sheet below lists every step.

## Upgrade Cheat Sheet

| AI Agents |  |  |
| --- | --- | --- |
| Status | What's New | Action Needed |
| Done N/A | **🚨 TIMEY1: Work Management and Agent Instructions** — creates and updates the projects and tasks it logs time against, bounded by Agent Instructions on the TIMEY1 resource record. | Confirm Klient PSA is **51.11 or above** under **Setup → Installed Packages** before upgrading. Remove and re-add all eight topics: Agent Instructions, Auto Draft, Calendar, Log Time, Project Management, Submit Timesheet, Task Management and Timesheet Overview. Then commit a new version and activate it. Agent Instructions, Project Management and Task Management are new in this release, so add them alongside the rest. In **Setup → Platform Cache**, allocate at least 1 MB of org cache to **TimeyCache**. The partition installs at 0 MB and, left unallocated, fails silently: drafts will not confirm. Because TIMEY1 can now write, configure Agent Instructions before rollout if it should reach only part of your portfolio. If you already use Agent Instructions for another agent, wrap each agent's rules in its own keyed block. Otherwise bare rules also restrict TIMEY1. ⚠️ On TIMEY1, *billable only* blocks recording non-billable time through the agent entirely. |
