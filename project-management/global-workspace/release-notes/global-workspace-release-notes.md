---
title: "Global Workspace - Release Notes"
type: "Release Notes"
feature: "Global Workspace"
category: "Project Management"
published: "2026-11-05"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009LQDKA2"
keywords: "Global Workspace, release notes, Klient PSA, project portfolio, Gantt chart, multi-project view"
---

# Global Workspace - Release Notes

> Release notes for the Global Workspace feature in Klient PSA. Multi-project portfolio view with Gantt, Grid, and Timeline display modes, smart filtering, customizable columns, and drill-down navigation.

*Release Notes · [Global Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009LQDKA2)*

---

Baseline Release Project Management

# Global Workspace

Multi-project portfolio visibility with Gantt, Grid, and Timeline views

#### What's New

Global Workspace delivers a unified portfolio view across all your projects. See every project's timeline, tasks, and milestones in a single Gantt chart, Grid, or Timeline — with smart filtering, saved presets, and one click to open any project for inline editing.

3

Display Modes

20

Sub-Features

100+

Configurable Columns

## Global Workspace: Multi-Project Portfolio Visibility

### Global Workspace: Unified Portfolio Management

**Description:** The Global Workspace provides a centralized, multi-project portfolio view that brings all of your projects into a single workspace. Switch between Gantt, Grid, and Timeline display modes to visualize project data the way you need it. Drill down from the portfolio overview into any individual Project Workspace, apply powerful out-of-the-box filters and presets, and customize your column layout from over 100 available fields — all without leaving the page.

![Screenshot of Global Workspace showing multiple projects in Gantt view with timeline bars and grid columns](https://klient.com/wp-content/uploads/2026/08/global-workspace-multi-project-gantt-scaled.png)

#### Key Capabilities

##### Multi-Project Portfolio View

See all projects in Gantt, Grid, or Timeline at a glance. Expand or collapse individual projects to show or hide their tasks, milestones, and dependencies in a single unified view.

##### Smart Filtering & Presets

Apply out-of-the-box project and task filters to zero in on what matters. Save filter combinations as presets and share them across workspaces for consistent team views.

##### Customizable Column Grid

Right-click any column header to add, remove, or reorder columns from 100+ available fields. Column layout and width preferences persist across sessions.

##### Drill-Down Navigation

Seamlessly move between the portfolio view and individual Project Workspaces. Use the back arrow to return to the multi-project view or the green pencil icon to open a project's dedicated workspace.

##### Editable View

The portfolio view is read-only. Click the green pencil on a project row to open that project in the Editable view and update its fields and tasks inline, then use the back arrow to return to all projects.

#### Access

App Launcher → Global Workspace

## Features by Category

### Navigation & Display

| Feature | Description |
| --- | --- |
| Global Workspace Tab | Dedicated tab accessible from the App Launcher providing the multi-project portfolio overview. |
| Display Modes: Gantt, Grid, Timeline | Three view modes to visualize project data — full Gantt with grid and timeline, grid for data-focused work, or timeline for schedule visualization. |
| Drill-Down Navigation | Back arrow returns to the multi-project view; click into any project to see its full task breakdown. |
| Read-Only Portfolio View | Default view is read-only to prevent accidental edits. Use the green pencil icon to open the editable Project Workspace. |
| Expand/Collapse Projects | Show or hide tasks under each project row to control the level of detail visible in the portfolio view. |
| Load More / Pagination | Efficiently loads projects in batches with a Load More control for large portfolios. |

### Filtering & Views

| Feature | Description |
| --- | --- |
| Project Visibility | Toggle between My Projects, All Projects, Archived, and Templates to control which projects appear. |
| Project Filters (OOTB) | Out-of-the-box filters for project-level fields such as status, manager, and dates. |
| Task Filters (OOTB) | Out-of-the-box filters for task-level fields including assignee, status, and milestone. |
| Presets (OOTB) | Save and recall filter + column combinations as named presets for quick access to common views. |
| Cross-Workspace Filter Sharing | Presets created in Global Workspace can be shared and applied across workspaces. |
| Toggle Options | Toggle Timeline Status, Milestone View, Tasks View, Parent View, Task Indicators, and Hide Dependencies on or off. |

### Column Customization

| Feature | Description |
| --- | --- |
| Configurable Columns via Fieldset | Columns are driven by the `Krow__GWorkspace_Project_Columns` fieldset, giving admins control over available fields. |
| Right-Click Column Customization | Right-click any column header to add, remove, or rearrange columns without leaving the workspace. |
| Column Ordering & Persistence | Drag columns to reorder; layout persists across sessions per user. |
| Column Resize | Drag column borders to resize; widths are remembered across sessions. |
| Editable View | Click the green pencil on a project row to edit that project's fields and tasks inline. The portfolio view itself is read-only. |

### Admin Configuration

| Feature | Description |
| --- | --- |
| Custom Setting: Gantt Columns | Admin-level custom setting to define default Gantt column configuration for the org. |
| Field Set Configuration | Manage the `Krow__GWorkspace_Project_Columns` fieldset in Setup to control which fields are available as columns. |
| Permission Set Configuration | Assign the appropriate permission set to grant users access to Global Workspace and its features. |

#### 🚨 Upgrade Considerations 🚨

- **v48.9+:** Built-in buttons and tabs auto-redirect to the new Workspace. Remove any custom beta buttons to avoid duplicate navigation.
- **Legacy Global Workspace (pre-v48.9)** is no longer supported. Upgrade to the current version for continued functionality.
- **Salesforce Community users** require admin configuration edits to transition to the new Global Workspace.

## Documentation

- [Quick Start Guide](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Global Workspace&tab=quickstart) — Get up and running with Global Workspace
- [Feature Reference](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Global Workspace&tab=reference) — Detailed sub-feature documentation
- [Admin Guide](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Global Workspace&tab=admin) — Setup, permissions, and configuration
