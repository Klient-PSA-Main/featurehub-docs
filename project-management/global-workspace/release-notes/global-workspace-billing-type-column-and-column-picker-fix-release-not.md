---
title: "Global Workspace - Billing Type Column and Column Picker Fix - Release Notes - 51.13.1"
type: "Release Notes"
feature: "Global Workspace"
category: "Project Management"
published: "2026-10-20"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000clVl0AI"
keywords: "global workspace, billing type, column picker, assignment view, task scheduled hours, fix, 51.13.1"
---

# Global Workspace - Billing Type Column and Column Picker Fix - Release Notes - 51.13.1

> Before, on the Global Workspace the Billing Type and Task Scheduled Hours columns were blank, a column picked from Other Project Columns vanished on refresh, and the Assignment view headers showed five extra fields. Now,

*Release Notes · [Global Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000clVl0AI)*

---

Release 51.13.1 — Fix

# Global Workspace: Billing Type Column and Column Picker Fix

Before, on the Global Workspace the Billing Type and Task Scheduled Hours columns were blank, a column picked from Other Project Columns vanished on refresh, and the Assignment view headers showed five extra fields. Now, all four work as they did before 51.12.

#### 🚨 Upgrade Considerations 🚨

- **Admin action:** the Assignment view headers go back to Resource, Role and Bill Rate, so to keep any of the Cost Rate, Project Hours, Start Date, End Date and Status headers 51.12 added, add them to the AssignmentUI_Fields field set on Project Assignment.

*Release 51.13.1*
