---
title: "Project Workspace - Quick Start Guide"
type: "Quick Start Guide"
feature: "Project Workspace"
category: "Project Management"
published: "2026-02-26"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N30000008xVxKAI"
keywords: "project workspace, quick start, getting started, Gantt chart, task grid, inline editing, keyboard shortcuts, assignment view, dependencies, workspace toolbar"
---

# Project Workspace - Quick Start Guide

> Learn how to manage projects, tasks, and resources from the Project Workspace. This guide walks you through 9 tasks to get productive quickly.

*Quick Start Guide · [Project Workspace](README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N30000008xVxKAI)*

---

Quick Start Guide

# Project Workspace

Learn how to manage projects, tasks, and resources from the Project Workspace. This guide walks you through 10 tasks to get productive quickly.

### In This Guide

- [1. Open the Project Workspace](#open-project-workspace)
- [2. Understand Visual Cues in the Timeline](#visual-cues)
- [3. Create and Organize Tasks](#create-organize-tasks)
- [4. Edit Tasks Inline](#edit-tasks-inline)
- [5. Create Dependencies from the Timeline](#create-dependencies)
- [6. Multi-Select and Right-Click Menu](#multi-select)
- [7. Use the Assignment View](#assignment-view)
- [8. Customize Your Display](#customize-display)
- [9. Use the Toolbar](#use-toolbar)
- [10. Duplicate Tasks with Copy/Paste](#duplicate-tasks)

---

## 1. Open the Project Workspace

### Access the Global Workspace

1. Click the **App Launcher** (grid icon)
2. Search for **Global Workspace**
3. Click to open the multi-project view

You will see all your Klient Projects displayed in a grid with a Gantt timeline on the right.

### Drill into a Project

1. Click any project name in the grid to drill into it
2. The workspace switches to the Project Workspace, showing that project's tasks
3. Click the **backward arrow** in the top-left to return to the full project list

**Tip:** The Global Workspace remembers your last drill-down state. If it opens showing a single project, click the backward arrow to return to the multi-project view.

![Screenshot of the Global Workspace displaying multiple projects in a grid with the backward arrow highlighted in the top-left corner for returning to the full list](https://klient.com/wp-content/uploads/2026/07/project-workspace-global-workspace-drilldown-back-arrow-scaled.png)

---

## 2. Understand Visual Cues in the Timeline

The Timeline/Gantt View uses different visual elements to represent task types:

### Task Types

- **Regular task:** A solid bar showing duration and progress. The filled portion indicates the completion percentage.
- **Grouping task (parent with subtasks):** A summary bar that spans the duration of all child tasks. It appears as a bracket or thicker bar above its subtasks.
- **Milestone:** A diamond shape marking a key date or deliverable with no duration.
- **Milestone with payment:** A diamond with a distinct indicator showing it is tied to a billing milestone.

### Color Coding

- **Priority:** Tasks display color-coded priority indicators. [XXX - Verify exact colors for each priority level]
- **Status:** Task bars use color coding to reflect the current status. [XXX - Verify exact status color mapping]
- **Progress percentage:** Visible on task bars as a filled portion. Double-click the percentage to update it directly.

![Screenshot of the Timeline view with labeled examples of a regular task bar, grouping task bracket, milestone diamond, and milestone with payment indicator](https://klient.com/wp-content/uploads/2026/07/project-workspace-timeline-dependencies-milestones-scaled.png)

---

## 3. Create and Organize Tasks

### Create a New Task

1. Click the blue **Create a new Task** row at the bottom of the task list
2. Type the task name and press Enter
3. The new task defaults to today's date
4. The **Billable** field automatically inherits the project's Billable setting

### Create a Subtask

1. Create a new task below an existing task
2. Press Shift+Right Arrow to indent it (making it a subtask)
3. The parent task automatically becomes a grouping task with a summary bar

### Organize with Drag-and-Drop

1. Click and drag a task row to move it to a new position in the list
2. Drop a task onto another task to make it a subtask (grouping)
3. Drag tasks on the timeline to reschedule their start and end dates

![Screenshot of the grid view with a blue new task input row at the bottom, and a task hierarchy showing parent tasks with indented subtasks using WBS numbering](https://klient.com/wp-content/uploads/2026/07/project-workspace-task-creation-inline-row-wbs.png)

---

## 4. Edit Tasks Inline

### Edit Standard Fields

1. Click any field in the grid to start editing
2. Make your changes and click away or press Enter to save
3. A green checkmark icon confirms the save

### Edit Rich Text Area (RTA) Fields

1. Double-click a Rich Text Area field to open the full content editor
2. Edit the content in the expanded editor
3. Changes auto-save when you close the editor

**Tip:** Use the Column Header Right-Click Menu to enable column wrap if you want to see more content in RTA columns without double-clicking.

### Update Progress Percentage

1. Double-click the progress percentage on a task
2. Enter the new value
3. The task bar on the timeline updates to reflect the new progress

### Parent and Subtask Status Behavior

When you change the status of a parent task, it affects all subtasks. When all subtasks reach a certain status, the parent status updates accordingly. [XXX - Verify exact parent/subtask status inheritance behavior]

---

## 5. Create Dependencies from the Timeline

### Link Tasks

1. Hover over a task bar in the Timeline view
2. A connector circle appears at the end of the bar
3. Click and drag from the circle to another task bar to create a finish-to-start dependency
4. A dependency line appears connecting the two tasks

The downstream task will shift if the upstream task's end date changes.

![Screenshot showing a user dragging a dependency line from the end of one task bar to the start of another task bar in the Gantt timeline](https://klient.com/wp-content/uploads/2026/07/project-workspace-create-dependency-drag-scaled.png)

---

## 6. Multi-Select and Right-Click Menu

### Select Multiple Tasks

- **Shift+Click:** Select a range of consecutive tasks
- **Ctrl+Click** (**Cmd+Click** on Mac): Add individual tasks to your selection

### Right-Click Context Menu

1. Right-click any selected task (or group of selected tasks)
2. The context menu appears with all available actions:

  - **Choose Assignee** — assign resources to selected tasks
  - **Create Baseline** — snapshot the current schedule
  - **Delete Tasks** — remove selected tasks
  - **Indent / Outdent** — adjust hierarchy level
  - **Reschedule Tasks** — move tasks to new dates
  - **Toggle Full Screen** — maximize the workspace
  - **Expand / Collapse All** — show or hide the full task tree

3. Each menu option shows its keyboard shortcut for reference

![Screenshot of the right-click context menu displayed over selected tasks, showing options like Choose Assignee, Delete Tasks, Indent, Outdent with keyboard shortcuts](https://klient.com/wp-content/uploads/2026/07/project-workspace-right-click-context-menu.png)

---

## 7. Use the Assignment View

### Switch to Assignment View

1. Click the **Assignment View** toggle in the toolbar [XXX - Verify exact button/toggle location]
2. The grid transforms to show resource columns with hours per task

### Create and Edit Project Assignments

1. Click an empty cell at the intersection of a task row and resource column
2. Enter the number of hours to allocate
3. The assignment is created automatically as a Project Assignment (PA) record
4. Edit existing hours by clicking any cell and updating the value

![Screenshot of the Assignment View with team member names as columns, task names as rows, and allocated hours in each cell with totals at the bottom](https://klient.com/wp-content/uploads/2026/07/project-workspace-assignment-view-resource-hours-scaled.png)

---

## 8. Customize Your Display

### Column Header Right-Click Menu

1. Right-click any column header in the grid
2. Choose from:

  - **Quick Filters** — filter the grid by values in this column
  - **Column Wrap** — toggle text wrapping for long content
  - **Sort** — sort ascending or descending by this column
  - **Hide Column** — remove this column from view
  - **Resize** — adjust column width
  - **Pin** — pin this column to the left so it stays visible while scrolling

### Save Your Configuration as a Preset

Once you have customized your columns, filters, and sort order, save them as a preset so you can switch back to this view anytime. For details on creating and sharing presets, see the Presets Quick Start Guide.

---

## 9. Use the Toolbar

### Toggle Options

Click the toggle icons to show or hide these timeline overlays:

- **Timeline Status** — show status colors on task bars
- **Baseline** — overlay the baseline schedule for comparison
- **Critical Path** — highlight the schedule-critical task chain
- **Slack Time** — show available slack on non-critical tasks
- **Milestones** — toggle milestone visibility
- **Task Indicators** — show status badges and icons on tasks
- **Hide Dependencies** — show or hide dependency lines

### Other Toolbar Actions

- **Search** — type to find tasks by name or WBS number
- **Expand/Collapse All** — show or hide the entire task tree hierarchy
- **Full Screen** — press F11 or click the full screen button to maximize the workspace
- **Export** — click the Export button and choose CSV, PDF, PNG, or MS Project

![Screenshot of the workspace toolbar with toggle icons for baseline, critical path, milestones, and other options, plus the search field and export dropdown](https://klient.com/wp-content/uploads/2026/07/project-workspace-toolbar-search-export.png)

---

## 10. Duplicate Tasks with Copy/Paste

### Copy a Task

1. Select one or more task rows in the grid (Shift+Click for a range, Ctrl+Click for individual rows)
2. Press Ctrl+C to copy

### Paste a Task

1. Select the destination row
2. Press Ctrl+V to paste
3. Choose a paste mode from the dialog: **Paste All Task Visible Fields** (also copies assignees with their allocated hours, plus checklist items, which are recreated unchecked) or **Paste Task Name** (name only)

**Tip:** When pasting multiple copied rows at once, each new task gets its own respective source task's assignees and checklist — nothing gets mixed up between rows.

---

## Key Features

#### Grid View

Customizable task grid with inline editing, sortable columns, and WBS numbering.

#### Timeline/Gantt View

Visual scheduling with task bars, dependency lines, milestones, and progress indicators.

#### Assignment View

Resource allocation grid showing hours per task across your team members.

#### Keyboard Shortcuts

Comprehensive shortcuts for task creation, hierarchy, selection, and navigation.

---

## Quick Reference

| Action | How |
| --- | --- |
| Open Global Workspace | **App Launcher → Global Workspace** |
| Create new task | Click blue row at bottom of task list |
| Create subtask | Press Shift+Right Arrow to indent |
| Create sibling task | Press Shift+Enter |
| Multi-select tasks | Shift+Click (range) or Ctrl+Click (individual) |
| Open right-click menu | Right-click selected task(s) |
| Create dependency | Drag from end of task bar to another task |
| Full screen | Press F11 |
| Search tasks | Type in the search field in the toolbar |
| Export data | Click **Export** → choose CSV, PDF, PNG, or MS Project |
| Quick filter column | Right-click column header → **Quick Filters** |
| Toggle column wrap | Right-click column header → **Column Wrap** |
| Duplicate a task | Select task(s), Ctrl+C, then Ctrl+V and choose a paste mode |

---

## Troubleshooting

### Common Issues

#### Issue: Global Workspace shows only one project

**Cause:** The workspace remembers your last drill-down state from a previous session.

**Solution:**

1. Look for the **backward arrow** in the top-left corner of the workspace
2. Click it to return to the full multi-project view

#### Issue: Cannot see all columns in the grid

**Cause:** Columns are controlled by field sets and presets. Your current preset may not include the columns you need.

**Solution:**

1. Right-click any column header and check available columns
2. Contact your administrator to add fields to the Grid Columns field set if needed
3. Save your changes as a preset for quick access

#### Issue: Workspace shows an error on a large project

**Cause:** Projects with more than 1,000 tasks may cause loading delays.

**Solution:**

1. Apply a filter (e.g., Active Tasks, My Tasks) to reduce the visible task count
2. Use predefined filters or create a custom filter with your preset
