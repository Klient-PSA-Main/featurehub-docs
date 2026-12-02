---
title: "Project and Task Filters - Quick Start Guide"
type: "Quick Start Guide"
feature: "Project and Task Filters"
category: "Other"
published: "2026-03-16"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008wd7KAA"
keywords: "Salesforce PSA task filters, project filtering Salesforce, quick start guide, Klient PSA filters"
---

# Project and Task Filters - Quick Start Guide

> Learn how to filter tasks and projects across Workspace and Kanban views. Apply standard filters, build custom conditions, and save filters for reuse in 5 minutes.

*Quick Start Guide · [Project and Task Filters](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008wd7KAA)*

---

Quick Start Guide

# Project and Task Filters

Learn how to filter tasks and projects across Workspace and Kanban views. In five minutes, you will apply standard filters, build custom conditions, and save filters for reuse.

### In This Guide

- [1. Apply a Standard Filter](#apply-standard-filter)
- [2. Create a Custom Filter](#create-custom-filter)
- [3. Combine Conditions with Filter Logic](#filter-logic)
- [4. Save a Custom Filter](#save-filter)
- [5. Manage Saved Filters](#manage-filters)
- [6. Quick Reference](#quick-reference)

---

## 1. Apply a Standard Filter

### Access Filters

1. Open the **App Launcher** (grid icon) and navigate to **Klient Workspace** or **Global Kanban**
2. Locate the filter dropdowns in the toolbar:

  - **Task Filter** — filters which tasks are visible
  - **Project Filter** — filters which projects are visible (Global Kanban and Global Workspace only)

### Apply a Task Filter

1. Click the **Task Filter** dropdown in the toolbar
2. Select a predefined filter:

  - **My Tasks** — Shows tasks where you are the Task Owner
  - **Active Tasks** — Shows tasks with a status other than Completed
  - **Completed Tasks** — Shows only tasks marked as Completed
  - **Milestone Tasks** — Shows only milestone tasks
  - **Task Status** — Opens a dialog to select specific status values
  - **Sprints** — Opens a dialog to select specific sprint values

#### Important: "My Tasks" and "Assigned to Me" are different

- **My Tasks** (standard filter menu) = tasks where you are the Task Owner
- **Assigned to Me** (Filter by Owner in the filter panel) = tasks where you are listed as a Task Assignee via Task Assignments
- **Owned or Assigned to Me** = combines both

For the complete list of all standard task and project filters, see the Feature Reference.

---

## 2. Create a Custom Filter

When standard filters are not enough, build a custom filter with specific conditions.

1. Click the **Task Filter** or **Project Filter** dropdown in the toolbar
2. Select a custom filter entry or click the filter icon to open the filter panel (docked on the right side)
3. In the **Filter by Owner** section, choose your ownership scope:

  - For tasks: **All Tasks**, **Owned by Me**, **Assigned to Me**, or **Owned or Assigned to Me**
  - For projects: **All Projects** or **Owned By Me**

4. Click **Add Filter** to create a condition row
5. Select a **Field** from the dropdown (any field you have read access to)
6. Select an **Operator**:

  - Text fields: Equals, Not Equals To, Contains, Not Contains
  - Number/Date fields: Equals, Not Equals To, Less Than, Greater Than, Less Than Equals To, Greater Than Equals To
  - Picklist fields: Equals, Not Equals To
  - Boolean fields: Equals (True or False)

7. Enter a **Value** (the input adapts to the field type: text input, picklist dropdown, date picker, or boolean dropdown)
8. Click **Save** to apply the filter

#### Tip

To filter for records with an empty field, select the field, choose Equals, and leave the Value blank.

**Note:** Filters are personal. Only you can see your saved filters. However, custom filters can be shared as part of a [preset](https://community.klientpsa.com/s/article/presets-quick-start).

---

## 3. Combine Conditions with Filter Logic

Add multiple conditions to create precise, multi-criteria views.

1. Add two or more filter conditions using **Add Filter**
2. Click **Add Filter Logic** below the conditions
3. Enter a logic formula using numbered conditions in curly brackets:

  - `{1} AND {2}` — Both conditions must match
  - `{1} OR {2}` — Either condition can match
  - `{1} AND ({2} OR {3})` — Condition 1 must match, plus either 2 or 3

4. Click **Save** to apply

#### Important

All defined filter conditions must appear at least once in your filter logic. Avoid mutually exclusive conditions (e.g., Status Equals "Active" AND Status Equals "Completed" will return no results).

---

## 4. Save a Custom Filter

Save your filter so you can re-apply it instantly without rebuilding conditions.

1. Configure your filter conditions and logic (see steps above)
2. Click **Save** in the filter panel
3. Enter a name for your filter in the popup dialog
4. Click **Save**

Your saved filter now appears in the filter dropdown for quick selection.

**Note:** While saved filters are personal and not directly shareable with other users, they can be included as part of a [preset](https://community.klientpsa.com/s/article/presets-quick-start). Presets can be shared with Project Resources, allowing teams to access the same filtered view.

---

## 5. Manage Saved Filters

### Edit a Saved Filter

1. Select the saved filter from the dropdown
2. Open the filter panel
3. Modify conditions, logic, or ownership scope
4. Click **Save** to update

### Rename a Saved Filter

1. Select the saved filter from the dropdown
2. Click **Rename** in the filter dropdown menu
3. Enter a new name and click **Save**

### Delete a Saved Filter

1. Select the saved filter from the dropdown
2. Click **Delete** in the filter dropdown menu
3. Confirm deletion

---

## 6. Quick Reference

| Action | How |
| --- | --- |
| Apply a standard filter | Click **Task Filter** or **Project Filter** dropdown → select a predefined filter |
| Open filter panel | Click the filter icon in the toolbar (docked right-side panel) |
| Add a filter condition | Click **Add Filter** → select Field, Operator, Value |
| Add filter logic | Click **Add Filter Logic** → enter formula |
| Save a custom filter | Click **Save** → enter a name → **Save** |
| Filter by relative date | Select a date field → toggle to **Relative Date** → choose option |
| Filter for empty values | Select field → **Equals** → leave Value blank |
| Edit a saved filter | Select filter → modify conditions → **Save** |
| Delete a saved filter | Select filter → **Delete** → confirm |

## Key Features

#### Standard Filters

Apply predefined filters like My Tasks, Active Tasks, or My Projects for instant one-click filtering.

#### Custom Conditions

Build precise filters using any field you have read access to, with operators tailored to each field type.

#### Filter Logic

Combine multiple conditions with AND/OR formulas and parentheses for complex, multi-criteria views.

#### Cross-Interface Availability

Filters created in Project Workspace are available in Global Workspace. Filters created in Project Kanban are available in Global Kanban.
