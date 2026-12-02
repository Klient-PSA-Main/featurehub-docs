---
title: "Project Analytics Component - Quick Start Guide"
type: "Quick Start Guide"
feature: "Project Analytics Component"
category: "Reports & Analytics"
published: "2026-06-29"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009LmnKAE"
keywords: "project analytics, quick start, progress ring, task summary, project KPI, hours tracking, budget tracking"
---

# Project Analytics Component - Quick Start Guide

> Learn how to read and interpret the Project Analytics dashboard to monitor project health, hours utilization, and task completion at a glance.

*Quick Start Guide · [Project Analytics Component](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009LmnKAE)*

---

Quick Start Guide

# Project Analytics Component

Learn how to read project KPIs, track hours and budget, and monitor task completion at a glance.

### In This Guide

- [1. Getting Started](#getting-started)
- [2. Reading the Dashboard](#basic-usage)
- [3. Key Features](#key-features)
- [4. Quick Reference](#quick-reference)
- [5. Troubleshooting](#troubleshooting)

---

## 1. Getting Started

### Open a Project and Find the Analytics Component

1. Click the **App Launcher** (grid icon) in the top-left corner
2. Search for and select **Projects**
3. Open any project record from the list
4. Look for the **Project Analytics** component in the **subheader region** at the top of the project page

**Tip:** The Project Analytics component displays automatically on project record pages. If you do not see it, your administrator may need to add it to the page layout.

## 2. Reading the Dashboard

### Understanding Progress Rings

The Project Analytics component displays two progress rings that give you an instant visual read on project health:

- **% Complete** (green ring) — Shows overall project completion as a percentage. As tasks are completed, the green ring fills clockwise toward 100%.
- **% Logged to Estimated Hours** (blue ring) — Compares hours logged against estimated hours. This ring turns **red** when logged hours exceed 100% of the estimate, signaling the project is over budget on time.

![Screenshot of the Project Analytics dashboard showing green completion ring, blue hours ring, project info, and financial metrics](https://klient.com/wp-content/uploads/2026/06/project-analytics-dashboard-progress-rings-kpi-scaled.png)

### Reading the KPI Panels

Below the progress rings, the component displays key project information in organized panels:

#### Project Info

Displays core project details at a glance:

- **Status** — The current project status (e.g., In Progress, Completed)
- **Type** — The project type classification
- **Billing Type** — How the project is billed (e.g., Fixed Price, Time & Materials)

#### Project Hours

Shows a breakdown of hours across the project:

- **Estimated Hours** — Total hours estimated for the project
- **Logged Hours** — Hours that team members have logged so far
- **Scheduled Hours** — Hours planned but not yet logged
- **Billable Hours** — Hours that can be billed to the client
- **Non-Billable Hours** — Hours that are not billable

#### Actual vs Budgeted

A progress bar compares actual spending against the project budget. Amounts are shown in your configured currency format. This helps you quickly spot whether the project is tracking within budget.

#### Margin Rate

Displays the project margin rate, giving you visibility into project profitability.

### Using the Task Summary

The **Task Summary** section shows three clickable counts:

- **Total Tasks** — The total number of tasks in the project
- **Open Tasks** — Tasks that are still in progress or not started
- **Completed** — Tasks that have been marked as done

#### Opening the Task Modal

1. Click any of the three task counts (**Total Tasks**, **Open Tasks**, or **Completed**)
2. A modal window opens displaying a detailed task list
3. The modal shows a data table with the following columns:

  - **Task Name** — Click the name to navigate directly to the task record
  - **Status** — Current status of the task
  - **Due Date** — When the task is due
  - **Owner** — The team member assigned to the task

![Screenshot of the Task Summary modal displaying a data table with Task Name, Status, Due Date, and Owner columns](https://klient.com/wp-content/uploads/2026/06/task-summary-modal-sortable-task-list-pagination.png)

#### Sorting and Navigating

- **Sort columns** — Click any column header to sort the task list by that column
- **Pagination** — Use the **Previous** and **Next** buttons at the bottom of the modal to page through results. The footer displays "Showing X-Y of Z" so you always know your position in the list.

### Refreshing Analytics Data

The Project Analytics component loads data when the page opens. To update the displayed values after changes have been made:

1. Locate the **Refresh** button on the component (near the **Margin Rate** section)
2. Click **Refresh** to reload all analytics data

**Tip:** Click **Refresh** after logging time entries or updating task statuses to see the latest figures reflected in the progress rings and KPI panels.

## 3. Key Features

#### Progress Rings

Two visual rings show **% Complete** (green) and **% Logged to Estimated Hours** (blue/red) so you can gauge project health instantly.

#### Hours Breakdown

View **Estimated**, **Logged**, **Scheduled**, **Billable**, and **Non-Billable** hours in a single panel without navigating away from the project.

#### Budget Tracking

A progress bar compares **Actual vs Budgeted** costs with currency formatting, and the **Margin Rate** shows project profitability.

#### Task Summary

Clickable task counts open a sortable, paginated modal with direct links to individual task records.

## 4. Quick Reference

| Action | How |
| --- | --- |
| View project completion | Read the green **% Complete** progress ring |
| Check hours utilization | Read the blue **% Logged to Estimated Hours** ring (turns red if over 100%) |
| See project info | Review the **Project Info** panel for Status, Type, and Billing Type |
| View hours breakdown | Check the **Project Hours** panel |
| Monitor budget | Review the **Actual vs Budgeted** progress bar |
| View open tasks | Click **Open Tasks** count in the Task Summary |
| Open a task record | Click the **Task Name** link in the task modal |
| Sort tasks | Click any **column header** in the task modal |
| Refresh data | Click the **Refresh** button on the component |

## 5. Troubleshooting

| Issue | Solution |
| --- | --- |
| Analytics component is not visible on the project page | The component may not be added to your page layout. Contact your Klient PSA administrator to verify the **Project Analytics** component is included on the project record page. |
| Data appears outdated or does not reflect recent changes | Click the **Refresh** button on the component to reload the latest data. If the issue persists, try refreshing the browser page. |
| Hours ring is red | This indicates logged hours have exceeded the estimated hours (over 100%). Review logged time entries against the project estimate with your project manager. |
