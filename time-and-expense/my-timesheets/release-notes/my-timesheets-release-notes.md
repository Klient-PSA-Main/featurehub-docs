---
title: "My Timesheets - Release Notes"
type: "Release Notes"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-02-26"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N3000000931tKAA"
keywords: "my timesheets, timesheet, time entry, time tracking, weekly timesheet, billable hours, Klient PSA"
---

# My Timesheets - Release Notes

> Release Notes for My Timesheets, the desktop weekly time entry interface in Klient PSA featuring 21 sub-features, 8 toolbar toggles, and 50+ custom settings.

*Release Notes · [My Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N3000000931tKAA)*

---

Release Notes

# My Timesheets

Desktop weekly time entry interface for fast, flexible timesheet management in Klient PSA.

#### What's New

My Timesheets is the desktop weekly timesheet interface in Klient PSA. It provides a grid-based view where resources enter hours against project and task rows across Mon–Sun day columns. With 8 toolbar toggles, Comments Mode, submit/recall workflows, and 50+ custom settings, My Timesheets offers extensive control over how time is captured, reviewed, and approved across your organization.

21

Sub-Features

8

Toolbar Toggles

50+

Custom Settings

## My Timesheets: Desktop Weekly Time Entry

### My Timesheets: Weekly Grid for Project and Task Time Tracking

**Description:** My Timesheets provides a weekly grid interface where resources enter hours against projects and tasks. Each row represents a project/task combination and each column represents a day of the week (Mon–Sun). The interface includes toolbar toggles for customizable views, a summary bar showing daily and weekly totals, color-coded hour thresholds, and full keyboard navigation for efficient data entry. Managers can use the Resource Picklist to view and edit other resources' timesheets.

![Screenshot of the My Timesheets desktop grid showing project/task rows, Mon-Sun day columns, toolbar toggles, and summary bar](https://klient.com/wp-content/uploads/2026/07/main-grid-overview-all-interface-elements-v2-scaled.png)

#### Key Capabilities

#### Weekly Grid with Day Columns

Enter hours across a Mon–Sun grid with project/task rows. Daily and weekly totals update automatically in the summary bar, with color-coded thresholds highlighting daily hour targets.

#### 8 Toolbar Toggles

Customize your view with toggles for **Sch vs Bill Log**, **Comments Mode**, **Hide Weekends**, **PAS**, **TAS**, **PAS Component**, **TAS Component**, and **Calendar**. Each toggle shows or hides relevant columns and components.

#### Comments Mode

Switch to a full desktop grid with inline day-by-day notes and status tracking. Add comments per day per timesheet row, view approval status, and track notes alongside your time entries.

#### Submit & Recall Workflow

Submit timesheets for approval with optional custom validation flow support. Recall submitted timesheets when corrections are needed. Split approval processes allow per-project approval routing.

#### Copy From Previous Week & Schedule

Quickly populate your timesheet by copying rows from the previous week or from your project assignment schedule. Reduces repetitive data entry for resources working on the same projects week after week.

![Screenshot of Comments Mode showing the desktop grid with inline day-by-day notes, status icons, and row actions](https://klient.com/wp-content/uploads/2026/07/comments-mode-full-grid-inline-notes-v2-scaled.png) ![Screenshot of the My Timesheets toolbar with all 8 toggles: Comments, Hide Weekends, Sch vs Bill Log, PAS, TAS, PAS Component, TAS Component, Calendar](https://klient.com/wp-content/uploads/2026/07/toolbar-toggles-all-8-options-labeled-v2-scaled.png)

#### Access

App Launcher → Klient → My Timesheets

#### 🚨 Upgrade Considerations 🚨

- Profile-level and User-level **Krow__Krow_Timesheet_Configuration__c** custom setting copies do NOT inherit values from the Org-level default. When creating profile or user overrides, review all fields to ensure the desired behavior is configured — any fields left blank will use their default (typically false/null), not the org-level value.
- New toolbar toggles (such as **Group Rows** and **Expand All**) may appear on the toolbar after upgrading to a newer version of Klient PSA. Review your timesheet interface after upgrade to familiarize users with any new options.

## Features by Category

### Main Interface & Navigation

| Feature | Description |
| --- | --- |
| **Weekly Grid** | Core time entry grid with project/task rows and Mon–Sun day columns. Enter hours directly in each cell with automatic daily and weekly totals in the summary bar. |
| **Week Navigation** | Navigate between weeks using Previous Week and Next Week buttons, or jump to a specific week using the date picker. |
| **Resource Picklist** | Allows managers and timesheet administrators to view and edit other resources' timesheets by selecting a different resource from the picklist. |
| **Keyboard Navigation** | Navigate between cells, rows, and toolbar toggles using keyboard shortcuts for efficient data entry without relying on mouse clicks. |

### Time Entry & Editing

| Feature | Description |
| --- | --- |
| **Add New Row** | Add new timesheet rows by selecting a project, task, and optionally an account and milestone. Supports typeahead search for projects. |
| **Copy From Previous Week** | Populate the current week's grid by copying project/task rows from the previous week, saving time for resources with consistent weekly assignments. |
| **Copy From Schedule** | Populate timesheet rows from the resource's project assignment schedule, automatically adding rows for scheduled projects and tasks. |
| **Delete Row** | Remove individual timesheet rows using the row action menu. Rows with submitted or approved time may be restricted from deletion. |
| **Punch Time** | Timer-based time entry that records start and stop times. Punch time comments can be added for each entry when enabled. |

### Comments Mode

| Feature | Description |
| --- | --- |
| **Comments Mode Grid** | A dedicated grid view activated via the **Comments Mode** toolbar toggle. Displays inline comment fields for each day alongside hours, enabling day-by-day notes and status tracking. |
| **Inline Day Notes** | Enter comments for each day directly within the Comments Mode grid. Notes are stored on individual **Krow__Timesheet_Detail__c** records. |

### Submit & Approval

| Feature | Description |
| --- | --- |
| **Submit for Approval** | Submit the week's timesheets for approval. Supports custom validation flows that run before submission to enforce business rules. |
| **Recall Submitted Timesheets** | Recall previously submitted timesheets to make corrections before they are approved, when recall is enabled in custom settings. |
| **Rejected Time Splits** | View and re-submit rejected time split entries. Edit notes and hours on rejected splits before resubmission. |

### Display & Customization

| Feature | Description |
| --- | --- |
| **Toolbar Toggles** | Eight toolbar toggles customize the grid view: **Sch vs Bill Log** (schedule, bill log, and variance columns), **Comments Mode**, **Hide Weekends**, **PAS** (Project Assignment Schedule column), **TAS** (Task Assignment Schedule column), **PAS Component**, **TAS Component**, and **Calendar**. |
| **Conditional Formatting** | Color-coded daily hour cells based on configurable thresholds. Colors indicate whether daily hours are below, at, or above the target. PTO and holiday columns are highlighted with distinct colors. |
| **Group Rows** | Group timesheet rows by project and task combination. Rows with the same project and task are grouped together with an expandable/collapsible summary row showing total hours. |
| **Utilization Display** | Displays resource utilization metrics on the timesheet with color-coded thresholds indicating utilization below, within, or above target ranges. |

### Special Entries

| Feature | Description |
| --- | --- |
| **PTO on Timesheets** | Display PTO (Paid Time Off) entries on the timesheet when enabled. PTO days are highlighted with a configurable column color. |
| **Holiday Entries** | Display holiday entries on the timesheet when enabled. Holiday columns are highlighted with a distinct configurable color, and editing can be controlled via custom settings. |

### Administration

| Feature | Description |
| --- | --- |
| **Custom Settings (50+)** | Over 50 fields on **Krow__Krow_Timesheet_Configuration__c** control timesheet behavior at the Org, Profile, and User levels. Settings govern field visibility, required fields, approval workflows, display options, and more. |
| **Custom Validation Flow** | Specify a custom Salesforce Flow to run before timesheet submission. The flow can validate business rules and prevent submission if criteria are not met. |
| **Timesheet Admin / Manager Role** | Timesheet Admin and Manager settings control access to edit other resources' timesheets and manage approval workflows via the **Krow__Timesheet_Admin__c** and **Krow__isManager__c** fields. |

## Documentation

The following documentation is available for My Timesheets:

- **Quick Start Guide** — Get started with My Timesheets in 5 minutes
- **Feature Reference Guide** — Comprehensive documentation of all 21 sub-features
- **Admin Guide** — Setup, custom settings, permissions, and troubleshooting
