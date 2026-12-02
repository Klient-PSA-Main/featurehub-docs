---
title: "Project Analytics Component - Release Notes"
type: "Release Notes"
feature: "Project Analytics Component"
category: "Reports & Analytics"
published: "2026-06-29"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009LlBKAU"
keywords: "project analytics, project dashboard, KPI, progress ring, task summary, budget tracking, Salesforce PSA"
---

# Project Analytics Component - Release Notes

> Release Notes for the Project Analytics Component featuring real-time KPIs, progress rings, task summary, and budget tracking for Klient PSA projects.

*Release Notes · [Project Analytics Component](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009LlBKAU)*

---

Release Notes

# Project Analytics Component

Real-time KPI dashboard for Klient PSA project records featuring progress rings, hours tracking, budget visualization, and interactive task summary.

#### What's New

The February 2026 update introduces the **Task Summary card** with interactive counts, a sortable task datatable modal with server-side pagination, and a coachmark-based NEW badge to highlight the addition. The KPI Panel has also been deprecated from the Resource Planner view.

20

Sub-Features

4

Feature Categories

3

Size Variants

## Project Analytics at a Glance

### A Unified KPI Dashboard for Every Project

**Description:** The Project Analytics Component is a Lightning Web Component that delivers real-time key performance indicators directly on any `Krow__Project__c` record page. Project managers can monitor completion percentage, hours utilization, budget status, margin rate, and task progress without navigating away from the project record. The component supports Small, Medium, and Large layout variants for flexible placement on any Flexipage.

![Screenshot of the Project Analytics dashboard showing green completion ring, blue hours ring, project info, and financial metrics](https://klient.com/wp-content/uploads/2026/06/project-analytics-dashboard-progress-rings-kpi-scaled.png)

#### Key Capabilities

##### Visual Progress Rings

Green % Complete ring and blue % Logged to Estimated Hours ring provide instant project health indicators powered by the `circularProgressRing` child component.

##### Budget Tracking

Actual vs Budgeted progress bar with automatic over-budget detection. When spending exceeds 100%, the bar transitions to red with a gradient indicator showing the overage.

##### Interactive Task Summary

NEW card displaying Total, Open, and Completed task counts. Click any count to open a sortable datatable modal with server-side pagination, task name URLs, status, due date, and owner columns.

##### Multi-Currency and Real-Time Refresh

Full multi-currency support using `currencyISOCode` for all financial displays. Margin Rate panel includes a dedicated Refresh button, and the component responds to the Lightning Refresh framework.

#### Access

App Launcher > Projects > Open any project record

## Features by Category

### Visual Indicators

| Feature | Description |
| --- | --- |
| % Complete Progress Ring | Green circular ring displaying the project completion percentage, rendered by the `circularProgressRing` child component. |
| % Logged to Estimated Hours Ring | Blue circular ring showing the ratio of logged hours to estimated hours for the project. |
| Actual vs Budgeted Progress Bar | Horizontal bar comparing actual invoiced amount against budgeted revenue with currency formatting. |
| Over-Budget Indicator | Automatically transitions the progress bar to a blue-to-red gradient when actual spending exceeds 100% of budget. |
| Status Color Coding | Configurable color themes applied to headings and key indicators throughout the component. |

### Information Panels

| Feature | Description |
| --- | --- |
| Project Info Box | Displays project Status, Type, and Billing Type sourced from the `Krow__Project__c` record. |
| Project Hours Box | Shows Estimated, Logged, Scheduled, Billable, and Non-Billable hours in a compact panel. |
| Margin Rate Display | Displays the project margin rate percentage with a dedicated Refresh button for on-demand recalculation. |

### Task Summary (New - February 2026)

| Feature | Description |
| --- | --- |
| Task Summary Card | Displays Total Tasks, Open Tasks, and Completed Tasks counts sourced from `Krow__Task__c` records on the project. |
| NEW Badge | Coachmark-based badge that appears next to the Task Summary heading. Automatically dismissed on first interaction and preference is persisted. |
| Task Modal | Click any task count to open a full-screen modal displaying the filtered task list with a sortable Lightning datatable. |
| Task Datatable | Four columns: Task Name (URL link to record), Status, Due Date, and Owner. All columns support server-side sorting. |
| Server-Side Sorting | Sort by any column with server-side processing via `getTasksForProjectAnalyticsPaginated` for optimal performance on large task lists. |
| Pagination Controls | Previous/Next navigation with "Showing X-Y of Z" counter. Page size of 50 records. Controls appear only when total tasks exceed one page. |

### Configuration

| Feature | Description |
| --- | --- |
| Size Variants | Three layout options (Small, Medium, Large) configurable via the Lightning App Builder property panel. Each variant adjusts the SLDS grid column widths. |
| Hours Completion Calculation | Three calculation methods available for determining the % Complete and % Logged values displayed in the progress rings. |
| Custom Field Mapping | Configurable field mappings allow administrators to control which `Krow__Project__c` fields feed into the analytics display. |
| Multi-Currency Support | Respects the project record currency ISO code for all financial values including Actual, Budgeted, and Margin Rate displays. |
| Real-Time Refresh | Integrates with the Lightning Refresh framework. Data automatically reloads when the page is refreshed or when the Refresh button is clicked. |
| Flexipage Placement | Designed for `lightning__RecordPage` target. Place on any `Krow__Project__c` record page via Lightning App Builder. |

## Documentation

- **[Quick Start Guide](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Project Analytics Component&tab=quickstart)** -- Get started in 5 minutes
- **[Feature Reference Guide](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Project Analytics Component&tab=reference)** -- Comprehensive documentation
- **[Admin Guide](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Project Analytics Component&tab=admin)** -- Setup, permissions, and troubleshooting
