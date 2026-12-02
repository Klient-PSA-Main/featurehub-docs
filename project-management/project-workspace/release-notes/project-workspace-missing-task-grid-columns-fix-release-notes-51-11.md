---
title: "Project Workspace - Missing Task Grid Columns Fix - Release Notes - 51.11"
type: "Release Notes"
feature: "Project Workspace"
category: "Project Management"
published: "2026-09-08"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000FjXtKAK"
keywords: "project workspace, task grid, grid columns, field set, percent hours spent, billable hours logged from subtasks, task detail, Salesforce"
---

# Project Workspace - Missing Task Grid Columns Fix - Release Notes - 51.11

> Percent Hours Spent and Billable Hours Logged from Subtasks are now available as task grid columns and on task detail.

*Release Notes · [Project Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000FjXtKAK)*

---

Release 51.11 — Fix

# Project Workspace: Missing Task Grid Columns Fix

**Fixed:** The "Percent Hours Spent" and "Billable Hours Logged from Subtasks" task fields are now included in the task grid columns and task detail, so they can be displayed in the project grid and on the task detail view.

#### 🚨 Upgrade Considerations 🚨

- **Two fields were added to two Task field sets:** `Krow__Percent_Hours_Spent__c` (Percent Hours Spent) and `Krow__Billable_Hours_Logged_from_Subtasks__c` (Billable Hours Logged from Subtasks).
- **Field sets affected:** *Grid Columns* and *Task Detail* on the Task object. Location: Setup → Object Manager → Task → Field Sets.
- **Action:** If your org has customized either field set, confirm both fields are present after upgrading and add them manually if they are not. Adding a field to the field set makes it available as a column — each user still chooses which columns to display in their own grid view.

*Release 51.11 — August 20, 2026*
