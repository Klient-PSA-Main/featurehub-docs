---
title: "Project Analytics Component - Feature Spotlight"
type: "Feature Spotlight"
feature: "Project Analytics Component"
category: "Reports & Analytics"
published: "2026-06-29"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009LoPKAU"
keywords: "Salesforce project analytics, project management dashboard Salesforce, PSA project KPIs, Salesforce project health monitoring, project budget tracking Salesforce PSA, task summary Salesforce project"
---

# Project Analytics Component - Feature Spotlight

> Updated via doc-review-comments — 4 text edits + S1/S2 screenshots injected

*Feature Spotlight · [Project Analytics Component](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009LoPKAU)*

---

Klient Feature Spotlight

# Project Analytics Component: Real-Time Project Health at a Glance

A consolidated KPI dashboard embedded directly on the Salesforce project record page, giving project managers immediate visibility into completion status, hours utilization, budget performance, margin rate, and task progress without navigating away from the project.

Published on March 11, 2026

Project managers working in Salesforce often need to check multiple reports, tabs, or dashboards just to answer basic questions: Are we on budget? How many hours have been logged? What percentage of tasks are complete? This constant context-switching slows decision-making and increases the risk of overlooking early warning signs.

The Project Analytics Component in Klient PSA solves this by consolidating the most critical project metrics into a single, always-visible panel on the project record page. Placed in the subheader region of any Salesforce Lightning record page, it surfaces key performance indicators the moment a user opens a project, no clicks required.

Whether you manage a handful of projects or oversee an entire portfolio, the Project Analytics Component provides the data you need to act quickly and confidently, right where you already work.

## Monitor Project Health Without Leaving the Record

The Project Analytics Component organizes project data into three visual rows, each designed to answer a specific set of questions at a glance.

### Completion, Project Info, and Task Summary

A green progress ring shows the project's overall % Complete, alongside a Project Info panel surfacing the project's current Status, Type, and Billing Type. A Task Summary card to the right shows three counts — Total Tasks, Open Tasks, and Completed — each clickable to open the Task Modal.

### Hours Utilization Tracking

A blue progress ring labeled % Logged To [type] Hour(s) — where the type reflects the project's configured comparison (e.g., Estimated) — shows logged hours against the selected baseline. Next to it, a Project Hours panel breaks the numbers into five values: Estimated, Logged, Scheduled, Billable, and Non-Billable.

### Budget Performance and Margin

An Actual vs. Budgeted progress bar compares invoiced amounts against expected revenue. The bar shades red as soon as actual exceeds budget, with the proportion of red growing with the overage (capped when actual reaches 200% of budget). Adjacent to the bar, a Margin Rate display shows the current margin percentage with a Refresh button to recalculate on demand. For organizations using multi-currency, all financial figures render in the project's configured currency.

## Track Task Completion with the Interactive Task Summary

Added in February 2026, the Task Summary card brings task-level visibility directly into the analytics panel. It displays three counts: Total Tasks, Open Tasks, and Completed Tasks. A "NEW" badge appears for users who have not yet interacted with the feature, automatically dismissing after first use through a coachmark preference system.

### Task Detail Modal

Each task count is clickable. Selecting any count opens a modal window with a sortable datatable showing Task Name (as a clickable URL linking to the task record), Status, Due Date, and Owner. The modal supports filtering by All, Open, or Completed tasks based on which count was clicked.

### Server-Side Sorting and Pagination

The task datatable supports server-side sorting on all four columns, ensuring consistent performance regardless of how many tasks a project contains. Pagination controls appear automatically when the task count exceeds 50, with clear indicators showing the current range (for example, "Showing 1-50 of 127") and Previous/Next navigation buttons. Sorting resets to the first page to maintain data consistency.

## Key Benefits for Project Managers

### Immediate Situational Awareness

Every time a project record loads, the analytics panel populates automatically. There is no need to run a report, open a dashboard, or navigate to a separate page. Project status, hours, budget, margin, and task counts are visible within seconds of opening the record, enabling faster and more informed decisions.

### Early Detection of Budget and Schedule Risk

The automatic red indicator on the Actual vs. Budgeted bar triggers the moment costs exceed the budget threshold. Combined with the hours utilization ring and task completion counts, project managers can identify projects trending toward overruns before they become critical, giving them time to adjust scope, resources, or timelines.

### Configurable Layout for Any Page Design

Administrators can select from three size variants (Small, Medium, or Large) when placing the component on a Lightning record page. Each variant adjusts the grid layout to fit the available space, from a compact sidebar placement to a full-width subheader display. This flexibility means the component integrates cleanly into any existing page design without requiring a page rebuild.

## How Teams Use Project Analytics in Their Workflow

### Before: Checking Project Health Manually

1. Open the project record in Salesforce
2. Navigate to the Reports tab and run a project hours report
3. Open a separate budget tracking report or spreadsheet
4. Query or filter task lists to count open and completed tasks
5. Compile the data mentally or in a document to assess overall project health

### After: Project Analytics Component

1. Open the project record in Salesforce
2. Review the analytics panel in the subheader: completion ring, hours breakdown, budget bar, margin rate, and task summary are all visible immediately
3. Click any task count to drill into the task detail modal for deeper investigation

### What Changes

The Project Analytics Component consolidates five previously separate workflows into a single, always-present panel. Instead of running reports for hours, checking spreadsheets for budget status, and filtering task lists for completion counts, project managers see all of this information the moment they open a project record. The interactive Task Summary modal replaces the need to navigate to a separate task list view, and server-side pagination ensures the experience remains responsive even on projects with hundreds of tasks. The result is a workflow where project health assessment takes seconds rather than minutes, and early warning indicators surface automatically rather than requiring manual investigation.

### Screenshots

![Screenshot of the Project Analytics dashboard showing green completion ring, blue hours ring, project info, and financial metrics](https://klient.com/wp-content/uploads/2026/06/project-analytics-dashboard-progress-rings-kpi-scaled.png) ![Screenshot of Task Summary modal displaying task datatable with Name, Status, Due Date, Owner columns and pagination](https://klient.com/wp-content/uploads/2026/06/task-summary-modal-sortable-task-list-pagination.png)

Project Analytics Component Feature Spotlight — Klient PSA

For questions or support, contact your Salesforce Administrator or visit Klient Support
