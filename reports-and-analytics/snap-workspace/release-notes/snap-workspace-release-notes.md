---
title: "Snap Workspace - Release Notes"
type: "Release Notes"
feature: "Snap Workspace"
category: "Reports & Analytics"
published: "2026-03-18"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009S9xKAE"
keywords: "snap workspace, new feature, project snapshot, baseline comparison, KPI dashboard, health score, SPI, CPI, burndown, heatmap, variance analysis, klient psa"
---

# Snap Workspace - Release Notes

> Introducing Snap Workspace: capture point-in-time project snapshots, compare performance against baselines, and visualize trends with 6 interactive chart types in Klient PSA.

*Release Notes · [Snap Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009S9xKAE)*

---

New Feature

# Snap Workspace

Capture, compare, and analyze project performance over time

#### Introducing Snap Workspace

Project data changes constantly. Timesheets get submitted, costs accumulate, schedules shift. Without a way to capture and compare this data over time, you lose visibility into how your projects are actually performing. Snap Workspace solves this by letting you create point-in-time snapshots, compare performance against baselines, and visualize trends across six interactive chart types.

6

Chart Types

2

Snap Types

5

Performance KPIs

![Snap Workspace showing left panel with project snap list, center KPI dashboard with health ring and performance cards, and top storage indicator](https://klient.com/wp-content/uploads/2026/03/snap-workspace-main-interface-wrapped-scaled.png)

## See Project Health at a Glance

### KPI Dashboard

Open Snap Workspace, select a snapshot, and immediately see where your project stands. The KPI Dashboard shows the metrics that matter most:

#### Health Score

A single number from 0–100 that combines schedule and cost performance. See at a glance whether a project is On Track, At Risk, Off Track, or Critical.

#### Schedule Performance Index

Are you on track with hours? SPI tells you instantly. Values above 1.0 mean you are ahead of schedule.

#### Cost Performance Index

Is your project under or over budget? CPI compares earned value against actual cost so you know where you stand.

#### EAC & ETC Forecasting

Estimate at Completion and Estimate to Complete help you forecast total project costs based on current performance.

## Compare Snapshots to Spot Trends

### Multi-Snap Comparison

Select up to six snapshots to overlay on your primary view. Each gets a distinct color so you can track how metrics have changed over time. Answer questions like: How did hours compare between last month and this month? Are we trending better or worse than the baseline?

![Snap Workspace comparison mode with baseline and current snapshots overlaid on chart, showing variance between time periods with color-coded lines](https://klient.com/wp-content/uploads/2026/03/snap-workspace-comparison-view-wrapped-scaled.png)

#### Baseline Management

Set any snapshot as a baseline with a custom name. Designate a primary baseline per project and protect it from accidental deletion with the Don't Delete flag. Compare current performance against your baseline to track variance across hours, revenue, and cost.

## Six Ways to Visualize Your Data

### Interactive Charts

Different questions need different views. Snap Workspace includes six chart types, each with filtering by Task, Resource, and Role, plus aggregation from daily to yearly.

| Chart Type | What It Shows |
| --- | --- |
| **Multi-Layer** | Stack hours, revenue, and cost data with toggles for planned, scheduled, logged, and invoiced amounts |
| **Resource Heatmap** | Color-coded grid showing resource allocation across time with drill-down capability |
| **Scheduled vs Logged** | Side-by-side bar comparison of what was planned against what actually happened |
| **Variance Analysis** | Highlights deviations from baseline to identify where things went off track |
| **Burndown** | Remaining work over time with health-based color coding and completion tracking |

![Multi-layer chart view with stacked bars for hours, revenue, and costs, displaying toggle buttons for planned, scheduled, logged, and invoiced amounts](https://klient.com/wp-content/uploads/2026/03/snap-workspace-multi-layer-chart-wrapped-scaled.png)

## Create Snapshots in Seconds

### Project & Resource Snaps

Choose between two snapshot types depending on your analysis needs:

| Snap Type | What It Captures | Best For |
| --- | --- | --- |
| **Project Snap** | Complete project data: hours, revenue, cost, task progress, billing lines, milestones | Full project health reviews and status meetings |
| **Resource Snap** | Selected team members' allocations and logged time across projects | Resource utilization analysis and capacity planning |

Snapshots are generated asynchronously using batch processing, so even large projects with thousands of task assignments complete without hitting Salesforce limits. Track progress in real-time with the built-in job monitor.

![Burndown chart displaying remaining hours over time with health-based color coding and forecast trend line showing estimated completion date](https://klient.com/wp-content/uploads/2026/03/snap-workspace-burndown-chart-wrapped-scaled.png)

## What Changes

### Before & After

| Before Snap Workspace | With Snap Workspace |
| --- | --- |
| Run reports manually each week to track status | Create snapshots with one click |
| Export data to spreadsheets for comparison | Select snapshots to compare visually |
| Calculate KPIs manually or skip them entirely | KPIs calculated automatically (SPI, CPI, Health Score) |
| Struggle to answer "how did we get here?" | Full historical context with point-in-time data |
| No consistent metrics across projects | Standardized KPI framework across all projects |

### Getting Started

#### Access

App Launcher → Snap Workspace

Assign the **Klient PSA - Snap** permission set to grant access. This provides full CRUD on Snap__c and Daily_Snap__c objects, access to Apex controllers, and Snap Workspace tab visibility.

#### Upgrade Considerations

- The legacy Project Baseline feature has been replaced by Snap Workspace baseline capabilities
- Existing baseline data will need to be migrated to the new Snap format (contact support@klient.com for migration assistance)
- Snap records consume Salesforce data storage — monitor usage via the built-in storage indicator

## Documentation

The following documentation is available for Snap Workspace:

- **Quick Start Guide** — Get started in 5 minutes
- **Feature Reference** — Comprehensive documentation of all capabilities
- **Admin Guide** — Setup, permissions, and troubleshooting
- **Feature Spotlight** — Overview of key benefits and use cases
