---
title: "51.11 — Release Summary"
type: "Release Summary"
feature: ""
category: ""
published: "2026-10-31"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B1SEKA0"
keywords: "release summary, 51.11, what's new, upgrade, cheat sheet, global kanban, project workspace, mass timesheet operations, resource planner, timesheets"
---

# 51.11 — Release Summary

> Hide Kanban columns, copy/paste assignees and checklists, and editable billable flags on mass timesheets — see what's new in Klient PSA 51.11.

*Release Summary · [summaries](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B1SEKA0)*

---

## Klient PSA 51.11

Kanban column control, richer copy/paste, and editable billable flags on mass timesheet operations.

## What's New

### 🔥 Spotlight

#### [Global Kanban - Hide Specific Columns](https://krowsoftware.my.site.com/featurehub/article?urlName=global-kanban-hide-specific-columns-release-notes-51-11)

Hide specific Kanban board columns and restore them anytime; hidden columns are excluded from search, counts, and drag-and-drop.

#### [💡 Project Workspace - Copy/Paste Includes Assignees & Checklists](https://krowsoftware.my.site.com/featurehub/article?urlName=project-workspace-copy-paste-includes-assignees-checklists-release-notes-51-11)

Copy/pasting a task in Workspace now carries over its team assignees and checklist too, not just the task name.

#### [Mass Timesheet Operations - Editable Billable Flag](https://krowsoftware.my.site.com/featurehub/article?urlName=mass-timesheet-operations-editable-billable-flag-release-notes-51-11)

Administrators can now correct the Billable flag on selected timesheet entries in the Split Editor, including already-approved time, without rejecting and re-approving.

#### [💡 Resource Planner - Multiple Resource Schedules](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-planner-flexible-work-schedule-release-notes-51-11)

A resource keeps one Work Schedule, and can now have any number of dated **Resource Schedules** that replace it for specific periods — with capacity, availability, utilization, scheduling, timesheets and time off all resolving the correct hours per calendar date.

## About this release

Klient PSA 51.11 delivers 59 changes across resource planning, timesheets, Kanban boards, project workspace and billing. Twenty-six of them need a look before or after you upgrade — the checklist below lists each one with the exact action required. Everything else applies automatically.

### More new this release

#### [Resource Planner - Start and End Time in Time-Based Scheduling](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-planner-start-end-time-time-based-scheduling-release-notes-51-11)

The Time Based Scheduling tab of the Resource Planner New Schedule modal now offers Start Time and End Time pickers, and applies those times to every day the schedule covers.

#### [Resource Planner - Exclude Time Off from Allocation Totals](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-planner-exclude-time-off-allocation-totals-release-notes-51-11)

A new Exclude Time Off from Totals toggle keeps Time Off and Holiday hours out of a resource's allocation totals in the Planned and Scheduled views, while the Time Off blocks stay visible on the grid.

#### [Resource Planner - Time Off & Holiday Warning on Multi-Day Assignments](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-planner-timeoff-holiday-warning-multi-day-assignments-release-notes-51-11)

The Time Off and Holiday scheduling warning now covers multi-day task assignments, warning when any working day in the span is fully blocked by leave or a holiday.

#### [Project & Task Schedule Sync - Reliable Project Assignment Schedule Update](https://krowsoftware.my.site.com/featurehub/article?urlName=project-task-schedule-sync-reliable-pas-update-release-notes-51-11)

Adding new Task Assignment Schedules now reliably updates Project Assignment Schedules when schedule sync is enabled.

#### [Resource Planner - Fields Below Resource Name](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-planner-fields-below-resource-name-release-notes-51-11)

Admins choose which Project Resource fields appear beneath each resource's name and in the resource row tooltip on the Resource Planner, using a field set.

#### [Resource Planner - Partial-Day PTO Start and End Time](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-planner-partial-day-pto-start-and-end-time-release-notes-51-11)

Time Off requests can now specify a Start Time and End Time for partial days, and the Resource Planner hourly Day view renders that time off across only those hours instead of the whole day.

#### [New Project Page - Template Files Copied to New Projects](https://krowsoftware.my.site.com/featurehub/article?urlName=new-project-page-template-files-copied-to-new-projects-release-notes-51-11)

Files attached to a project template are now copied onto every project created from that template, as independent copies that do not duplicate on re-clone.

#### [Klient Utilities - Recalculate Hours Scope Warning](https://krowsoftware.my.site.com/featurehub/article?urlName=klient-utilities-recalculate-hours-scope-warning-release-notes-51-11)

Recalculate Hours now asks you to confirm, explaining it may reprocess every project flagged for time rollup and record you as last modifier.

#### [My Deadlines - Canceled Tasks Excluded from Active Views](https://krowsoftware.my.site.com/featurehub/article?urlName=my-deadlines-canceled-tasks-excluded-active-views-release-notes-51-11)

Canceled tasks are now excluded from the My Work filter, the due-date sections, the All count, and the Calendar View in My Deadlines.

#### [My Deadlines - Manager View](https://krowsoftware.my.site.com/featurehub/article?urlName=my-deadlines-manager-view-release-notes-51-11)

Team membership follows your existing Klient teams, and direct reports come from the standard Manager field on the User record (active users only).

#### [💡 Global Kanban — Assignee Filter](https://krowsoftware.my.site.com/featurehub/article?urlName=global-kanban-assignee-filter-release-notes-51-11)

The Kanban board now has an Assignees filter — select one or more people to show only the tasks they own or are assigned to, on both the Global and Project Kanban.

#### [💡 Project Kanban - Filtered Parent Task Picker When Creating Tasks](https://krowsoftware.my.site.com/featurehub/article?urlName=project-kanban-filtered-parent-task-picker-release-notes-51-11)

Creating a task from the Project Kanban board now offers a Parent Task picker scoped to the current project's WBS.

#### [Time Rollup - Nightly Reconciliation Job](https://krowsoftware.my.site.com/featurehub/article?urlName=time-rollup-nightly-reconciliation-job-release-notes-51-11)

An optional nightly job re-checks time rollups on projects and tasks, catching any the live update and the 15-minute scheduler missed. Enable it from Klient Utilities.

#### [My Timesheets Calendar - Full Task List in Add to Timesheet](https://krowsoftware.my.site.com/featurehub/article?urlName=my-timesheets-calendar-full-task-list-add-to-timesheet-release-notes-51-11)

The Task and Milestone pickers in the Add to Timesheet window now show the full eligible list for the selected project as soon as you click into them, with no search term required.

#### [Mass Timesheet Operations - Interface Refinements](https://krowsoftware.my.site.com/featurehub/article?urlName=mass-timesheet-operations-interface-refinements-release-notes-51-11)

The Split Editor Notes column can now be narrowed below its content width, and the Mass Timesheet Operations tab now ships in the Klient PSA and Klient Lightning apps.

#### [My Timesheets - Empty Timesheet Cleanup on Project Change](https://krowsoftware.my.site.com/featurehub/article?urlName=my-timesheets-empty-timesheet-cleanup-project-change-release-notes-51-11)

Changing the project or task on a timesheet row no longer leaves an empty zero-hour weekly timesheet behind.

#### [💡 Timesheet Approval - Task Column on Mass Approval Screen](https://krowsoftware.my.site.com/featurehub/article?urlName=timesheet-approval-task-name-mass-approval-release-notes-51-11)

The Timesheet Mass Approval screen now has a sortable Task column showing the task name(s) for each entry, in both views.

#### [My Timesheets - Group Rows by Project](https://krowsoftware.my.site.com/featurehub/article?urlName=my-timesheets-group-rows-by-project-release-notes-51-11)

Each group shows its own header with per-day and weekly subtotals — even a group with a single row.

#### [Mobile Timesheet — Whole Week Entry](https://krowsoftware.my.site.com/featurehub/article?urlName=mobile-timesheet-whole-week-entry-release-notes-51-11)

New on the mobile timesheet: create a time entry for all seven days of the week at once — pick a task, fill a Mon–Sun grid with a live week total, and save the whole week in one action.

#### [Timesheet Approval - Scheduled Hours on Mass Approval (By Split)](https://krowsoftware.my.site.com/featurehub/article?urlName=timesheet-approval-scheduled-hours-mass-approval-release-notes-51-11)

The split-level Mass Timesheet Approval screen now shows each split's scheduled hours next to its actual hours.

#### [Generate Invoice - Skip Time Entry Invoice Lines](https://krowsoftware.my.site.com/featurehub/article?urlName=generate-invoice-skip-time-entry-invoice-lines-release-notes-51-11)

A new Billing Type option lets you stop invoice generation from adding the information-only time entry lines to invoices on Fixed Fee and other non-Time & Expense projects.

#### [Project Financials - Scheduled Cost on Non-Billable Tasks](https://krowsoftware.my.site.com/featurehub/article?urlName=project-financials-scheduled-cost-non-billable-tasks-release-notes-51-11)

Non-billable tasks now report Scheduled Cost based on the resource cost rate, while Scheduled Revenue correctly stays at zero. A recalculation is required.

#### [Generate Invoice - Auto-Selected Organization for Single-Organization Companies](https://krowsoftware.my.site.com/featurehub/article?urlName=generate-invoice-auto-selected-organization-single-org-release-notes-51-11)

When only one organization is available, the Generate Invoice page selects it automatically and disables the Organization picklist so it cannot be changed.

#### [Jira Time Tracker - Pre-Selection Skip Reasons](https://krowsoftware.my.site.com/featurehub/article?urlName=jira-time-tracker-preselection-skip-reasons-release-notes-51-11)

When a Jira issue's default Klient project or task can't be used, the Log Time form now names the record and explains why instead of silently skipping it.

#### [Klient PSA Platform - Today Shortcut on Date Pickers](https://krowsoftware.my.site.com/featurehub/article?urlName=klient-psa-platform-today-shortcut-date-pickers-release-notes-51-11)

Klient PSA date pickers now include a Today shortcut that selects the current date, and today's date is highlighted in the calendar.

#### [Klient PSA - REST API Version Update for Continued Reliability](https://krowsoftware.my.site.com/featurehub/article?urlName=klient-psa-rest-api-version-update-release-notes-51-11)

Klient's internal REST calls now use a current Salesforce API version so record-type field lists keep working on supported API versions.

### In this release

Resource Management

[Project Assignments - Role Change Recalculation Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=project-assignments-role-change-recalculation-fix-release-notes-51-11) [Resource Planner - Single-Day Custom Time Hours Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-planner-single-day-custom-time-hours-fix-release-notes-51-11) [Resource Planner - Assignment Schedule Deletion Sync Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-planner-assignment-schedule-deletion-sync-release-notes-51-11) [Resource Utilization - Full Scheduler Job Fix for Large Orgs](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-utilization-full-scheduler-job-fix-large-orgs-release-notes-51-11) [Resource Planner - Assignment Hours Schedule Sync Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-planner-assignment-hours-schedule-sync-fix-release-notes-51-11) [Resource Planner - Expand/Collapse Icon State Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-planner-expand-collapse-icon-state-fix-release-notes-51-11)

Project Management

[Project Workspace - Missing Task Grid Columns Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=project-workspace-missing-task-grid-columns-release-notes-51-11) [Project Workspace — "Show Community Users" Filter Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=project-workspace-show-community-users-filter-fix-release-notes-51-11) [Project Workspace - Zero-Duration Milestone Predecessor Lag Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=project-workspace-zero-duration-milestone-predecessor-lag-fix-release-notes-51-11) [Project Workspace - Mass Actions Grid Multi-Select Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=project-workspace-mass-actions-grid-multiselect-fix-release-notes-51-11) [Project Workspace - Editable Workspace RTA Field Editor Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=project-workspace-editable-workspace-rta-field-editor-fix-release-notes-51-11) [Project Workspace - Ctrl+Delete Duplicate Confirmation Popup Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=project-workspace-ctrl-delete-duplicate-confirmation-popup-fix-release-notes-51-11) [My Deadlines - Clock Icon Opens Task Side Panel on the Time Tab Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=my-deadlines-clock-icon-opens-time-tab-fix-release-notes-51-11)

Time & Expense

[Missing Timesheets - Holiday Week Detection Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=missing-timesheets-holiday-week-detection-release-notes-51-11) [My Timesheet - Comments Mode Task Required Setting Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=my-timesheet-comments-mode-task-required-setting-fix-release-notes-51-11) [Quick Time Entry Component - Account Filter on Project List Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=quick-time-entry-component-account-filter-project-list-fix-release-notes-51-11) [My Timesheets - Editing Approved Time Off and Holiday Dates Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=my-timesheets-editing-approved-time-off-holiday-dates-fix-release-notes-51-11) [My Timesheets - Re-submit Rejected Times with Hide Weekends Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=my-timesheets-resubmit-rejected-times-hide-weekends-fix-release-notes-51-11) [Time Off - Sharing Failure with Inactive or Portal Managers Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=time-off-sharing-inactive-portal-manager-fix-release-notes-51-11) [Mass Timesheet Operations - Moving Time to Unassigned Projects Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=mass-timesheet-operations-moving-time-unassigned-projects-fix-release-notes-51-11)

Billing & Financials

[Apply Prepayment - Field Label Typo Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=apply-prepayment-field-label-typo-release-notes-51-11) [Prepayments - Multi-Currency Prepayment Creation Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=prepayments-multi-currency-prepayment-creation-fix-release-notes-51-11) [Generate Invoice - Project Currency on Multi-Currency Invoices Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=generate-invoice-project-currency-multi-currency-invoices-fix-release-notes-51-11)

Reports & Analytics

[Project Status Report - Task Columns Field Set Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=project-status-report-task-columns-field-set-release-notes-51-11)

Accounting Connectors

[Quickbooks Accounting Integration - Expense Report Project Link on Bill Sync Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=quickbooks-accounting-integration-expense-report-project-link-fix-release-notes-51-11) [Quickbooks Accounting Integration - Multi-Project Bill Split on Sync Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=quickbooks-accounting-integration-multi-project-bill-split-fix-release-notes-51-11) [Quickbooks Accounting Integration - Item-Based Expense Line Import Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=quickbooks-accounting-integration-item-based-expense-line-import-fix-release-notes-51-11)

Customer Collaboration

[Surveys - Survey Scheduler Start Date Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=surveys-survey-scheduler-start-date-fix-release-notes-51-11)

Klient PSA Basics

[Share Task With Manager - Manager Update Fix for High-Volume Task Owners](https://krowsoftware.my.site.com/featurehub/article?urlName=share-task-with-manager-manager-update-fix-release-notes-51-11)

## Upgrade Cheat Sheet

| Resource Management |  |  |
| --- | --- | --- |
| Status | What's New | Action Needed |
| Done N/A | **🚨 Resource Planner - Fields Below Resource Name** — Admins choose which Project Resource fields appear beneath each resource's name and in the resource row tooltip on the Resource Planner, using a field set. | None. To change the fields shown, edit the Resource Planner - Fields Below Resource Name field set (Resource_Planner_Fields_Below_Res_Name) on Project Resource (Krow__Project_Resources__c). It ships with Project Role, Region, Practice, Location and Organization. |
| Done N/A | **🚨 Resource Planner - Partial-Day PTO Start and End Time** — Time Off requests can now specify a Start Time and End Time for partial days, and the Resource Planner hourly Day view renders that time off across only those hours instead of the whole day. | If you want these new fields, add them to your existing layouts and grant permissions if needed. |
| Done N/A | **🚨 Resource Planner - Time Off & Holiday Warning on Multi-Day Assignments** — The Time Off and Holiday scheduling warning now covers multi-day task assignments, warning when any working day in the span is fully blocked by leave or a holiday. | To get this warning, uncheck Warn on Over-Scheduling (Krow__Warn_On_Over_Scheduling__c) in the Klient User Configuration custom setting (Setup > Custom Settings). While it is checked, the over-scheduling message shows instead. |
| Done N/A | **⚠ Resource Planner - Assignment Schedule Deletion Sync Fix** — Deleting a Task Assignment Schedule in the Resource Planner now also removes the related Project Assignment Schedule. | None |
| Done N/A | **⚠ Project Assignments - Role Change Recalculation Fix** — A resource role change now recalculates only that resource's timesheet entries, so role changes complete reliably on large projects. | None |
| Done N/A | **⚠ Project & Task Schedule Sync - Reliable Project Assignment Schedule Update** — Adding new Task Assignment Schedules now reliably updates Project Assignment Schedules when schedule sync is enabled. | None |
| Done N/A | **⚠ Resource Planner - Single-Day Custom Time Hours Fix** — Fixed: When creating a single-day schedule from the Resource Plan, the custom Start and End Times are now used to calculate scheduled hours if Total Hours is left blank — so entering 9:00 AM to 1:00 PM books 4 hours instead of defaulting to a full effort-based day. | None |
| Project Management |  |  |
| Status | What's New | Action Needed |
| Done N/A | **⚠ New Project Page - Template Files Copied to New Projects** — Files attached to a project template are now copied onto every project created from that template, as independent copies that do not duplicate on re-clone. | Review your existing templates for Files and make sure you are ok they will be cloned. |
| Done N/A | **⚠ Klient Utilities - Recalculate Hours Scope Warning** — Recalculate Hours now asks you to confirm, explaining it may reprocess every project flagged for time rollup and record you as last modifier. | None |
| Done N/A | **🚨 My Deadlines - Manager View** — Team membership follows your existing Klient teams, and direct reports come from the standard Manager field on the User record (active users only). | Manager View is off by default . Upgrading changes nothing for existing users and no action is required — the view picker only appears once an administrator enables it, and only for users who have direct reports. To turn it on, set Enable My Deadline Manager View in Setup > Custom Settings > Klient User Configuration . |
| Done N/A | **🚨 Project Workspace - Missing Task Grid Columns Fix** — Percent Hours Spent and Billable Hours Logged from Subtasks are now available as task grid columns and on task detail. | Add these fields to the Grid Columns and Task Detail field sets on Task so your users can see them: Krow__Percent_Hours_Spent__c (Percent Hours Spent) and Krow__Billable_Hours_Logged_from_Subtasks__c (Billable Hours Logged from Subtasks). Location: Setup → Object Manager → Task → Field Sets. |
| Time & Expense |  |  |
| Status | What's New | Action Needed |
| Done N/A | **🚨 Mass Timesheet Operations - Editable Billable Flag** — Administrators can now correct the Billable flag on selected timesheet entries in the Split Editor, including already-approved time, without rejecting and re-approving. | Optional: to show each row's current Billable value, add Billable (Krow__Billable__c) to the MassTimeSheetSplitFieldSet field set on Timesheet Split (Krow__Timesheet_Split__c). |
| Done N/A | **🚨 Mass Timesheet Operations - Interface Refinements** — The Split Editor Notes column can now be narrowed below its content width, and the Mass Timesheet Operations tab now ships in the Klient PSA and Klient Lightning apps. | Assign the Klient Mass Timesheet Operations permission set (Mass_Timesheet_Approvals) to give users the tab. |
| Done N/A | **⚠ Mass Timesheet Operations - Moving Time to Unassigned Projects Fix** — Moving timesheet entries to a project or task the resource is not assigned to no longer fails with a system limit error; the missing assignments are now created in a separate step first. | None |
| Done N/A | **🚨 Time Off - Sharing Failure with Inactive or Portal Managers Fix** — Creating a Time Off record no longer fails when the resource's manager is inactive or is a portal user; sharing that cannot be granted is now skipped instead of blocking the save. | None |
| Done N/A | **🚨 Time Rollup - Nightly Reconciliation Job** — An optional nightly job re-checks time rollups on projects and tasks, catching any the live update and the 15-minute scheduler missed. Enable it from Klient Utilities. | The nightly job is off after upgrading — an administrator has to enable it. Open the Klient Utilities page, go to the Scheduled tab, and click Enable nightly job . The status changes to show the next run time. Enable it if you already use scheduled time rollups. It is a safety net for that setup, so it is worth turning on wherever rollups run on a schedule rather than in live mode. |
| Done N/A | **🚨 My Timesheet - Comments Mode Task Required Setting Fix** — Fixed: Comments Mode on My Timesheet now honors the Task Required timesheet configuration setting, so you can save comments without a task when tasks aren't required. | None |
| Done N/A | **⚠ My Timesheets - Empty Timesheet Cleanup on Project Change** — Changing the project or task on a timesheet row no longer leaves an empty zero-hour weekly timesheet behind. | None |
| Done N/A | **⚠ My Timesheets - Re-submit Rejected Times with Hide Weekends Fix** — Re-submitting a rejected time entry with Hide Weekends active now saves the hours you entered instead of deleting the entry or using an adjacent day. | Review timesheets where Re-submit Rejected Times was used with Hide Weekends and correct any unexpected hours; deleted entries may be recoverable from the Recycle Bin. |
| Billing & Financials |  |  |
| Status | What's New | Action Needed |
| Done N/A | **⚠ Generate Invoice - Project Currency on Multi-Currency Invoices Fix** — Invoices for projects in a different currency are now created in the project currency instead of the organization base currency in multi-currency orgs. | None, unless invoices must stay in the base currency: then uncheck Use Project Currency for Billing (Krow__Use_Project_Currency_for_Billing__c) on the billing Organization (Krow__Organization__c). Invoices created before the upgrade keep their currency. |
| Done N/A | **⚠ Prepayments - Multi-Currency Prepayment Creation Fix** — Creating a prepayment in a multi-currency organization no longer fails silently when the Klient currency value and the Salesforce currency disagree. | Add every currency your team uses to the Klient Currency (Krow__Currency__c) picklist on Project, Invoice, Organization and Prepayment. A missing currency now leaves that field empty instead of blocking the save. |
| Done N/A | **🚨 Project Financials - Scheduled Cost on Non-Billable Tasks** — Non-billable tasks now report Scheduled Cost based on the resource cost rate, while Scheduled Revenue correctly stays at zero. A recalculation is required. | A recalculation is required before existing tasks update. The roll-up fields refresh automatically when the release is installed, but Scheduled Cost on the task and the project is a stored value, so tasks that existed before the upgrade keep displaying 0.00 until they are recalculated. No script is needed — run the Recalculate Estimated vs Actuals from Task Assignments to Project action on the Klient Utilities page. |
| Jira |  |  |
| Status | What's New | Action Needed |
| Done N/A | **🚨 Jira Time Tracker - Pre-Selection Skip Reasons** — When a Jira issue's default Klient project or task can't be used, the Log Time form now names the record and explains why instead of silently skipping it. | Pre-selection and these messages both require the Enable Sync for Jira Time Tracker App setting ( Krow_Configuration__c.Enable_Sync_for_Jira_Time_Tracker_App__c ). When it is off, no default is applied and no message is shown. Messages are supplied by Klient PSA and displayed by the Jira Time Tracker app — they appear only on a Jira app version that renders them. |
| Accounting Connectors |  |  |
| Status | What's New | Action Needed |
| Done N/A | **🚨 Quickbooks Accounting Integration - Item-Based Expense Line Import Fix** — Expenses imported from QuickBooks companies that categorize purchase lines by Item or Product now include their expense lines and amounts. | If your QuickBooks company categorizes purchase lines by Item or Product, set Accounting System Expense Type Id on each Expense Type to the QuickBooks Item ID . The field description and help text have been updated to reflect this. Imported lines whose Item is not mapped to an Expense Type are still created, but their Expense Type is left blank. |
| Done N/A | **⚠ Quickbooks Accounting Integration - Multi-Project Bill Split on Sync Fix** — A QuickBooks bill spanning several projects now creates one expense report per project, instead of a single report with no project. | Re-syncing a bill that was imported before upgrading updates its existing expense report and creates additional reports for the other projects on that bill. The Accounting System Bill Id on those reports changes from the QuickBooks bill ID alone to the bill ID plus the QuickBooks project ID. Update any reports, list views, or integrations that match on this field. |
| Done N/A | **⚠ Quickbooks Accounting Integration - Expense Report Project Link on Bill Sync Fix** — Expense reports created by the QuickBooks bill sync are now linked to their project, so they appear on the project and can route to the Project Owner. | Expense reports created by earlier bill syncs are not updated by this fix. Their Project and Project Owner fields stay blank. Those reports will not appear on their project or route for approval until someone sets the Project field on them. Review expense reports imported from QuickBooks bills before upgrading if any are still waiting for approval. Release 51.11 — August 20, 2026 |
