---
title: "51.9 — Release Summary"
type: "Release Summary"
feature: ""
category: ""
published: "2026-06-24"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AUfxKAG"
keywords: "release summary, 51.9, what's new, upgrade, cheat sheet, Mass Timesheet Operations, Sage Intacct, QuickBooks, Resource Planner, Project Workspace, Timesheet Approval, Proposals, Revenue Recognition"
---

# 51.9 — Release Summary

> What's new in Klient PSA 51.9 and the post-upgrade cheat sheet: mass timesheet operations, inbound Sage Intacct expense sync, and 31 more.

*Release Summary · [summaries](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AUfxKAG)*

---

Release Summary

# Klient PSA 51.9

Two new ways to work faster — mass timesheet operations and inbound Sage Intacct expense sync — plus broad reliability fixes across the Resource Planner, Project Workspace, and billing.

## What's New

### 🔥 Spotlight

#### [Mass Timesheet Operations](https://krowsoftware.my.site.com/featurehub/article?urlName=mass-timesheet-operations-release-notes-51-9)

Bulk-edit, re-task, and clean up a whole team's logged time from a single resource-by-date grid — no more opening timesheets one at a time. Select cells, rows, or columns and edit, move to another task, or delete in one operation, with day, week, and month views and a multi-line Timesheet Split Editor.

#### [Sage Intacct Connector — Inbound Expense Sync](https://krowsoftware.my.site.com/featurehub/article?urlName=sage-intacct-connector-inbound-expense-sync-release-notes-51-9)

The Sage Intacct Connector now syncs inbound: pull approved Sage Intacct Expense Reports into Klient as Expense records, on a schedule or on demand, with a built-in circular-sync guard and failure logging.

## About this release

Klient PSA 51.9 reaches general availability on July 17, 2026 (beta June 29, 2026). It bundles 33 improvements: two headline capabilities — Mass Timesheet Operations and inbound Sage Intacct expense sync — alongside a wave of Resource Planner, Project Workspace, timesheet, and billing reliability fixes. Five changes need a quick post-upgrade check; see the Upgrade Cheat Sheet below.

### More new this release

#### [Resource Planner — Color Coding for Group by Role](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-planner-group-by-role-colors-release-notes-51-9)

The Group by Role view now color-codes role header rows using the same scheduling colors (green/yellow/red) as individual resource rows, across day, week, and month/quarter views.

#### [Resource Planner — Monthly Edits Blocked for Fixed Duration Tasks](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-planner-monthly-edit-fixed-duration-warning-release-notes-51-9)

Editing hours from the monthly view on a Fixed Duration task now shows a clear message and prevents the change, instead of silently saving a value that appeared to be ignored.

#### [Project Workspace — Chunked Task Loading for Large Projects](https://krowsoftware.my.site.com/featurehub/article?urlName=project-workspace-chunked-task-loading-release-notes-51-9)

The Project Workspace now loads projects with thousands of tasks reliably, fetching in sequential 500-task batches above a configurable threshold to prevent heap-limit errors.

#### [Project Workspace — TAS Transfer on Assignee Swap](https://krowsoftware.my.site.com/featurehub/article?urlName=project-workspace-tas-transfer-assignee-swap-fix-release-notes-51-9)

Task Assignment Schedules now transfer correctly when swapping the task owner in the Choose Assignees modal. Contributor swaps warn before deleting TAS, and Undo/Redo works for owner swaps.

#### [Project Transpose — Searchable Project Selector](https://krowsoftware.my.site.com/featurehub/article?urlName=project-transpose-project-search-global-workspace-release-notes-51-9)

The Transpose Project dialog in the Global Workspace now features a type-ahead searchable project selector with a clear button and full keyboard navigation, replacing the static list.

#### [Project Workspace — Safari Display Guidance](https://krowsoftware.my.site.com/featurehub/article?urlName=project-workspace-safari-display-fix-release-notes-51-9)

A blank embedded Workspace in Safari (caused by "Prevent cross-site tracking") now shows clear guidance plus an "Open Workspace in New Tab" button.

#### [Timesheet Approval — Flexible Sorting by Column and Group](https://krowsoftware.my.site.com/featurehub/article?urlName=timesheet-approval-sort-by-project-name-release-notes-51-9)

The Timesheet Approval screen now supports flexible sorting: order entries independently on any field column, by the active group-by label, or by Project Name.

#### [Public Project Workspace — Guest FLS Warning on Preset Fields](https://krowsoftware.my.site.com/featurehub/article?urlName=public-project-workspace-guest-user-fls-warning-release-notes-51-9)

Preset columns restricted by guest field permissions no longer disappear silently. Internal users now see a warning naming the preset fields that aren't visible to guests before sharing.

#### [Revenue Recognition — Currency Column](https://krowsoftware.my.site.com/featurehub/article?urlName=revenue-recognition-currency-display-release-notes-51-9)

The Revenue Recognition page now displays a read-only Currency column for each record, so amounts are no longer assumed to be in US dollars.

#### [Project Analytics — Dynamic Hours % Chart Labels](https://krowsoftware.my.site.com/featurehub/article?urlName=project-analytics-component-dynamic-hours-chart-labels-release-notes-51-9)

The hours percentage ring label now reflects the configured calculation basis (Project Estimated, Task Estimated, or Task Scheduled) automatically, so the label always matches how the percentage is computed.

#### [QuickBooks Integration — Configurable Credit Card Payment](https://krowsoftware.my.site.com/featurehub/article?urlName=quickbooks-accounting-integration-online-credit-card-payment-setting-release-notes-51-9)

Online credit card payment on invoices synced to QuickBooks Online is now controlled by a custom setting, instead of being hardcoded on, so synced invoices follow your org's payment policy.

#### [Proposals — Smarter Lightning Layout & Dynamic Buttons](https://krowsoftware.my.site.com/featurehub/article?urlName=proposals-dynamic-layout-release-notes-51-9)

The Proposal Lightning page now shows context-aware buttons (conditional Import/Refresh, a new Create Contract button when no Service Contract exists) and a cleaner left-sidebar creation layout.

### Also in this release

Resource Management

[Resource Planner — Project Filter Access Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-planner-project-filter-access-fix-release-notes-51-9) [Resource Planner — Empty Project Visibility Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-planner-empty-project-visibility-fix-release-notes-51-9) [Resource Planner — Closed Assignment Filter Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-planner-closed-assignment-filter-fix-release-notes-51-9) [Resource Planner — Expand/Edit After Edit Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-planner-expand-edit-after-edit-fix-release-notes-51-9)

Project Management

[Project Workspace — Assignment UI Column Order Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=project-workspace-assignment-ui-column-order-fix-release-notes-51-9) [Project Workspace — Assignment Grid Hours Entry Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=project-workspace-assignment-grid-hours-entry-fix-release-notes-51-9) [Project Workspace — Task Side Panel Focus Preservation Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=project-workspace-task-side-panel-focus-preservation-fix-release-notes-51-9) [Project Workspace — Task Status Color Mapping Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=project-workspace-task-status-color-mapping-fix-release-notes-51-9) [Project Workspace — Parent Task % Complete Rollup Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=project-workspace-parent-task-percent-complete-rollup-fix-release-notes-51-9)

Time & Expense

[Timesheet Approval — "Today" Button Date Fix (French Locale)](https://krowsoftware.my.site.com/featurehub/article?urlName=timesheet-approval-today-button-date-fix-release-notes-51-9) [Time Rollup — Missed Hours During Batch Run Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=time-rollup-missed-hours-during-batch-run-fix-release-notes-51-9) [My Timesheet — Resource Filter Missing Team Members Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=my-timesheet-resource-filter-missing-team-members-fix-release-notes-51-9) [My Timesheets — Holiday Cross-Month Split Validation Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=my-timesheets-holiday-cross-month-split-validation-fix-release-notes-51-9) [My Timesheets — Approved Split Validation Custom Flow Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=my-timesheets-approved-split-validation-custom-flow-fix-release-notes-51-9)

Customer Collaboration

[Surveys — CSAT Star Rating Mobile Display Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=surveys-csat-star-rating-mobile-display-fix-release-notes-51-9)

Billing & Financials

[Prepayments — Apply Prepayment Error Message Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=prepayments-apply-prepayment-error-message-fix-release-notes-51-9) [Generate Invoices — Prepayment Search Isolation Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=generate-invoices-prepayment-search-isolation-fix-release-notes-51-9) [Vendor Invoice — Cost Rate on Vendor Line Items](https://krowsoftware.my.site.com/featurehub/article?urlName=vendor-invoice-cost-rate-on-vendor-line-items-release-notes-51-9)

## Upgrade Cheat Sheet

## How to use this cheat sheet

Use this **after** completing the upgrade. First follow the upgrade steps in [How to Update Klient to a New Release](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release), then review each row. This cheat sheet lists only the changes that need a post-upgrade action: items marked 🚨 require admin configuration; items marked ⚠️ describe an important behavior change. All other changes in this release apply automatically — see What's New above.

| Project Management |  |  |
| --- | --- | --- |
| Status | What's New | Action Needed |
| Done N/A | **Project Workspace — Chunked Task Loading for Large Projects** — projects over the task threshold load in sequential 500-task batches, fixing load failures on 3,000–6,000+ task projects. | 🚨 New `Krow_Configuration__c` field **Workspace_Task_Load_Threshold__c** (default 1,000). No action needed for most orgs; orgs with very large projects may lower it to trigger chunked loading sooner. |
| Time & Expense |  |  |
| Status | What's New | Action Needed |
| Done N/A | **Mass Timesheet Operations** — bulk-edit, re-task, and delete a whole team's logged time from one resource-by-date grid. | 🚨 Assign the new **Mass Timesheet Operations** permission set to the managers/admins who should access the page (without it, they won't see the tab or be able to run bulk operations), and add the new **Mass Timesheet Operations** tab — available from the App Launcher — to the relevant Lightning app(s). |
| Done N/A | **Timesheets — Holiday Entries for Placeholder & Non-Timesheet Resources** — holiday entries now generate only for active, timesheet-enabled resources. | ⚠️ Existing holiday entries already created for placeholder or non-timesheet resources are **not** removed automatically — review and clean them up manually if needed. |
| Billing & Financials |  |  |
| Status | What's New | Action Needed |
| Done N/A | **QuickBooks Integration — Online Credit Card Payment Setting** — a custom setting now controls whether QuickBooks-synced invoices allow online credit card payment, instead of it being hardcoded on. | 🚨 After upgrading, review the new **QuickBooks Integration Detail** custom setting and set it to match your organization's payment policy. |
| Accounting Connectors |  |  |
| Status | What's New | Action Needed |
| Done N/A | **Sage Intacct Connector — Inbound Expense Sync** — pull approved Sage Intacct Expense Reports into Klient as Expense records, scheduled or on demand. | 🚨 Inbound sync is **OFF by default** — enable the **Get Expense from Intacct** checkbox, add the **Get Expense From Intacct** button to the Expense list view and Klient Utilities page, and configure Expense Type / Project / Resource mappings. |
