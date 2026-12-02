---
title: "Klient Utilities - Recalculate Estimated vs Actuals from Task Assignments - Release Notes - 51.7"
type: "Release Notes"
feature: "Klient Utilities"
category: "Project Management"
published: "2026-06-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ABGjKAO"
keywords: "klient utilities, recalculate, task assignment, logged cost, formula, batch, admin tool, project rollup, estimated vs actuals, billable, cost rate, bill rate, data integrity, resync, 51.7"
---

# Klient Utilities - Recalculate Estimated vs Actuals from Task Assignments - Release Notes - 51.7

> Release 51.7 introduces a new Klient Utilities action that recalculates Task Assignment, Task, and Project derived fields, plus an updated Logged Cost formula that now reflects total logged hours.

*Release Notes · [Klient Utilities](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000ABGjKAO)*

---

Release 51.7 — New

# Klient Utilities

New utility action for administrators to resync calculated fields on Task Assignments, Tasks, and Project Assignments — and an updated Logged Cost formula.

#### What's New

A new action on the Klient Utilities page lets administrators rebuild calculated field values on Task Assignments, Tasks, and Project Assignments in a single batch. The action runs across all projects or scopes to a single project, and only touches derived fields so user-entered data stays intact. This release also updates the Logged Cost formula to reflect all logged hours, billable and non-billable.

### Why run this utility?

Task Assignment, Task, and Project Assignment numbers are **derived** from the underlying assignments (hours, rates, roles, billable flags). Normally they recalculate automatically as you edit. But after **bulk changes** they can drift out of sync — the records were updated in a way that bypassed the usual recalculation, so the roll-ups no longer match reality.

Run this utility when cost, revenue, hours, or budget figures look wrong after any of:

- **Data imports / Data Loader updates** to Task Assignments, Tasks, or rates.
- **Bulk schedule edits** (e.g. mass-changing scheduled hours in the Resource Planner).
- **Rate or role changes** — new Assignment Rates, rate cards, or resource role changes.
- **Resource/role swaps** on projects, which can leave a Task Assignment pointing at the wrong Project Assignment.

The utility re-derives every value from the current assignments, so estimated cost/revenue, budgets, and hour roll-ups become accurate again — without you having to open and re-save each record.

### What gets recalculated

Only the following **calculated/derived** fields are rebuilt:

**Task Assignment**

- `Hour__c`
- `Billable__c`
- `Bill_Rate__c`
- `Cost_Rate__c`
- `Role__c`
- `Logged_Cost__c`

**Task**

- `Budgeted_Cost_Task__c`
- `Expected_Revenue__c`

**Project Assignment**

- `Estimated_Hours__c`
- `Estimated_Cost_at_Completion__c`
- `Estimated_Revenue_At_Completion__c`
- `Est_vs_Sch_Hours__c`
- `Estimated_Hours_To_Complete__c`
- `Act_VS_Est_Budget__c`
- `Act_VS_Est_Hours__c`
- `Task_Scheduled_Hours__c`
- `Milestone_Amounts__c`
- `Milestone_Cost_Amount__c`
- `Total_Cost_Amount__c`
- `Logged_Revenue__c`
- `Logged_Cost__c`
- `Remaining_Scheduled_Revenue__c`
- `Remaining_Scheduled_Cost__c`
- `Scheduled_Cost_at_Completion__c`
- `Scheduled_Revenue_at_Completion__c`
- `Scheduled_Revenue_Variance__c`
- `Scheduled_Cost_Variance__c`
- `Expected_Revenue__c`
- `Task_Budgeted_Cost__c`
- `Project_Budget__c`
- `Open_Tasks__c`
- `Completed_Tasks__c`
- `EAC_Hours_Tasks_Complete__c`

Only these derived values are refreshed — user-entered and lifecycle data (statuses, dates, estimates you typed in, names, ownership) is preserved, and the action is **safe to re-run** (running it twice produces identical results). It does **not** recalculate timesheet-driven actuals — those belong to the separate Times rollup utility.

### Key Capabilities

- **One-click recalculation** — Rebuild Task Assignment, Task, and Project Assignment calculated field values from a single Utilities page button.
- **All-projects or single-project mode** — Recalculate one project's data, or run a tenant-wide rebuild across every project.
- **Safe to re-run** — Only calculated fields refresh; authored data is preserved.
- **Updated Logged Cost formula** — Logged Cost now reflects total logged hours (billable plus non-billable), giving a complete view of effort cost.

#### Access

From the App Launcher, open **Klient → Utilities**. Find the **"Recalculate Estimated vs Actuals from Task Assignments to Project"** row and click **Run now**. Leave the project picker empty to run across every project, or select a project to scope the recalculation.

#### 🚨 Upgrade Considerations 🚨

- The **Logged Cost** formula now uses **total logged hours** instead of billable-only hours. Existing records will reflect updated Logged Cost values immediately after upgrade — values will increase wherever non-billable hours were previously logged. Communicate this change to stakeholders who track Logged Cost in dashboards or reports.
- The Recalculate action requires the **Klient Admin** permission set and runs as an Apex batch job. Review **Setup → Apex Jobs** to confirm completion before relying on the refreshed values.

*Release 51.7 — June 22, 2026*
