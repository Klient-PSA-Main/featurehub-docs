---
title: "51.7.1 — Release Summary"
type: "Release Summary"
feature: ""
category: ""
published: "2026-08-06"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Aza5KAC"
keywords: "release summary, 51.7.1, what's new, upgrade, cheat sheet, Project Assignments: Delete Permission Enforcement Fix, Resource Planner: Sync Schedule Project Assignment Preservation Fix, Resource Planner: Role View Preset Filters Fix, Project Workspace — Und"
---

# 51.7.1 — Release Summary

> Project Assignments: Delete Permission Enforcement Fix, Resource Planner: Sync Schedule Project Assignment Preservation Fix, Resource Planner: Role View Pres...

*Release Summary · [summaries](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Aza5KAC)*

---

## Klient PSA 51.7.1

Project Assignments: Delete Permission Enforcement Fix, Resource Planner: Sync Schedule Project Assignment Preservation Fix, Resource Planner: Role View Preset Filters Fix — see what's new in Klient PSA 51.7.1.

## What's New

### More new this release

#### [Project Assignments: Delete Permission Enforcement Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=project-assignments-delete-permission-enforcement-fix-release-notes-51-7-1)

Planner screens now enforce the user's Delete permission when deleting Project Assignments, matching standard record page behavior.

#### [Resource Planner: Sync Schedule Project Assignment Preservation Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-planner-sync-schedule-pas-preservation-fix-release-notes-51-7-1)

Klient PSA 51.7.1 fix: Sync Project/Task Schedule no longer deletes Project Assignment Schedules on assignments without Task Assignment Schedules.

#### [Resource Planner: Role View Preset Filters Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-planner-role-view-preset-filters-fix-release-notes-51-7-1)

Resource Planner 51.7.1 fix: preset filters now apply automatically when the planner loads in Group by Role view.

#### [Project Workspace — Undo/Redo for Assignees: Task Owner Restore Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=project-workspace-undo-redo-assignees-task-owner-restore-fix-release-notes-51-7-1)

Project Workspace — Undo/Redo for Assignees: Task Owner Restore Fix

#### [Project Workspace: Task Position Not Maintained on Creation](https://krowsoftware.my.site.com/featurehub/article?urlName=project-workspace-task-position-not-maintained-on-creation-release-notes-51-7-1)

Fixed: New tasks created in the Workspace now appear in the correct position in the task list. Release 51.7.1.

#### [Project Workspace: Non-Updateable Fields No Longer Show Edit Controls](https://krowsoftware.my.site.com/featurehub/article?urlName=project-workspace-non-updateable-fields-inline-editor-fix-release-notes-51-7-1)

Fixed an issue where system fields such as Created Date appeared editable in the Workspace grid, showing an inline editor and Mass Update option that silently discarded changes. Non-updateable columns now correctly display as read-only.

#### [New Project Page: Duplicate Project Assignment Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=new-project-page-duplicate-project-assignment-fix-release-notes-51-7-1)

Fixed: When the resource creating a project is also part of the team assigned to it, the New Project Page no longer creates two Project Assignments for that resource. A single assignment is now created.

#### [Generate Invoice: Invoiced Amount Now Includes Unlinked Invoice Lines](https://krowsoftware.my.site.com/featurehub/article?urlName=generate-invoice-invoiced-amount-unlinked-lines-release-notes-51-7-1)

Invoiced Amount now counts invoice line items not linked to a timesheet split, so project Actual vs Budgeted reflects manual and imported invoices.

## Upgrade Cheat Sheet

| Billing & Financials |  |  |
| --- | --- | --- |
| Status | What's New | Action Needed |
| Done N/A | **🚨 Generate Invoice: Invoiced Amount Now Includes Unlinked Invoice Lines** — Invoiced Amount now counts invoice line items not linked to a timesheet split, so project Actual vs Budgeted reflects manual and imported invoices. | After upgrading, the Invoiced Amount on projects with unlinked invoice line items (manually-created or imported) will recalculate to include those lines, which may change the Actual vs Budgeted figures shown in project metrics.; |
