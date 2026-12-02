---
title: "Global Kanban - Release Notes"
type: "Release Notes"
feature: "Global Kanban"
category: "Project Management"
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000092YrKAI"
keywords: "cross project task board, kanban across all projects, drag and drop task board, group tasks by status priority sprint, visual board multiple projects, quick add task kanban, share kanban preset, configure kanban card fields, side task panel on kanban"
---

# Global Kanban - Release Notes

*Release Notes · [Global Kanban](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000092YrKAI)*

---

**FEATURE CATEGORY: Project Tracking**

Baseline Release

# Global Kanban

Manage tasks across all your projects on one visual board

#### What's New

Global Kanban brings a cross-project visual task board to Klient PSA. Teams can view, organize, and update tasks from every project on a single drag-and-drop Kanban board — with smart filters, shareable presets, and a configurable card display that surfaces the fields that matter most.

9

Task Filters

8

Project Filters

5

Field Sets

## Global Kanban: Manage Tasks Across All Your Projects on One Visual Board

### Global Kanban: Cross-Project Visual Task Management

**Description:** Global Kanban provides a unified visual board where teams can see and manage tasks from all their projects in one place. Cards are organized into columns by any grouping field — status, priority, sprint, owner, or any custom picklist — and can be moved between columns with a simple drag-and-drop. Powerful filtering, shareable presets, and a configurable card layout let every team member tailor the board to their workflow.

![Screenshot of the Global Kanban board interface displaying task cards arranged in status columns with drag-and-drop capability](https://klient.com/wp-content/uploads/2026/06/global-kanban-r1-board-tasks-organized-columns-status-scaled.png)

#### Key Capabilities

#### Cross-Project Task Board

View and manage tasks from all projects on a single visual Kanban board. Group columns by status, priority, sprint, owner, or any picklist field on the Klient Task object.

#### Drag-and-Drop Task Management

Move tasks between columns to instantly update status, priority, or any active grouping field. Quick-add tasks from the top bar or create full tasks from column headers.

#### Smart Filtering and Presets

Apply task and project filters to focus on what matters. Save filter configurations as presets, then share presets with your team so everyone starts from the same view.

#### Configurable Card Display

Customize which fields appear on cards via field sets, including assignee avatars, currency formatting, and percent complete indicators. Toggle compact view for a denser layout.

#### Side Task Panel

Click the pencil icon (View Edit Panel) on a task card to open the Side Task Panel on the right side of the board with tabs for Details, Schedule, Time, Checklist, Files, Subtasks, Chatter, Notes, and Repeat.

![Screenshot of a Kanban task card displaying assignee profile photos, currency-formatted fields, and percent complete label](https://klient.com/wp-content/uploads/2026/06/global-kanban-r2-kanban-card-assignee-avatars-currency.png)

#### Access

App Launcher → Klient PM → Global Kanban tab, or App Launcher → Global Kanban

#### 🚨 Upgrade Considerations 🚨

- The Global Kanban Card Fields (`Krow__Global_Kanban_Board_Fields`) field set on the Klient Task object controls which fields appear on cards. Review and customize this field set after upgrading.
- Columns are driven by the **Group By** field. Only picklist and lookup fields added to the Kanban Grouping Options (`Krow__Kanban_Grouping_Options`) field set are available for grouping.
- The board loads 25 cards per column initially, with a maximum of 5,000 cards total. Use filters and presets to manage large task volumes effectively.

## Features by Category

### Board Navigation and Views

| Feature | Description |
| --- | --- |
| **Global Kanban Board** | Cross-project Kanban board accessed from the Klient PM app. Displays tasks from all projects in a single visual layout. |
| **Project Kanban Board** | Project-scoped Kanban board accessed from a project record page. Shows only tasks belonging to that project. |
| **Compact View** | Toggle a denser card layout to see more tasks on screen at once. |
| **Hide Empty Columns** | Automatically hide columns that have no tasks, keeping the board focused on active work. |

### Task Management

| Feature | Description |
| --- | --- |
| **Drag-and-Drop** | Move task cards between columns to update the active grouping field (e.g., status, priority) instantly. |
| **Quick Add Task** | Type a task name in the top bar and press Enter to create a task immediately on the board. |
| **Create New Task (Full Form)** | Click the **+** icon in a column header to open a full task creation form with all fields from the Kanban New Task Form Fields field set. |
| **Inline Field Editing** | Edit picklist, date, number, text, and checkbox fields directly on task cards without opening a separate form. |
| **Side Task Panel** | Click the pencil icon (View Edit Panel) on a task card to open the Side Task Panel with tabs: Details, Schedule, Time, Checklist, Files, Subtasks, Chatter, Notes, and Repeat. |

### Filtering and Presets

| Feature | Description |
| --- | --- |
| **Task Filters** | Nine built-in task filters including All Tasks, My Tasks, Active Tasks, Completed Tasks, Milestone Tasks, Task Status, Sprint, Owner, and My Work. |
| **Project Filters** | Eight project-level filters (Global Kanban only) including My Projects, All Projects, Account, Project Status, and Project Type. |
| **Presets** | Save your current filter and view configuration as a named preset. Quickly switch between saved views. |
| **Share Presets** | Share saved presets with team members so everyone can use the same curated board configurations. |

![Screenshot of the Share Presets feature in the Global Kanban Presets dropdown showing sharing options](https://klient.com/wp-content/uploads/2026/06/global-kanban-r3-share-presets-dialog-kanban-views.png)

### Card Display and Configuration

| Feature | Description |
| --- | --- |
| **Configurable Card Fields** | Card content is driven by field sets on the Klient Task object. Global and Project Kanban each use their own field set. |
| **Assignee Avatars** | Task cards display profile photos of assigned resources for quick visual identification. |
| **Currency Formatting** | Currency fields on cards are formatted according to the org's currency settings. |
| **Project Color Indicator** | Each card shows a color stripe matching its parent project for easy cross-project scanning. |
| **Column Headers with Task Counts** | Each column header displays the grouping field label and the number of tasks in that column. |

## Documentation

The following documentation is available for Global Kanban:

- **Quick Start Guide** — Get started in 5 minutes
- **Feature Reference Guide** — Comprehensive documentation
- **Admin Guide** — Setup, permissions, and troubleshooting
