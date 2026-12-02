---
title: "51.7 — Release Summary"
type: "Release Summary"
feature: ""
category: ""
published: "2026-06-08"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AI3hKAG"
keywords: "release summary, 51.7, what's new, upgrade, cheat sheet, Jira Time Tracker, My Deadlines, Workspace Resource View, undo redo, Klient Utilities, Snap Workspace"
---

# 51.7 — Release Summary

> Jira multi-role time tracking, a new My Deadlines view, resource-workload histograms, and Workspace undo/redo — see everything new in Klient PSA 51.7.

*Release Summary · [summaries](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AI3hKAG)*

---

## Klient PSA 51.7

Everything new in Klient PSA 51.7, with a post-upgrade cheat sheet for administrators and project teams.

## What's New

### 🔥 Spotlight

#### [Jira Time Tracker — Multiple Project Roles Support](https://krowsoftware.my.site.com/featurehub/article?urlName=jira-time-tracker-multiple-project-roles-release-notes-51-7)

The Jira Time Tracker now supports resources who hold multiple roles on the same project or task. When multi-role mode is enabled, users pick which role to log time against from the Jira app, and the chosen role is stamped on the resulting Time Entry.

## About this release

Klient PSA 51.7 (GA June 26, 2026) ships 27 changes across Resource Management, Project Management, Time & Expense, Billing, Reports & Analytics, Jira, and platform configuration. Beyond the spotlight above, new capabilities include the Workspace Resource View, the My Deadlines tab, and Workspace undo/redo for assignees, alongside a broad set of scheduling and timesheet fixes. The full list is below, followed by an upgrade cheat sheet.

### More new this release

#### [Workspace — Resource View](https://krowsoftware.my.site.com/featurehub/article?urlName=workspace-resource-view-release-notes-51-7)

Two new single-project Workspace Gantt toggles — Group By Role and Resource Workload — reorganize tasks by role/resource and add a histogram comparing allocated hours against each resource's capacity, so you can spot overallocation at a glance.

#### [My Deadlines](https://krowsoftware.my.site.com/featurehub/article?urlName=my-deadlines-release-notes-51-7)

A redesigned, deadline-driven personal task view that replaces My Work — color-coded time buckets via interactive pills, a column picker, named presets, and inline quick-add.

#### [Project Workspace — Undo/Redo for Assignees](https://krowsoftware.my.site.com/featurehub/article?urlName=project-workspace-undo-redo-assignees-release-notes-51-7)

Adding, removing, and replacing task assignees in the Project Workspace is now fully reversible with Ctrl+Z / Ctrl+Y, with guardrails that block removal when hours have already been logged.

#### [Klient Utilities — Recalculate from Task Assignments](https://krowsoftware.my.site.com/featurehub/article?urlName=klient-utilities-recalculate-estimated-vs-actuals-from-task-assignments-release-notes-51-7)

A new administrator action rebuilds calculated fields on Task Assignments, Tasks, and Projects (all-projects or single-project), and the Logged Cost formula now reflects total logged hours.

#### [Project Workspace — Datetime Column Inline Editing](https://krowsoftware.my.site.com/featurehub/article?urlName=project-workspace-datetime-column-inline-editing-release-notes-51-7)

The Gantt grid now supports inline editing of custom datetime columns: double-click a datetime cell to open a picker directly in the grid, integrated with undo/redo (24-hour time input).

### Also in this release

Resource Management

[Resource Planner: Time-Based Scheduling Stale Hours Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-planner-time-based-scheduling-stale-hours-fix-release-notes-51-7) [Resource Planner: Delete Scheduled Hours Rounding Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-planner-delete-scheduled-hours-rounding-fix-release-notes) [Resource Planner: Add Project Assignment Crash Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-planner-add-project-assignment-crash-fix-release-notes) [Resource Planner: Hide Holiday/PTO Toggle & Row Height Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-planner-hide-holiday-pto-toggle-and-row-height-fix-release-notes) [Holiday Schedule Cleanup for Inactive Resources](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-management-holiday-schedule-cleanup-release-notes-51-7)

Project Management

[Project Workspace: Point in Time Milestone Default Change](https://krowsoftware.my.site.com/featurehub/article?urlName=project-workspace-point-in-time-milestone-default-release-notes-51-7) [Teams: Inactive Resources Skipped When Assigning a Team](https://krowsoftware.my.site.com/featurehub/article?urlName=teams-inactive-resource-filter-fix-release-notes-51-7) [New Project Page: Task Skills Clone from Templates](https://krowsoftware.my.site.com/featurehub/article?urlName=new-project-page-skills-clone-from-templates-release-notes-51-7) [My Deadlines: Bug Fixes & Custom Column Fieldset](https://krowsoftware.my.site.com/featurehub/article?urlName=my-deadlines-bug-fixes-and-dynamic-column-fieldset-release-notes-51-7)

Time & Expense

[My Timesheets: Timesheet Project Change Lock](https://krowsoftware.my.site.com/featurehub/article?urlName=my-timesheets-timesheet-project-change-lock-release-notes-51-7) [My Timesheet: Task Selector Scroll Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=my-timesheet-task-selector-scroll-fix-release-notes) [My Timesheet: PAS Total Column Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=my-timesheet-pas-total-column-fix-release-notes) [My Timesheet: Save With No Changes Stuck Loading Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=my-timesheet-save-no-changes-stuck-loading-fix-release-notes) [TaskAssignmentScheduleService: UNABLE_TO_LOCK_ROW Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=taskassignmentscheduleservice-unable-to-lock-row-exception-fix-release-notes-51-7) [Timesheet Split: Inactive Resource Holiday Schedule Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=timesheet-split-inactive-resource-holiday-schedule-fix-release-notes-51-7)

Billing & Financials

[Prepayments: 100% Prepayment Acceptance Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=prepayments-100-percent-prepayment-acceptance-fix-release-notes-51-7) [Generate Invoice: Account/Invoice Picklist Match Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=generate-invoice-account-picklist-match-release-notes-51-7)

Reports & Analytics

[Snap Workspace: Generate Snaps for Large Record Volumes](https://krowsoftware.my.site.com/featurehub/article?urlName=snap-workspace-generate-snaps-large-record-volumes-release-notes-51-7) [Snap Workspace: Date Picker Offset Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=snap-workspace-date-picker-offset-fix-release-notes-51-7) [KPI Component: No Currency PSG Data Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=kpi-component-no-currency-psg-data-fix-release-notes-51-7)

Klient PSA Basics

[Klient Configuration: Deprecate Legacy Project Settings](https://krowsoftware.my.site.com/featurehub/article?urlName=klient-configuration-deprecate-legacy-project-settings-release-notes-51-7)

## Upgrade Cheat Sheet

## How to use this cheat sheet

Use this **after** completing the upgrade. First follow the upgrade steps in [How to Update Klient to a New Release](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release), then review each row. This cheat sheet lists only the changes that need a post-upgrade action: items marked 🚨 require admin configuration; items marked ⚠️ describe an important behavior change. All other changes in this release apply automatically — see What's New above.

| Project Management |  |  |
| --- | --- | --- |
| Status | What's New | Action Needed |
| Done N/A | **🚨 My Deadlines** — deadline-driven personal task view replacing My Work, with color-coded time buckets, column picker, presets, and inline quick-add. | Optionally add Task fields to the My Deadline Columns fieldset to expose extra columns for all users. |
| Done N/A | **🚨 Klient Utilities — Recalculate from Task Assignments** — rebuilds calculated fields on Task Assignments, Tasks, and Projects; Logged Cost now reflects total logged hours. | Requires the Klient Admin permission set; runs as an Apex batch. ⚠️ Logged Cost now reflects total (not billable-only) hours. |
| Done N/A | **⚠️ Project Workspace — Point in Time Milestone Default Change** — the setting now defaults ON for new installs so milestones display as point-in-time markers. | New installs default to ON; existing installations keep their current value. |
| Done N/A | **⚠️ New Project Page — Task Skills Clone from Templates** — skill requirements on template tasks now copy automatically to new project tasks. | Users need Create permission on Task_Skill__c (Krow_Task__c, Skill_Certification__c) for cloned skills to populate. |
| Done N/A | **🚨 My Deadlines — Bug Fixes & Custom Column Fieldset** — four fixes (search count, task display, due colors, stale counts) plus a fieldset for admin-defined Task columns. | Optionally add Task fields to the My Deadline Columns fieldset for custom columns. |
| Time & Expense |  |  |
| Status | What's New | Action Needed |
| Done N/A | **⚠️ My Timesheets — Timesheet Project Change Lock** — changing the Project on a saved Timesheet is now blocked to prevent orphaned details and corrupted rollups. | Project can no longer be changed on a saved Timesheet; re-enter time to move it. |
| Jira |  |  |
| Status | What's New | Action Needed |
| Done N/A | **🔥 Jira Time Tracker — Multiple Project Roles** — users can choose which role to log time against, and the role is stamped on the Time Entry. | Enable Multiple Project Roles in Klient Timesheet Configuration, update the Jira app to read response.data, and grant read access to the Role fields. |
| Klient PSA Basics |  |  |
| Status | What's New | Action Needed |
| Done N/A | **🚨 Klient Configuration — Deprecate Legacy Project Settings** — two legacy custom-setting fields tied to the retired My Project page are now relabeled "Deprecated"; no logic changed. | Do not enable the deprecated Disable New Project Creation or Disable Project Template Creation fields. |
