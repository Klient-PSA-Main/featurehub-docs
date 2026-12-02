---
title: "My Schedule"
type: "Release Notes"
feature: "My Schedule"
category: "Resource Management"
published: "2026-03-12"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009MVxKAM"
keywords: "my schedule, resource scheduling, personal planner, task assignment schedule, gantt view, Klient PSA, Salesforce"
---

# My Schedule

> My Schedule provides a personal Gantt-style planner for viewing and managing your task assignments and scheduled hours in Klient PSA.

*Release Notes · [My Schedule](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009MVxKAM)*

---

Baseline

# My Schedule

A personal Gantt-style planner for viewing and managing your task assignments and scheduled hours

#### What's New

My Schedule provides each team member with a dedicated view of their own task assignments in a Gantt planner format. Built on the Resource Planner infrastructure, it displays scheduled hours per day across a weekly calendar, giving individuals clear visibility into their personal workload without needing access to the full resource planner.

16

Sub-Features

4

Workflow Categories

7

Configuration Flags

## My Schedule: Your Personal Task Assignment Planner

### My Schedule: A dedicated Gantt planner filtered to your assignments

**Description:** My Schedule surfaces the logged-in user's task assignments in a Gantt-style planner board. Each row represents a Krow__Task_Assignment_Schedule__c record, showing scheduled hours distributed across the selected date range. By default the view is read-only, but administrators can enable inline editing so team members can adjust their own schedules directly. The planner supports project filtering, grouping by role, and saved presets for quick access to preferred views.

![Screenshot of the My Schedule planner showing task assignment rows with scheduled hours per day across August, with over-allocated and under-allocated days colour coded](https://klient.com/wp-content/uploads/2026/07/my-schedule-r1-daily-scheduled-hours-allocation-v2-scaled.png)

#### Key Capabilities

#### Personal Schedule View

See all your task assignments in a dedicated Gantt planner filtered to your schedule only, providing a focused view of your workload across projects.

#### Configurable Edit Mode

Administrators can toggle between read-only and editable modes via Klient Configuration, controlling whether team members can modify their own schedules.

#### Group and Sort by Role

Organize schedule entries by project role for clearer workload visibility, making it easy to see how time is allocated across different responsibilities.

#### Preset Saving

Save custom filter configurations and view preferences for instant recall, eliminating repetitive setup each time you access your schedule.

#### Access

App Launcher → Klient PSA → Home → / MY SCHEDULE

#### 🚨 Upgrade Considerations 🚨

- My Schedule is read-only by default. Enable editing via Krow__Krow_Configuration__c → Krow__Enable_Editable_My_Schedule__c.
- No new permission sets required — uses existing object permissions on Krow__Task_Assignment_Schedule__c.

## Features by Category

### Schedule Viewing

| Feature | Description |
| --- | --- |
| **Gantt Planner Board** | Visual timeline displaying task assignment schedules as rows with scheduled hours distributed across daily columns. |
| **Date Range Navigation** | Navigate forward and backward through weekly date ranges to view past and future scheduled work. |
| **Project Filter** | Filter the planner to show task assignments from specific projects only. |
| **Task Assignment Rows** | Each row represents a Krow__Task_Assignment_Schedule__c record with its associated scheduling data. |

### Schedule Editing

| Feature | Description |
| --- | --- |
| **Inline Editing** | Edit scheduled hours directly within the planner grid when edit mode is enabled by an administrator. |
| **Create Schedule Modal** | Add new task assignment schedule entries through a dedicated creation dialog. |
| **Confirmation Modal** | Review and confirm schedule changes before they are saved to prevent accidental modifications. |
| **Read-Only Mode** | Default mode that prevents schedule modifications; editing must be explicitly enabled via configuration. |

### Task Schedule Metrics

| Feature | Description |
| --- | --- |
| **Start/Due Dates** | Display the start and due dates for each task assignment schedule entry. |
| **Estimated Hours** | Show the total estimated hours for each task assignment alongside scheduled hours. |
| **Scheduled Hours** | Display the total scheduled hours allocated to each task assignment across the date range. |
| **Variance Indicator** | Highlight the difference between estimated and scheduled hours to identify over- or under-allocation. |

### Planner Customization

| Feature | Description |
| --- | --- |
| **Group and Sort by Role** | Organize task assignment rows by project role for structured workload visibility. |
| **Preset Saving** | Save and recall custom filter and view configurations for quick access to preferred planner setups. |
| **Filter UI** | Visual interface for applying and managing filters including project selection and resource options. |

## Documentation

The following documentation is available for My Schedule:

- **Quick Start Guide** — Get started in 5 minutes
- **Feature Reference Guide** — Comprehensive documentation
- **Admin Guide** — Setup, permissions, and troubleshooting
