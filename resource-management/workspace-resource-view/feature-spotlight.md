---
title: "Workspace — Resource View - Feature Spotlight"
type: "Feature Spotlight"
feature: "Workspace — Resource View"
category: "Resource Management"
published: "2026-07-24"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000A7GLKA0"
keywords: "Workspace Resource View, Group By Role, Resource Workload, resource histogram, resource allocation Salesforce, resource capacity planning, Klient PSA resource management, Workspace Gantt resource view, overallocation indicator"
---

# Workspace — Resource View - Feature Spotlight

> Two independent toggles — Group By Role and Resource Workload — add role-based Gantt organization and a resource allocation histogram to the Workspace in Klient PSA.

*Feature Spotlight · [Workspace — Resource View](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000A7GLKA0)*

---

Klient Feature Spotlight

# Workspace Resource View: See who's doing what — and how much — directly in your project Gantt

Workspace Resource View adds role-based Gantt grouping and a resource workload histogram to Klient PSA, giving project managers immediate visibility into resource allocation and capacity.

Published on August 2026

Resource allocation decisions in project management often rely on data spread across separate reports, spreadsheets, or manual tracking outside the Gantt. Project managers planning workloads must switch context repeatedly, comparing task assignments against resource capacity with no single view to confirm who is available, who is overloaded, and how tasks align to roles.

Workspace Resource View is a dual-toggle capability in the Klient PSA Workspace Gantt designed for project managers who need a consolidated view of resource allocation and capacity. By enabling **Group By Role**, **Resource Workload**, or both together, managers see role-based task groupings and a visual histogram of workload versus capacity in the same Workspace screen they already use to manage tasks and timelines.

![Klient PSA Workspace with Group By Role and Resource Workload both enabled: role header rows for Business Analyst and Developer with resource sub-rows and task bars in the Gantt above, and the Resource Workload grid below showing Workload, Capacity and % Scheduled with red bars on the overallocated weeks](https://klient.com/wp-content/uploads/2026/08/workspace-resource-view-s4-full-resource-view.jpg)

## How Workspace Resource View Tracks Allocation in Salesforce

Workspace Resource View introduces two independent toggles accessible from the **Toggle Options** button in the Workspace single-project view. Each toggle can be enabled individually or combined. Settings persist automatically to the Workspace Preset.

### Group By Role: Role and Resource Organization in the Gantt

When **Group By Role** is enabled, the Gantt grid reorganizes task rows so that roles appear as top-level blue-tinted header rows. Resources assigned to each role appear as sub-rows beneath the role header, with task bars on the timeline aligned to those resources.

![Workspace Gantt with Group By Role active displaying role header rows for Business Analyst, Developer, Project Manager and QA, indented resource sub-rows beneath each, and task bars with dependency arrows on the timeline](https://klient.com/wp-content/uploads/2026/08/workspace-resource-view-s1-group-by-role-gantt.jpg)

### Resource Workload: Capacity Histogram and Grid Below the Gantt

When **Resource Workload** is enabled, a panel appears below the Gantt showing a histogram and a resource summary grid. Histogram bars are rendered per time period: blue bars indicate normal allocation, and red bars indicate overallocation. The resource grid provides four columns: **Resource** (name), **Workload** (assigned hours), **Capacity** (available hours from the resource's weekly schedule), and **% Scheduled** (workload divided by capacity). Each period cell reads allocated over available, so 40/40 is a full week and 56/40 is sixteen hours that will not fit. With **Group By Role** off the grid lists resources alphabetically; with it on, the grid mirrors the same role-and-resource tree as the Gantt above.

![Resource Workload panel below the Gantt listing every project resource alphabetically with Workload, Capacity and % Scheduled columns, and per-week cells showing allocated over available hours with red bars where a week exceeds capacity](https://klient.com/wp-content/uploads/2026/08/workspace-resource-view-s2-resource-workload-panel.jpg)

### How to Enable Workspace Resource View in Klient PSA

1. **Open Workspace** in Klient PSA and select a project to open the single-project view.
2. **Click Toggle Options** in the Workspace toolbar.
3. **Select Group By Role**, **Resource Workload**, or both.
4. **Adjust histogram panel height** and column widths as needed. All settings save automatically to the Workspace Preset.

![Workspace Toggle Options dropdown open, showing Group By Role and Resource Workload switched on alongside Timeline Status, Baseline, Critical Path, Slack Time, Milestone View, Task Indicators and Hide Dependencies](https://klient.com/wp-content/uploads/2026/08/workspace-resource-view-s3-toggle-options-dropdown.png)

Workspace Resource View is available only in the single-project Workspace view — not in the Global or Editable views.

## Why Project Managers Use Resource Workload in Klient PSA

#### Immediate Overallocation Detection

Red histogram bars mark every period where a resource is booked past capacity, and each cell shows the numbers behind it — 56/40 on a forty-hour week.

#### Role-Based Planning Without Extra Steps

Group By Role reorganizes the existing Gantt data by role and resource automatically — no exporting or separate reports needed.

#### Persistent Configuration Across Sessions

Toggle states, histogram panel height, and column configuration save to the Workspace Preset automatically.

## How Project Managers Use Resource View to Plan and Adjust Workloads

#### The Traditional Workflow

1. Scan task assignments manually in the Gantt.
2. Navigate to a separate resource report or allocation screen.
3. Cross-reference report data against the task list to find conflicts.
4. Return to the Gantt to adjust, then re-run the report to confirm.

Multiple context switches with no live connection between the Gantt and resource capacity data.

#### With Workspace Resource View

1. Enable **Group By Role** and **Resource Workload** from **Toggle Options**.
2. Scan for red overallocation bars in the histogram.
3. Adjust task assignments directly in the Gantt. The histogram updates immediately.

The entire assessment and adjustment happens in one screen with live capacity data.

### Screenshots

Turning It On

![Animated walkthrough of enabling Workspace Resource View in Klient PSA: the standard project Gantt, then the Toggle Options dropdown opening, then Group By Role reorganising the Gantt into role header rows with resource sub-rows, then Resource Workload adding the capacity grid and histogram below with red bars on the overallocated weeks](https://klient.com/wp-content/uploads/2026/08/workspace-resource-view-s7-toggle-on-demo.webp)

Both toggles, start to finish: the Gantt regroups by role, then the workload grid and histogram appear below.

Overallocation

![Close-up of the Resource Workload grid showing Business Analyst and Developer role rows with per-week cells reading 40 over 40, 48 over 40, 56 over 40 and 44 over 40, with red histogram bars under the weeks that exceed capacity](https://klient.com/wp-content/uploads/2026/08/workspace-resource-view-s6-overallocation-closeup.png)

A close-up of the workload grid: 40/40 is a full week, and the red bars mark the weeks booked past capacity — 48/40 for the analyst, 56/40 and 44/40 for the developer.

Role Bands

![Workspace Gantt in Group By Role mode with every role band collapsed, showing Business Analyst, Developer, Project Manager, QA, Solution Architect and Unassigned as single summary rows with a green bar marking each role's engagement window on the timeline](https://klient.com/wp-content/uploads/2026/08/workspace-resource-view-s5-role-bands-collapsed.png)

Collapse the role bands and each role's engagement window across the project reads at a glance.

Workspace Resource View Feature Spotlight — Klient PSA
