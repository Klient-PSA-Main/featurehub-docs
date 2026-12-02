---
title: "Project and Task Filters"
type: "Help Article"
feature: ""
category: ""
published: "2026-10-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000090yTKAQ"
keywords: "filter tasks, task filters, kanban filter, filter by field, custom filter conditions, checkbox filter, formula field filter, filter logic, parent task hidden, sibling tasks, see parent of my task, assigned tasks with parent, My Work filter, task filter hides parent"
---

# Project and Task Filters

> Learn how to filter projects and tasks in Klient PSA using standard filters, custom conditions, filter logic, and relative dates across Workspace and Kanban views.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000090yTKAQ)*

---

##### Table Of Contents

- [Overview](#overview)

  - [Good to Know](#good-to-know)

- [Task Filtering](#task-filtering)

  - [Task Filter Panel](#task-filter-panel)
  - [Filter by Owner](#filter-by-owner-task)
  - [Standard Task Filters](#standard-task-filters)
  - [Custom Task Filter Conditions](#custom-task-conditions)
  - [Save and Manage Custom Task Filters](#save-manage-task-filters)

- [Project Filtering](#project-filtering)

  - [Project Filter Panel](#project-filter-panel)
  - [Filter by Owner](#filter-by-owner-project)
  - [Standard Project Filters](#standard-project-filters)
  - [Custom Project Filter Conditions](#custom-project-conditions)

- [Building Filter Conditions](#filter-conditions)

  - [Operators by Field Type](#operators)
  - [Value Input Types](#value-inputs)
  - [Relative Date Options](#relative-dates)
  - [Filter Logic](#filter-logic)

- [Cross-Interface Behavior](#cross-interface)
- [Related Articles](#related-articles)

---

# Overview

Filters determine which records are displayed in a Klient PSA interface based on specified criteria. You can use predefined standard filters for common views, or build custom filters with field-level conditions and logic for precise control over what you see.

There are two types of filters:

- **Task filters** control which tasks are visible. Available on Project Workspace, Global Workspace, Project Kanban, and Global Kanban.
- **Project filters** control which projects are visible. Available on Global Workspace and Global Kanban.

Filters work alongside [Presets](https://krowsoftware.my.site.com/featurehub/article-viewer?urlName=presets). A preset can include a saved filter as part of its configuration, along with column layout, sort order, and other view settings.

​

## Good to Know

- Custom filters you create are personal — only visible to you. To share a view with others, save the filter as part of a [preset](https://krowsoftware.my.site.com/featurehub/article-viewer?urlName=presets) and share the preset.
- Task filters created in the Project Workspace are automatically available in the Global Workspace, and vice-versa. The same applies between Project Kanban and Global Kanban.
- Standard filters and custom filters can be combined — select a standard filter, then apply custom conditions on top.
- A task filter shows only the tasks that match it. A parent task and its other subtasks are hidden when they do not match, so a matching subtask appears on its own under its project. To see a task with its parent and the tasks beside it, switch the **Task Filter** to **All Tasks** and expand the parent task. Saving both views as [presets](https://krowsoftware.my.site.com/featurehub/article-viewer?urlName=presets) lets you switch between them in one click.
- The **Parent View** option in the Global Workspace does not bring parent tasks back under a task filter. It places projects that have a Parent Project under that project.
- Filter configurations are stored in the Klient Filter Settings (`Krow__Klient_Filter_Settings__c`) object, one record per saved filter per user.
- When a custom filter used in a preset is deleted, the preset detects this and falls back to default filter settings while preserving other configurations.

​

---

# Task Filtering

Task filters let you narrow down which tasks appear in your view — by ownership, status, sprint, assignee, or any field on the task record. You can use a standard filter for common scenarios or build a custom filter with precise field-level conditions and logic.

## Task Filter Panel

The task filter panel is a docked panel that opens on the right side of the screen. It provides a **Filter by Owner** section at the top and custom filter conditions below.

To open the task filter panel, click **New** or **Edit** from the Task Filter dropdown in the toolbar. The panel is available on Project Workspace, Global Workspace, Project Kanban, and Global Kanban.

​

## Filter by Owner

The Filter by Owner section provides four quick-access options for scoping task visibility based on your relationship to the tasks:

| Option | What It Shows |
| --- | --- |
| **All Tasks** (default) | No ownership restriction. Shows all tasks you have access to. |
| **Owned by Me** | Tasks where you are the Task Owner (OwnerId matches your user). |
| **Assigned to Me** | Tasks where you are listed as a Task Assignee via Task Assignment (`Krow__Task_Assignment__c`) records. |
| **Owned or Assigned to Me** | Combines both: shows tasks you own OR are assigned to. |

​

**Important:** "My Tasks" (in the standard filter dropdown) only shows tasks you own. If you've been added to a task by someone else but aren't the owner, use **Assigned to Me** or **Owned or Assigned to Me** instead.

​

## Standard Task Filters

Nine predefined task filters are available from the Task Filter dropdown for one-click filtering:

| Filter | What It Shows |
| --- | --- |
| **All Tasks** | All tasks with no filter applied (default). |
| **Completed Tasks** | Tasks with Status = Completed. |
| **Milestone Tasks** | Tasks with Milestone = TRUE. |
| **Active Tasks** | Tasks with Status not equal to Completed. |
| **Task Status** | Opens a dialog to select one or more specific status values. |
| **Sprints** | Opens a dialog to select one or more specific sprint values. |
| **My Work** | Tasks assigned to you that are not completed, from active (non-complete) projects. |
| **Owner** | Opens a modal to select one or more specific task owners. |
| **My Tasks** | Tasks where you are the Task Owner. |

​

Some standard filters (Task Status, Sprints) open a modal dialog where you select values and click **Display Task** to apply. Others apply immediately when selected.

​

## Custom Task Filter Conditions

For filtering beyond what standard filters offer, you can build custom conditions using the Field + Operator + Value pattern:

1. Open the task filter panel.
2. Click **Add Filter** to create a new condition row.
3. Select a **Field** from the dropdown (shows all fields you have read access to on the Task object).
4. Select an **Operator** (options vary by field type — see [Operators by Field Type](#operators)).
5. Enter a **Value** (input adapts to field type — see [Value Input Types](#value-inputs)).
6. To add more conditions, first save the current filter, then reopen the panel and click **Add Filter**.
7. Optionally, click **Add Filter Logic** to combine conditions with AND/OR (see [Filter Logic](#filter-logic)).
8. Click **Save** to apply.

Additional actions in the panel: **Remove All** removes all condition rows at once. **Remove** (next to the logic area) removes the filter logic formula.

​

## Save and Manage Custom Task Filters

**Save a New Filter:**

1. Configure your filter conditions and logic.
2. Click **Save** in the filter panel.
3. Enter a name in the popup dialog.
4. Click **Save** — the filter now appears in the dropdown.

**Save As (Create a Copy):** Select an existing saved filter, click **Save As**, enter a new name, and click **Save**.

**Rename:** Select the saved filter, click **Rename**, enter the new name, and click **Save**.

**Delete:** Select the saved filter, click **Delete**, and confirm when prompted.

​

---

# Project Filtering

Project filters let you control which projects appear across your Global views — by ownership, status, type, account, or any field on the project record. Like task filters, you can use a standard filter for quick scoping or build a custom filter with specific conditions.

## Project Filter Panel

The project filter panel works like the task filter panel but scopes to project-level filtering. It is only available on Global views (Global Workspace, Global Kanban) since project-level views already show a single project.

To open the project filter panel, click the Project Filter dropdown in the toolbar.

​

## Filter by Owner

Project ownership filtering is simpler than task ownership — projects do not have an assignment model:

| Option | What It Shows |
| --- | --- |
| **All Projects** (default) | No ownership restriction. |
| **Owned By Me** | Only projects where you are the Project Owner. |

​

## Standard Project Filters

Eight predefined project filters are available from the Project Filter dropdown:

| Filter | What It Shows |
| --- | --- |
| **All Projects** | All projects except Archived (default). |
| **My Projects** | Projects you own or are assigned to (excludes Archived). |
| **Archive Projects** | Only archived projects. |
| **Template Projects** | Only template projects. |
| **By Project** | Opens a dialog to manually select specific projects (excludes Archived). |
| **Project Status** | Opens a dialog to select one or more project status values. |
| **Project Type** | Opens a dialog to select one or more project type values. |
| **Account** | Opens a dialog to search and select by Account. |

​

## Custom Project Filter Conditions

Custom project filters use the same condition builder as task filters — Field + Operator + Value. All operators, value types, and filter logic described in [Building Filter Conditions](#filter-conditions) apply equally to project filters.

Saving and managing custom project filters follows the same workflow as task filters (Save, Save As, Rename, Delete). Project filters are stored separately from task filters.

​

---

# Building Filter Conditions

The following sections apply to both task and project custom filter conditions.

​

## Operators by Field Type

Available operators depend on the type of the selected field:

| Field Type | Available Operators |
| --- | --- |
| **Text / String / Formula** | Equals, Not Equals To, Contains, Not Contains |
| **Number / Currency / Percent** | Equals, Not Equals To, Less Than, Greater Than, Less Than Equals To, Greater Than Equals To |
| **Date / Date-Time** | Equals, Not Equals To, Less Than (earlier than), Greater Than (later than), Less Than Equals To, Greater Than Equals To |
| **Picklist** | Equals, Not Equals To |
| **Multi-Select Picklist** | Equals, Not Equals To, Contains (INCLUDES), Not Contains (EXCLUDES) |
| **Checkbox / Boolean** | Equals, Not Equals To (values: True or False) |

​

## Value Input Types

The value input adapts based on the selected field type:

| Field Type | Input Control |
| --- | --- |
| **Text / String / Formula** | Free text input. |
| **Lookup** | Record ID input. Paste the Salesforce record ID from the record's URL. |
| **Number / Percentage / Currency** | Numeric input. |
| **Date / Date-Time** | Date picker with a toggle to switch to [Relative Dates](#relative-dates). |
| **Picklist** | Dropdown with available picklist values. |
| **Multi-Select Picklist** | Multi-select dropdown — select one or more values. |
| **Checkbox / Boolean** | True or False dropdown. |
| **Null / Empty** | To filter for null values: select a field, choose Equals, and leave the Value field empty. |

​

## Relative Date Options

When filtering by a Date or Date-Time field, you can toggle between a fixed date and a relative date. Relative dates automatically adjust over time — for example, THIS WEEK always refers to the current week.

To use relative dates: add a filter condition with a Date field, then toggle from **Date** to **Relative Date** using the radio buttons, and select an option from the dropdown.

​

| Level | Options |
| --- | --- |
| **Day** | TODAY, YESTERDAY, TOMORROW |
| **Week** | LAST WEEK, THIS WEEK, NEXT WEEK |
| **Month** | LAST MONTH, THIS MONTH, NEXT MONTH |
| **Quarter** | LAST QUARTER, THIS QUARTER, NEXT QUARTER |
| **Year** | LAST YEAR, THIS YEAR, NEXT YEAR |
| **Fiscal Quarter** | LAST FISCAL QUARTER, THIS FISCAL QUARTER, NEXT FISCAL QUARTER |
| **Fiscal Year** | LAST FISCAL YEAR, THIS FISCAL YEAR, NEXT FISCAL YEAR |

​

## Filter Logic

When you have multiple filter conditions, filter logic controls how they combine. By default, all conditions use AND (all must match). With custom logic, you can use OR, parentheses, and complex combinations.

To add filter logic:

1. Add two or more filter conditions.
2. Click **Add Filter Logic**.
3. Enter a formula using condition numbers in curly brackets.
4. Click **Save** to apply.

**Examples:**

- `{1} AND {2}` — Both conditions must match.
- `{1} OR {2}` — Either condition can match.
- `{1} AND ({2} OR {3})` — First must match, plus either second or third.
- `({1} OR {2}) AND ({3} OR {4})` — Groups with parentheses.

​

**Tips:**

- All defined conditions must be referenced in the logic formula. If you have 3 conditions but only reference two, you will see an error.
- Parentheses are respected — elements inside parentheses are evaluated first.
- Avoid mutually exclusive conditions (e.g., Status Equals Active AND Status Equals Completed returns nothing).

​

---

# Cross-Interface Behavior

Custom filters are shared across related interfaces within the same filter type:

- **Workspace:** Task filters created in the Project Workspace are automatically available in the Global Workspace, and vice-versa.
- **Kanban:** Task filters created in the Project Kanban are automatically available in the Global Kanban, and vice-versa.

This sharing is within your own account — filters are not shared between users. Only task filters are shared cross-interface. Project filters are specific to Global views.

​

---

# Related Articles

[Presets](https://krowsoftware.my.site.com/featurehub/article-viewer?urlName=presets)

[Filters and Presets](https://krowsoftware.my.site.com/featurehub/article-viewer?urlName=Filters-and-Presets)

[Project Workspace](https://krowsoftware.my.site.com/featurehub/article-viewer?urlName=New-Project-Workspace-Overview)

[Global Workspace](https://krowsoftware.my.site.com/featurehub/article-viewer?urlName=Global-Workspace-Overview)

[Global Kanban](https://krowsoftware.my.site.com/featurehub/article-viewer?urlName=Global-Kanban-Overview)

[Project Kanban](https://krowsoftware.my.site.com/featurehub/article-viewer?urlName=Project-Kanban-Overview)

[Resource Planner](https://krowsoftware.my.site.com/featurehub/article-viewer?urlName=Resource-Planner-Overview)

​
