---
title: "Quick Time Entry Component - Release Notes"
type: "Release Notes"
feature: "Quick Time Entry Component"
category: "Time & Expense"
published: "2026-10-29"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009POzKAM"
keywords: "quick time entry, time tracking, Salesforce PSA, timesheet, timer, project time"
---

# Quick Time Entry Component - Release Notes

> Quick Time Entry Component brings instant time logging to Klient PSA with a built-in timer, flexible hour formats, and access from anywhere in Salesforce.

*Release Notes · [Quick Time Entry Component](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009POzKAM)*

---

Baseline

# Quick Time Entry Component

Log project time instantly from anywhere in Salesforce

#### What's New

Quick Time Entry Component delivers instant time logging across Salesforce with a built-in timer, flexible hour formats, and multiple access points — from the Klient Home page to the Task Side Panel in Project Workspace.

 4 Access Points

 3 Hour Formats

 5 Workflow Sections

## Quick Time Entry Component: Log project time instantly from anywhere in Salesforce

### Instant Time Logging Across Salesforce

**Description:** Quick Time Entry Component brings fast, flexible time logging to every corner of your Salesforce environment. Whether you're on the Klient Home page, working from the Utility Bar, or deep in a project task, you can log time with a built-in timer or manual entry — without leaving your current workflow.

![Klient PSA Quick Time Entry component showing Account, Project, Task, Role, Billable, Hours, Date, Notes and Milestone fields with the built-in timer](https://klient.com/wp-content/uploads/2026/07/quick-time-entry-widget-all-fields.png)

#### Key Capabilities

##### Built-in Timer

Start, pause, and stop a timer that automatically populates your hours — no manual calculation needed.

##### Log Time from Anywhere

Access Quick Time Entry from the Klient Home page, Utility Bar, Global Action, or Task Side Panel.

##### Flexible Hour Formats

Enter time as decimal (1.5), comma decimal (1,5), or clock format (1:30) to match your regional preference.

##### Task Context Tracking

View Scheduled vs Logged hours, review existing entries, and add new time directly from the Task Side Panel in Project Workspace.

![Screenshot of Quick Time Entry timer running with Play/Pause/Stop buttons and HH:MM:SS display](https://klient.com/wp-content/uploads/2026/07/quick-time-entry-timer-running.png)

#### Access

Klient Home page (out of the box) → Utility Bar (Console Apps) → Global Action → Task Record Page → Task Side Panel (from Project Workspace, Kanban, Resource Planner)

#### 🚨 Upgrade Considerations 🚨

- Quick Time Entry creates a separate row on My Timesheets for each Save — users should review entries on My Timesheets before submitting
- The Krow__Timesheet_Detail_Fieldset field set controls custom fields on Quick Time Entry, My Timesheets and the Task Side Panel Time tab

![Screenshot of Task Side Panel Time tab showing time entry list and Scheduled vs Logged summary](https://klient.com/wp-content/uploads/2026/07/quick-time-entry-task-side-panel-time-tab-scaled.png)

## Features by Category

| Time Entry |  |
| --- | --- |
| Feature | Description |
| Quick Time Entry Form | Account, Project, Task, Milestone, Role, Billable, Hours, Date, and Notes fields |
| Built-in Timer | Play/Pause/Stop controls with HH:MM:SS display and cookie persistence |
| Custom Fields via Field Set | Add custom fields using the Krow__Timesheet_Detail_Fieldset field set |

| Task Time Management |  |
| --- | --- |
| Feature | Description |
| Task Side Panel Time Tab | Sortable time entry table with Add/Edit/Delete entries |
| Task Summary | Scheduled vs Logged hours at a glance |

| Configuration |  |
| --- | --- |
| Feature | Description |
| Utility Bar Placement | Add Quick Time Entry to Console Apps via Utility Bar |
| Global Action | Access Quick Time Entry from the Global Actions menu |
| Task Record Page | Embed Quick Time Entry on Task record pages |
| Enable Project Typeahead | Type-ahead search for project selection |
| Show Project/Task as Picklist | Display projects and tasks as picklist dropdowns |

## Documentation

- [Quick Start Guide](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Quick Time Entry Component&tab=quickstart)
- [Feature Reference](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Quick Time Entry Component&tab=reference)
- [Admin Guide](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Quick Time Entry Component&tab=admin)
