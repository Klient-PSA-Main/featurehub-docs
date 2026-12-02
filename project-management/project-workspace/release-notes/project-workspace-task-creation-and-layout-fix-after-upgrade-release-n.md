---
title: "Project Workspace — Task Creation & Layout Fix After Upgrade — Release Notes — 51.6.2"
type: "Release Notes"
feature: "Project Workspace"
category: "Project Management"
published: "2026-09-29"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N3000000ABILKA4"
keywords: "cannot create a task after upgrade, workspace columns broken, create new task line not working, task name column too wide, missing columns in workspace, column toggles have no effect, 51.6.2 regression fix, upgrading to 51.6 broke the workspace, task indicators wbs id column, org without custom columns"
---

# Project Workspace — Task Creation & Layout Fix After Upgrade — Release Notes — 51.6.2

> Regression fix for Project Workspace in Klient PSA v51.6.2. An overly broad column guardrail introduced in v51.6 caused task creation failure and broken layouts on orgs without custom project columns. Fix narrows the guardrail's scope while preserving the original column refresh fix.

*Release Notes · [Project Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N3000000ABILKA4)*

---

# Project Workspace — Task Creation & Layout Fix After Upgrade — Release Notes 51.6.2

This article documents a regression fix for the Project Workspace in Klient PSA version 51.6.2 affecting customers who upgraded to v51.6.

## Bug Fix

**Workspace: Task creation and column layout no longer break on orgs without custom project columns**

After upgrading to v51.6, some customers experienced two related issues in the Project Workspace: clicking the "Create a new task" line had no effect, and the column layout appeared broken — many columns were missing, the Task Name column was abnormally wide, and column toggles such as Task Indicators and WBS ID had no effect.

Both symptoms shared the same root cause: a column validation guardrail introduced in v51.6 to fix a separate issue — where column data would not appear without a manual refresh — was too broadly scoped. On orgs without any custom project columns configured, the guardrail triggered incorrectly, corrupting column initialization and preventing task creation from functioning.

The fix narrows the guardrail's scope so it only applies in the cases it was designed for, without affecting orgs that have no custom project columns. Task creation and column layout now work correctly after upgrading to v51.6, while the original column refresh fix remains in place.
