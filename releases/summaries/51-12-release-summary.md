---
title: "51.12 — Release Summary"
type: "Release Summary"
feature: ""
category: ""
published: "2026-10-24"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cq8r0AA"
keywords: "release summary, 51.12, Klient PSA, what's new, upgrade, cheat sheet, Workspace — Resource View, Resource Planner, Resource Request, Resource Utilization, Project Workspace, Global Workspace, Project Import, My Deadlines, New Project Page, Project Creation, Task Side Panel, Project Forecast, Project Closure, My Timesheets, Expenses, Mass Timesheet Operations, Timesheet Approval, Generate Invoice, Snap Workspace, Project Analytics Component, Quickbooks Accounting Integration, Klient Tabs, Surveys"
---

# 51.12 — Release Summary

> Resource Planner draft mode, one-click Project Closure, PDF receipts on invoices and Group by Billable timesheets — see what's new in Klient PSA 51.12.

*Release Summary · [summaries](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cq8r0AA)*

---

## Klient PSA 51.12

Try out a staffing scenario before you commit it, close projects cleanly, and see PDF receipts on your invoices.

## What's New

### 🔥 Spotlight

#### [Resource Planner: Draft Mode](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-planner-draft-mode-release-notes-51-12)

Draft mode lets you try out a staffing scenario on the Resource Planner and see its effect on utilization and availability before anything is saved. Keep the changes with one click, or exit and nothing reaches your records.

#### [Project Closure: Close a Project and Clean Up Its Forecast](https://krowsoftware.my.site.com/featurehub/article?urlName=project-closure-release-notes-51-12)

New in 51.12: a Close Project action that archives a project, locks time entry, and clears its remaining assignments and future scheduled hours out of the Resource Planner forecast in one controlled operation.

## About this release

51.12 brings 23 new or improved capabilities and 22 fixes across resource planning, project delivery, timesheets, invoicing and the QuickBooks integration. It reaches customers in the 51.12.2 general release of 9 October 2026.

18 changes are worth checking after upgrading: some need an admin step, others change behaviour your users will notice. See the cheat sheet below.

### More new this release

#### [Resource Planner: Filter by Project Field](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-planner-filter-by-project-field-release-notes-51-12)

In the Global Resource Planner, you can now filter projects by any Project lookup field you can read, not just Account(s) and Project Owner.

#### [Resource Utilization: Pre-Built Reports Now Filter to Monthly](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-utilization-monthly-filter-on-pre-built-reports-release-notes-51-12)

Before, the 14 pre-built Resource Utilization reports added monthly and weekly records together, inflating hours and utilization. Now they filter to Utilization Type = Monthly.

#### [Resource Planner: Task Details Below Each Task Name](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-planner-fields-below-task-name-release-notes-51-12)

Each task in the Global Resource Planner now shows a line of details under its name — Start Date, Due Date, Status, Priority, Estimated Hours and Scheduled Hours by default — so you no longer have to open or hover over a task to check them. Admins choose which fields appear.

#### [Project Workspace: Today Shortcut for Date Pickers](https://krowsoftware.my.site.com/featurehub/article?urlName=project-workspace-today-shortcut-date-pickers-release-notes-51-12)

The Start and Due Date pickers in the Workspace grid and in the Mass Update dialog now have a Today button, so you can set a date to today in one click instead of paging through the calendar.

#### [Project Workspace: Chatter Indicator in Task Indicators](https://krowsoftware.my.site.com/featurehub/article?urlName=project-workspace-chatter-indicator-task-indicators-release-notes-51-12)

The Task Indicators column in the Workspace grid now shows a Chatter icon on every task that has a Chatter post or comment, so you can spot discussions without opening each task.

#### [Workspace: Faster, More Reliable Loading for Large Projects](https://krowsoftware.my.site.com/featurehub/article?urlName=global-workspace-faster-loading-large-projects-release-notes-51-12)

Large projects now always load in batches, in both the Project Workspace and the Global Workspace. If a batch is too large, the Workspace retries it with a smaller one instead of failing to load the project.

#### [Project Import: Launch from Workspace](https://krowsoftware.my.site.com/featurehub/article?urlName=project-import-launch-from-workspace-release-notes-51-12)

You can now open the Project Import Wizard from the Workspace, without going to the project record page first.

#### [Project Workspace: Predecessors Column](https://krowsoftware.my.site.com/featurehub/article?urlName=project-workspace-predecessors-column-release-notes-51-12)

The Predecessors column is now listed in the Project Workspace column chooser, and you can edit a task's predecessors right in the cell, with autocomplete and validation.

#### [My Deadlines: PTO and Holidays on the Calendar](https://krowsoftware.my.site.com/featurehub/article?urlName=my-deadlines-pto-holidays-calendar-release-notes-51-12)

Calendar View now shows approved time off and company holidays next to your task due dates, so you can see when a deadline falls on a day someone is away. It shows whoever you are viewing, including your whole team.

#### [New Project Page: Multi-select picklists now use checkbox groups](https://krowsoftware.my.site.com/featurehub/article?urlName=new-project-page-multi-select-checkbox-groups-release-notes-51-12)

Multi-select picklist fields your org added to the New Project form now show as a group of checkboxes instead of a multi-select list, and a required one now blocks the save when it is left empty.

#### [Task Side Panel: Faster Panel Load](https://krowsoftware.my.site.com/featurehub/article?urlName=task-side-panel-faster-panel-load-release-notes-51-12)

The Task Side Panel now loads only the tab you are looking at, so it opens faster in Kanban, the Project and Global Workspace, the Resource Planner and My Deadlines.

#### [My Timesheets: Only Allow Time On Booked Assignments](https://krowsoftware.my.site.com/featurehub/article?urlName=my-timesheets-only-allow-time-on-booked-assignments-release-notes-51-12)

You can now stop time being logged against tentative staffing. With Only Allow Time On Booked Assignments on, a Task Assignment accepts time only while its Status is Booked; any other status closes it, and moving it back to Booked opens it again.

#### [My Timesheets: Group by Billable](https://krowsoftware.my.site.com/featurehub/article?urlName=my-timesheets-group-by-billable-release-notes-51-12)

Group Rows gains a third toggle, Group by Billable, so your week splits into Billable and Non-Billable sections with their own daily and weekly subtotals — the same split you could only see behind the Logged Hours info icon, now in the grid itself.

#### [Expenses: Description on Expense Lines](https://krowsoftware.my.site.com/featurehub/article?urlName=expenses-description-on-expense-lines-release-notes-51-12)

Expense lines now have a Description field, up to 500 characters, on the Add Expense Line form, in the CSV import and in the Expense REST API.

#### [Mass Timesheet Operations: Parent Task and Project Order in the Task List](https://krowsoftware.my.site.com/featurehub/article?urlName=mass-timesheet-operations-parent-task-and-project-order-release-notes-51-12)

Before, tasks with the same name looked identical in the Mass Timesheet Operations task list. Now each task shows its parent task on a second line, so you can tell them apart.

#### [Generate Invoice: PDF Expense Receipts on the Invoice PDF](https://krowsoftware.my.site.com/featurehub/article?urlName=generate-invoice-pdf-expense-receipts-release-notes-51-12)

Before, only image receipts appeared on the invoice PDF. Now receipts saved as PDF files appear too, page by page, so your customer sees the whole receipt without a separate document tool.

#### [Generate Invoice: Organization Filter](https://krowsoftware.my.site.com/featurehub/article?urlName=generate-invoice-organization-filter-release-notes-51-12)

Before, the Generate Invoice search bar filtered only by Region and Practice, so every legal entity worked from one mixed batch. Now you can also filter by Organization and see only the projects your entity bills.

#### [Snap Workspace: Save and Share Your View](https://krowsoftware.my.site.com/featurehub/article?urlName=snap-workspace-presets-release-notes-51-12)

Rebuilding the same Snap Workspace view every week, the same chart, date range, filters and KPI settings, takes several clicks each time. You can now save that arrangement as a named preset and bring it back in one click.

#### [Snap Workspace: See a Project Snap Dashboard on the Project Page](https://krowsoftware.my.site.com/featurehub/article?urlName=snap-workspace-project-snap-workspace-on-the-project-record-page-release-notes-51-12)

Before, seeing a project's Snap chart meant leaving the project and searching the full Snap Workspace. Now your admin can add a view-only Snap Workspace to the Project record page that shows only that project's Snaps.

#### [Quickbooks Accounting Integration: Expense Line Grouping](https://krowsoftware.my.site.com/featurehub/article?urlName=quickbooks-accounting-integration-expense-line-grouping-release-notes-51-12)

Before, QuickBooks Online received one line per expense item, however the invoice was set up. Now it follows the Accounting Expense Items Grouping field on the invoice, with two QuickBooks-only options: Project and Type.

#### [Surveys: Drag and Drop Question Reordering](https://krowsoftware.my.site.com/featurehub/article?urlName=surveys-question-drag-and-drop-reordering-release-notes-51-12)

You can now reorder survey questions by dragging them in the question list on the Configure Survey tab, instead of editing the sequence number on each question record by hand.

### In this release

Resource Management

[Workspace — Resource View: Weekly Allocation Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=workspace-resource-view-weekly-allocation-fix-release-notes-51-12) [Resource Request: Search Resources Planner Hang Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-request-search-resources-planner-hang-fix-release-notes-51-12) [Resource Planner: Fixed Duration Scheduling Fixes](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-planner-fixed-duration-scheduling-fixes-release-notes-51-12) [Resource Planner: PTO and Holiday Totals Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-planner-pto-holiday-totals-day-hour-views-release-notes-51-12)

Project Management

[Project Workspace: Linked Task Drag Lag Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=project-workspace-linked-task-drag-lag-fix-release-notes-51-12) [Project Creation: Currency Values Entered With Separators Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=project-creation-currency-values-entered-with-separators-release-notes-51-12) [Task Side Panel: Chatter Tab Attachments](https://krowsoftware.my.site.com/featurehub/article?urlName=task-side-panel-chatter-tab-attachments-fix-release-notes-51-12) [Project Forecast: Hour-Based Revenue on Non-Time & Expense Projects](https://krowsoftware.my.site.com/featurehub/article?urlName=project-forecast-hour-based-revenue-non-time-expense-projects-fix-release-notes-51-12) [My Deadlines: Clickable Project Name Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=my-deadlines-clickable-project-name-restored-release-notes-51-12)

Time & Expense

[My Timesheets: Editing Holiday Dates With Approved Timesheets](https://krowsoftware.my.site.com/featurehub/article?urlName=my-timesheets-editing-holiday-dates-approved-timesheets-fix-release-notes-51-12) [My Timesheets: Resubmitting Rejected Time Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=my-timesheets-resubmitting-rejected-time-from-view-rejected-times-release-notes-51-12) [Timesheet Approval: Re-submitted Time Approval Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=timesheet-approval-re-submitted-time-re-enters-approval-process-release-notes-51-12)

Billing & Financials

[Generate Invoice: Invoice Lock Rule Status Change Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=generate-invoice-invoice-total-roll-up-write-fix-release-notes-51-12) [Generate Invoice: Double-Billing Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=generate-invoice-double-billing-prevention-on-invoice-generation-release-notes-51-12) [Generate Invoice: Empty Large Invoices Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=generate-invoice-large-invoices-generating-empty-release-notes-51-12)

Reports & Analytics

[Project Analytics: Margin Rate Field-Level Security Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=project-analytics-component-margin-rate-field-level-security-fix-release-notes-51-12)

Accounting Connectors

[Quickbooks Accounting Integration: Payment Sync Record Limit](https://krowsoftware.my.site.com/featurehub/article?urlName=quickbooks-accounting-integration-payment-sync-record-limit-fix-release-notes-51-12) [Quickbooks Accounting Integration: Large Invoice Posting](https://krowsoftware.my.site.com/featurehub/article?urlName=quickbooks-accounting-integration-large-invoice-posting-fix-release-notes-51-12) [Quickbooks Accounting Integration: Resource and Role Line Grouping](https://krowsoftware.my.site.com/featurehub/article?urlName=quickbooks-accounting-integration-resource-role-grouping-fix-release-notes-51-12) [Quickbooks Accounting Integration: Bulk Invoice Posting Batch Limit](https://krowsoftware.my.site.com/featurehub/article?urlName=quickbooks-accounting-integration-bulk-invoice-posting-batch-limit-fix-release-notes-51-12) [Quickbooks Accounting Integration: Per-Invoice Sync Error Attribution](https://krowsoftware.my.site.com/featurehub/article?urlName=quickbooks-accounting-integration-per-invoice-sync-error-attribution-fix-release-notes-51-12)

Klient PSA Basics

[Klient Tabs: Tab Name Fix](https://krowsoftware.my.site.com/featurehub/article?urlName=klient-tabs-tab-names-show-the-feature-name-release-notes-51-12)

## Upgrade Cheat Sheet

| Resource Management |  |  |
| --- | --- | --- |
| Status | What's New | Action Needed |
| Done N/A | **🚨 Resource Utilization: Pre-Built Reports Now Filter to Monthly** — The 14 pre-built Resource Utilization reports now filter to Utilization Type = Monthly, so weekly records no longer inflate hours and utilization. | Upgrades don't change reports you already have: add the filter Utilization Type equals Monthly to each of the 14 reports (listed in the [release note](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-utilization-monthly-filter-on-pre-built-reports-release-notes-51-12)). New installs get it automatically. |
| Project Management |  |  |
| Status | What's New | Action Needed |
| Done N/A | **⚠ Workspace: Faster, More Reliable Loading for Large Projects** — Large projects now always load in batches in the Project and Global Workspace, and a batch that is too large is retried smaller instead of failing. | No action. The Workspace Task Load Threshold setting in Krow Configuration no longer has any effect. |
| Done N/A | **🚨 Task Side Panel: Chatter Tab Attachments** — Attachments on the Task Side Panel Chatter tab now preview, open and attach correctly. | Only if you grant class access through your own permission sets: add the KlientChatterFeedController Apex class to them, or Select a file from Salesforce won't work on the Chatter tab. |
| Done N/A | **⚠ Project Forecast: Hour-Based Revenue on Non-Time & Expense Projects** — Forecast Revenue no longer adds hour-based revenue on Fixed Fee, Installment and Immediate projects, where hours can't be invoiced. | No action. Forecast Revenue drops on existing Fixed Fee, Installment and Immediate projects the next time the forecast runs, so reports comparing periods will show a step change. |
| Done N/A | **🚨 Project Closure: Close a Project and Clean Up Its Forecast** — A Close Project action archives a project, locks time entry, and clears its remaining assignments and future scheduled hours from the forecast in one step. | If your org uses a customized Klient Project layout, add the Close Project action (Setup → Object Manager → Klient Project → Page Layouts → Mobile & Lightning Actions). Grant the Klient All Apex Classes and VF pages permission set to the users who close projects. |
| Time & Expense |  |  |
| Status | What's New | Action Needed |
| Done N/A | **🚨 My Timesheets: Only Allow Time On Booked Assignments** — A new setting stops time being logged against tentative staffing: a Task Assignment accepts time only while its Status is Booked. | To use it, turn on Only Allow Time On Booked Assignments in Setup → Custom Settings → Klient Timesheet Configuration (off by default). Once on, assignments already in a non-Booked status close the next time their Status changes. |
| Done N/A | **⚠ My Timesheets: Group by Billable** — Group Rows gains Group by Billable, splitting the week into Billable and Non-Billable sections with their own subtotals. | No action. With grouping on, the grouped column now comes first in the grid. |
| Done N/A | **⚠ Timesheet Approval: Re-submitted Time Approval Fix** — With approval by splits on, re-submitted rejected time now goes back to the approver as Submitted. | No action. Re-submitted no longer appears in the Mass Timesheet Approval dropdowns; search for Submitted, which also returns older Re-submitted records. |
| Billing & Financials |  |  |
| Status | What's New | Action Needed |
| Done N/A | **🚨 Generate Invoice: PDF Expense Receipts on the Invoice PDF** — Receipts saved as PDF files now appear on the invoice PDF, page by page. | To show PDF receipts attached before this release, convert them with the Expense Receipt Backfill component; tick Also include already-invoiced expense lines (last 12 months) to include recently invoiced ones. |
| Done N/A | **🚨 Generate Invoice: Double-Billing Fix** — Invoice generation no longer bills the same hours twice: an invoice whose time entries can't be confirmed gets no lines and is flagged Error. | Add the new Generate Missing Line Items action to your Invoice page layout (upgrades don't change existing layouts). If you use custom permission sets, also give them the GenerateMissingLineItemsController Apex class. |
| Reports & Analytics |  |  |
| Status | What's New | Action Needed |
| Done N/A | **🚨 Snap Workspace: See a Project Snap Dashboard on the Project Page** — Admins can add a view-only Snap Workspace to the Project record page that shows only that project's Snaps. | To show it, open the Project record page in Lightning App Builder, add a tab, drag the Snap Workspace (snapWorkspace) component onto it, then save and activate. |
| Accounting Connectors |  |  |
| Status | What's New | Action Needed |
| Done N/A | **🚨 Quickbooks Accounting Integration: Expense Line Grouping** — QuickBooks Online invoices now follow the invoice's Accounting Expense Items Grouping, with two QuickBooks-only options: Project and Type. | If you don't post invoices to QuickBooks Online, deactivate the Project and Type values, because only QuickBooks uses them (Setup → Object Manager → Invoice → Fields & Relationships → Accounting Expense Items Grouping → Values). |
| Done N/A | **🚨 Quickbooks Accounting Integration: Payment Sync Record Limit** — The scheduled payment sync now imports every payment changed since the last run, not just the first 100. | Payments skipped by earlier runs aren't recovered automatically: set the last sync date on the QuickBooks integration record back to before the missed payments and run the payment sync again. Payments already in Klient are updated, not duplicated. |
| Done N/A | **⚠ Quickbooks Accounting Integration: Large Invoice Posting** — Large invoices now post to QuickBooks, and an invoice that can't be posted shows the reason in its Sync Message. | No action. Invoices that used to look synced may now show a Sync Message saying what to correct. |
| Done N/A | **⚠ Quickbooks Accounting Integration: Resource and Role Line Grouping** — Invoice lines grouped by resource or role now show who worked, for how many hours, and at what rate. | No action. Re-posted invoices change shape on the invoice your client reads: descriptions read "Resource, Role" (or "Task: Resource, Role"), and a group billed at more than one rate shows a blended rate. |
| Done N/A | **🚨 Quickbooks Accounting Integration: Bulk Invoice Posting Batch Limit** — Posting more than 30 invoices at once now goes through in batches of 30 instead of being rejected. | Invoices that never reached QuickBooks aren't retried automatically, so sync them again. |
| Done N/A | **🚨 Quickbooks Accounting Integration: Per-Invoice Sync Error Attribution** — Each batch-post error now appears in the Sync Message of the invoice that caused it. | Failed invoices aren't retried automatically: correct the reported error and sync each one again. More invoices may show a Sync Message after the first post. |
| Klient PSA Basics |  |  |
| Status | What's New | Action Needed |
| Done N/A | **🚨 Klient Tabs: Tab Name Fix** — Klient tabs and buttons now show the feature name, such as Global Workspace, instead of an internal name or "Loading...". | Only if your org grants page access through its own custom permission sets: add the PrintExpensesTab and PrintVendorPaymentTab pages to them, or Print Expenses and Vendor Payment Preview PDF show an insufficient privileges error. |
