---
title: "Project Workspace - Feature Reference"
type: "Feature Reference"
feature: "Project Workspace"
category: "Project Management"
published: "2026-10-14"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008xXZKAY"
keywords: "project workspace, feature reference, global workspace, grid view, timeline, gantt, assignment view, task management, inline editing, drag and drop, bulk operations, resource assignment, presets, column configuration, keyboard shortcuts, export, baselines, critical path, dependencies, milestones, task indicators"
---

# Project Workspace - Feature Reference

> Comprehensive documentation for all 28 Project Workspace capabilities organized by category, including workspace views, task management, resource assignment, presets, toolbar, keyboard shortcuts, data export, and advance

*Feature Reference · [Project Workspace](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008xXZKAY)*

---

Feature Reference

# Project Workspace

Comprehensive documentation for all Project Workspace capabilities organized by category.

Workspace Views and Navigation

[1.1 Global Workspace](#feature-1-1) [1.2 Project Workspace](#feature-1-2) [1.3 Grid View](#feature-1-3) [1.4 Timeline/Gantt View](#feature-1-4) [1.5 Assignment View](#feature-1-5)

Task Management

[2.1 Task Creation and Hierarchy](#feature-2-1) [2.2 Inline Task Editing](#feature-2-2) [2.3 Task Side Panel](#feature-2-3) [2.4 Task Drag-and-Drop](#feature-2-4) [2.5 Bulk Operations](#feature-2-5)

Resource and Assignment Management

[3.1 Resource Assignment](#feature-3-1)

Presets and Customization

[4.1 Presets](#feature-4-1) [4.2 Column Configuration and Field Sets](#feature-4-2) [4.3 Themes and Skins](#feature-4-3)

Menu Bar and Toolbar

[5.1 Toggle Options](#feature-5-1) [5.2 Full Screen Mode](#feature-5-2) [5.3 Search](#feature-5-3) [5.4 Right-Click Context Menu](#feature-5-4) [5.5 Expand/Collapse All](#feature-5-5) [5.6 Column Header Right-Click Menu](#feature-5-6)

Keyboard and Productivity

[6.1 Keyboard Shortcuts](#feature-6-1) [6.2 Copy-Paste](#feature-6-2)

Data and Export

[7.1 Filters and Predefined Views](#feature-7-1) [7.2 Export](#feature-7-2)

Advanced Project Tracking

[8.1 Baselines](#feature-8-1) [8.2 Critical Path and Slack Time](#feature-8-2) [8.3 Dependencies and Milestones](#feature-8-3) [8.4 Task Indicators](#feature-8-4) [8.5 Predecessors Column](#feature-8-5)

---

## 1. Workspace Views and Navigation

### 1.1 Global Workspace

The multi-project workspace that displays all your Klient Projects in a single interactive view with drill-down navigation.

#### What it does

Displays all projects you have access to in a single grid with Gantt timeline. Drill into any project to see its tasks, then navigate back to the full portfolio view.

#### Who it's for

Project Managers, PMOs, Portfolio Managers, and Delivery Leaders who manage multiple projects.

#### Why use it

See your entire project portfolio at a glance without opening individual project records. Compare project timelines, check status across projects, and quickly drill into any project that needs attention.

![Screenshot of the Global Workspace displaying multiple projects in a sortable grid with Gantt timeline bars, status indicators, and the workspace toolbar](https://klient.com/wp-content/uploads/2026/07/project-workspace-global-workspace-multi-project-gantt-scaled.png)

#### How to Use It

1. Open the **App Launcher** and search for **Global Workspace**
2. The grid displays all projects with configurable columns (see 4.2 Column Configuration)
3. Click any project name to drill into the Project Workspace for that project
4. Click the **backward arrow** in the top-left corner to return to the full project list
5. The workspace remembers your last drill-down state across sessions

#### Tips

- The Global Workspace tab is accessible from the Klient PSA app navigation
- Project-level columns are controlled by the **GWorkspace Project Columns** (Krow__GWorkspace_Project_Columns) field set
- Use presets to save your preferred column layout and filters (see 4.1 Presets)

---

### 1.2 Project Workspace

The single-project workspace showing tasks, timeline, and assignments for one specific project.

#### What it does

Displays all tasks for a single project in a grid with an adjacent Gantt timeline. Provides inline editing, task creation, resource assignment, and all workspace features focused on one project.

#### Who it's for

Project Managers and team members working on a specific project.

#### Why use it

Manage all aspects of a project — tasks, schedule, resources, and progress — from a single screen without navigating between records.

![Screenshot of the Project Workspace with a task grid on the left showing WBS hierarchy and a Gantt timeline on the right showing task bars and dependencies](https://klient.com/wp-content/uploads/2026/07/project-workspace-single-project-grid-gantt-scaled.png)

#### How to Use It

1. From the Global Workspace, click a project name to drill in
2. Or navigate to a Klient Project record — the workspace may be embedded on the page
3. The left panel shows the task grid; the right panel shows the Gantt timeline
4. Use the view switchers in the toolbar to change between Grid, Timeline, and Assignment views

---

### 1.3 Grid View

The customizable task grid with sortable columns, WBS numbering, and inline editing.

#### What it does

Displays project tasks in a tabular format with configurable columns. Supports inline editing, sorting, WBS numbering, and hierarchical task display with expand/collapse.

#### Who it's for

All workspace users who need to view and edit task data.

#### Why use it

Quickly scan and update task information across many tasks simultaneously. The grid provides spreadsheet-like efficiency while maintaining Salesforce data integrity.

![Screenshot of the Grid View showing task rows with WBS numbers, sortable column headers, and an inline field being edited with the green checkmark save indicator](https://klient.com/wp-content/uploads/2026/07/project-workspace-grid-view-columns-inline-edit-scaled.png)

#### How to Use It

1. The Grid View is the default left panel in the workspace
2. Click any column header to sort ascending/descending
3. Click any cell to edit the value inline
4. Use the WBS column to understand task hierarchy (e.g., 1.1, 1.1.1, 1.2)
5. Click the expand/collapse arrows to show or hide subtasks
6. Right-click column headers for additional options (see 5.6 Column Header Right-Click Menu)

#### Tips

- Columns are controlled by field sets — ask your administrator to add fields you need (see 4.2 Column Configuration)
- Double-click Rich Text Area fields to open the full editor
- The progress percentage can be double-clicked to update directly

---

### 1.4 Timeline/Gantt View

The visual scheduling view showing task bars on a timeline with dependencies, milestones, and progress.

#### What it does

Displays tasks as horizontal bars on a timeline. Shows task duration, progress percentage, dependency lines, milestones, and baselines. Supports drag-to-reschedule and drag-to-create-dependencies.

#### Who it's for

Project Managers who need to visualize and adjust project schedules.

#### Why use it

See the project schedule at a glance. Identify overlaps, gaps, and dependencies visually. Reschedule tasks by dragging, and create task links directly on the timeline.

![Screenshot of the Gantt timeline with colored task bars showing progress fill, dashed dependency lines between tasks, and diamond-shaped milestone markers](https://klient.com/wp-content/uploads/2026/07/project-workspace-timeline-dependencies-milestones-scaled.png)

#### How to Use It

1. The Timeline appears as the right panel alongside the Grid View
2. Scroll horizontally to navigate the timeline
3. Task bars show duration (length) and progress (filled portion)
4. Drag a task bar horizontally to reschedule it
5. Drag from the end of one task bar to another to create a dependency (see 8.3 Dependencies)
6. Use toolbar toggles to show/hide Baseline, Critical Path, Slack Time, and Milestones (see 5.1 Toggle Options)

#### Visual Elements

- **Regular task:** Solid bar showing duration and progress fill
- **Grouping task:** Summary bar spanning all child tasks
- **Milestone:** Diamond shape marking a key date with no duration
- **Milestone with payment:** Diamond with a distinct payment indicator
- Color coding reflects task priority and status

---

### 1.5 Assignment View

The resource allocation grid showing hours per task across team members.

#### What it does

Replaces the timeline with a resource grid showing team members as columns and tasks as rows. Each cell shows allocated hours. Create and edit Project Assignments (PA) directly in this view.

#### Who it's for

Project Managers and Resource Managers who need to plan and adjust resource allocation.

#### Why use it

Visualize resource distribution across tasks. Identify over-allocated or under-utilized team members. Adjust hours directly without navigating to individual assignment records.

![Screenshot of the Assignment View with team member names as column headers, task names as rows, hours in cells, and totals at the bottom of each resource column](https://klient.com/wp-content/uploads/2026/07/project-workspace-assignment-view-resource-hours-scaled.png)

#### How to Use It

1. Switch to Assignment View using the view toggle in the toolbar [XXX - Verify exact toggle location]
2. Team members appear as column headers; tasks appear as rows
3. Click an empty cell to create a new Project Assignment with the specified hours
4. Click an existing cell to edit the allocated hours
5. Totals appear at the bottom of each resource column
6. Switch back to Grid or Timeline view at any time

#### Tips

- Assignment View creates and modifies Project Assignment (Krow__Project_Resources__c) records
- Use this view to check for over-allocation before committing schedules

---

## 2. Task Management

### 2.1 Task Creation and Hierarchy

Create tasks inline and build your Work Breakdown Structure (WBS) with indent/outdent controls.

#### What it does

Create new tasks directly in the grid without opening a separate form. Organize tasks into a hierarchy using indent and outdent controls. WBS numbers update automatically.

#### Who it's for

Project Managers building or maintaining project plans.

#### Why use it

Build and reorganize project plans quickly without leaving the workspace.

![Screenshot showing the blue Create a new Task input row at the bottom of the grid, with a task hierarchy above displaying WBS numbers](https://klient.com/wp-content/uploads/2026/07/project-workspace-task-creation-inline-row-wbs.png)

#### How to Use It

1. Click the blue **Create a new Task** row at the bottom
2. Type the task name and press Enter
3. The **Billable** field inherits the project's Billable setting
4. Press Shift+Right Arrow to indent (make subtask)
5. Press Shift+Left Arrow to outdent (promote)
6. Shift+Enter creates a sibling task; Ctrl+Enter creates a subtask

---

### 2.2 Inline Task Editing

Edit task fields directly in the grid with auto-save for Rich Text Area fields.

#### What it does

Click any cell to edit the field value in place. Supports standard fields, picklists, dates, lookups, and Rich Text Areas. RTA fields open a full editor on double-click and auto-save when closed.

#### Who it's for

All workspace users who need to update task data.

#### Why use it

Update multiple fields across many tasks without opening individual task records.

![Screenshot of the grid view with a field being edited inline, showing the green checkmark save indicator and a Rich Text Area field opened in the expanded editor](https://klient.com/wp-content/uploads/2026/07/project-workspace-inline-editing-rta-editor-scaled.png)

#### How to Use It

1. Click any editable cell to start editing
2. Press Enter or click away to save
3. A green checkmark icon confirms the save
4. Double-click RTA fields for the full content editor (auto-saves)
5. Double-click progress percentage to update it directly

#### Tips

- Date fields such as Start Date and Due Date include a **Today** button in the date picker, letting you jump straight to the current date instead of navigating the calendar. The same shortcut is available in the Mass Update dialog when updating dates in bulk (see 2.5 Bulk Operations).

#### Parent and Subtask Status Behavior

- When you update the status of a parent task, it may affect subtask statuses
- When all subtasks reach a certain status, the parent status updates accordingly
- [XXX - Verify exact parent/subtask status inheritance rules]

---

### 2.3 Task Side Panel

Quick access to task details, time entries, and custom tabs from within the workspace.

**Note:** The Task Side Panel is documented as a standalone feature. For complete documentation, see the Task Side Panel Feature Reference.

#### What it does

Opens a sliding panel showing detailed information about the selected task with tabs for details, time entries, and custom content.

#### Who it's for

All workspace users who need to view or edit detailed task information.

#### Why use it

Access full task details without navigating away from the workspace.

![Screenshot of the workspace with the Task Side Panel open on the right side, showing the Details tab with task fields](https://klient.com/wp-content/uploads/2026/07/project-workspace-task-side-panel-scaled.png)

#### How to Use It

1. Click the pencil icon on a task row to open the Task Side Panel [XXX - Verify exact trigger icon]
2. The panel slides in from the right with tabs
3. Use the Details tab to view and edit task fields
4. Fields shown are controlled by the **Task Details** (Krow__Task_Details) field set

---

### 2.4 Task Drag-and-Drop

Reorder tasks, move them between groups, and reschedule by dragging on the timeline.

#### What it does

Drag task rows in the grid to reorder or move them under different parent tasks. Drag task bars on the timeline to change their start and end dates.

#### Who it's for

Project Managers who need to reorganize or reschedule tasks.

#### Why use it

Visually reorganize your project plan by dragging instead of manually editing fields.

![Screenshot showing a task row being dragged with a visual drop indicator, and a task bar being dragged on the Gantt timeline](https://klient.com/wp-content/uploads/2026/07/project-workspace-drag-reorder-reschedule-scaled.png)

#### How to Use It

**Grid Reorder:** Click and hold a task row, drag it up or down, drop onto another task to make it a subtask. WBS numbers update automatically.

**Timeline Reschedule:** Click and hold a task bar, drag left (earlier) or right (later), release to set new dates. Connected dependencies may shift downstream tasks.

---

### 2.5 Bulk Operations

Select multiple tasks and perform actions on all of them at once.

#### What it does

Multi-select tasks using Shift+Click (range) or Ctrl+Click (individual), then apply bulk actions like delete, indent, outdent, update status, or assign resources.

#### Who it's for

Project Managers performing large-scale plan changes.

#### Why use it

Update dozens of tasks in one action instead of editing them one by one.

#### How to Use It

1. Shift+Click to select a range of consecutive tasks
2. Ctrl+Click to add individual tasks to your selection
3. Right-click the selection to open the context menu (see 5.4)
4. Choose the bulk action: Choose Assignee, Indent, Outdent, Update Status, or Delete Tasks

---

## 3. Resource and Assignment Management

### 3.1 Resource Assignment

Assign team members to tasks via the Choose Assignee modal, avatar drag-and-drop, and email notifications.

#### What it does

Assign resources using the Choose Assignee dialog. Drag team member avatars to assign. Send email notifications to newly assigned team members. Create and edit Project Assignments from the Assignment View.

#### Who it's for

Project Managers and Resource Managers.

#### Why use it

Assign resources quickly without leaving the workspace. Email notifications keep the team informed.

![Screenshot showing the Choose Assignee modal with available team members and the avatar drag-and-drop interaction](https://klient.com/wp-content/uploads/2026/07/project-workspace-choose-assignee-modal-scaled.png)

#### How to Use It

**Choose Assignee Modal:** Select tasks, right-click → Choose Assignee, select assignees, confirm.

**Avatar Drag-and-Drop:** Drag a team member avatar onto a task row to assign them.

**Email Notifications:** Check the notify option when assigning to send an email.

---

## 4. Presets and Customization

### 4.1 Presets

Save and share workspace view configurations including columns, sort order, and display options.

**Note:** Presets are documented as a standalone feature. For complete documentation, see the Presets Feature Reference.

![Screenshot of the preset dropdown menu showing saved presets with personal and shared labels](https://klient.com/wp-content/uploads/2026/07/project-workspace-preset-dropdown-scaled.png)

#### How to Use It

1. Configure your workspace as desired
2. Click the **Presets** menu in the toolbar
3. Select **Save as New Preset** and name it
4. To load a preset, click it in the Presets menu

---

### 4.2 Column Configuration and Field Sets

Control which columns are visible through field sets and the column picker.

![Screenshot of the Klient PSA column configuration menu with the Other Task Columns submenu expanded, showing the full list of available task columns with checkmarks beside the ones currently displayed in the grid](https://klient.com/wp-content/uploads/2026/07/project-workspace-column-configuration-menu-scaled.png)

#### Administrator Field Set Configuration

- **Grid Columns** (Krow__Grid_Columns) on Klient Task
- **Task Details** (Krow__Task_Details) on Klient Task
- **GWorkspace Project Columns** (Krow__GWorkspace_Project_Columns) on Klient Project

---

### 4.3 Themes and Skins

Visual customization including dark theme for the workspace.

#### How to Use It

1. Access theme settings from the workspace toolbar [XXX - Verify exact location]
2. Select your preferred theme (light or dark)
3. The theme applies immediately and persists across sessions

---

## 5. Menu Bar and Toolbar

### 5.1 Toggle Options

Show or hide timeline overlays for Baseline, Critical Path, Slack Time, Milestones, Task Indicators, and Dependencies.

![Screenshot of the workspace toolbar with toggle buttons for Timeline Status, Baseline, Critical Path, Slack Time, Milestones, Task Indicators, and Hide Dependencies](https://klient.com/wp-content/uploads/2026/07/project-workspace-toolbar-toggle-options-scaled.png)

#### Available Toggles

- **Timeline Status** — show status colors on task bars
- **Baseline** — show each task’s Planned Start Date and Planned Due Date as a bar beneath the task (Set as Baseline fills these dates; available when the timeline is shown, not in the Global Workspace)
- **Critical Path** — highlight the longest chain of dependent tasks
- **Slack Time** — show available float on non-critical tasks
- **Milestone view** — toggle milestone marker visibility
- **Task Indicators** — show status badges and icons
- **Hide Dependencies** — show or hide dependency lines

---

### 5.2 Full Screen Mode

Press F11 or click the Full Screen toggle to maximize the workspace to the full browser window.

---

### 5.3 Search

Find tasks by name or WBS number. Type in the search field in the toolbar to filter matching tasks.

---

### 5.4 Right-Click Context Menu

Right-click a task row in the grid or in the timeline to open a menu of task actions. The items shown depend on the task and on what is selected. The menu is not available in read-only mode. On the project’s top row and in the Global Workspace, most items are not offered.

![Screenshot of the task right-click context menu showing Add Task Above, Add Task Below, Choose Assignee, Move Task, Copy Task(s), Paste Task(s), Outdent, Update Status, Mass Update Projects & Tasks Name, Delete Task, and Shortcut Legends](https://klient.com/wp-content/uploads/2026/07/project-workspace-right-click-context-menu.png)

#### Context Menu Actions

- **Subtasks** — expand the task’s subtasks One Level, Two Levels, or All Levels (only on tasks that have subtasks; unavailable while a task filter is applied)
- **Add Task Above / Add Task Below** — insert a new task next to this one
- **Choose Assignee** — open the Choose Assignees dialog
- **Move Task** — pick a new parent for this task in the Move dialog; the task becomes its last subtask (unavailable while a column sort is applied or when Display Assigned Tasks Only is enabled)
- **Project Import Wizard** — open the Project Import Wizard from this task
- **Copy Task(s) / Paste Task(s)** — Paste Task(s) appears only after you copy tasks
- **Indent / Outdent** — for a single task, Indent needs a task above it at the same level and Outdent is not offered on top-level tasks; both are unavailable while a column sort is applied
- **Update Status** — set Status (Krow__Status__c) on the selected tasks, up to 15 at a time
- **Mass Update [column name]** — update the column you right-clicked; offered on most editable columns, but not on WBS, Status, Assignees, Predecessors, Task Indicators, Task Start Date, Task Due Date, Task Constraint Date, or read-only, formula, lookup, and rich-text columns
- **Delete Task / Delete Tasks**
- **Shortcut Legends** — show the keyboard shortcuts

With several tasks selected, Subtasks, Move Task, and Project Import Wizard are hidden. In Resource View, Add Task Above/Below, Move Task, Paste Task(s), Indent, and Outdent are hidden.

#### Toolbar Actions Menu

The **Actions** menu in the toolbar holds task and project actions, including some that are not in the right-click menu. Choose Assignee, Delete, Indent, and Outdent act on the selected tasks and need at least one selected task.

- **Choose Assignee**
- **Create Baseline** (see 8.1 Baselines)
- **Delete Tasks (Delete)**
- **Indent Tasks (Shift + Right Arrow) / Outdent Tasks (Shift + Left Arrow)** — unavailable while a column sort is applied or when Display Assigned Tasks Only is enabled
- **Project Import Wizard**
- **Reschedule Tasks** — recalculate task dates from their dependencies (auto-scheduling)
- **Transpose Project**

In the Global Workspace the Actions menu shows only Transpose Project. In read-only mode, everything except Project Import Wizard and Reschedule Tasks is disabled.

---

### 5.6 Column Header Right-Click Menu

Right-click column headers for quick filters, column wrap, sort, hide, resize, and pin options.

![Screenshot of the right-click menu on a Klient PSA column header showing Hide, Filter with an expanded assignee submenu, the list of displayed columns with checkmarks, Predecessors, and Other Task Columns](https://klient.com/wp-content/uploads/2026/07/project-workspace-column-header-right-click-menu.png)

#### Available Options

- **Quick Filters** — filter by specific values
- **Column Wrap** — toggle text wrapping
- **Sort Ascending / Descending**
- **Hide Column**
- **Resize**
- **Pin** — pin column to the left edge

#### Tips

- The column list includes a **Predecessors** entry — enable it here to work with task dependencies directly in the grid (see 8.5 Predecessors Column).

---

## 6. Keyboard and Productivity

### 6.1 Keyboard Shortcuts

| Action | Shortcut |
| --- | --- |
| Create sibling task | Shift+Enter |
| Create subtask | Ctrl+Enter |
| Indent (make subtask) | Shift+Right Arrow |
| Outdent (promote task) | Shift+Left Arrow |
| Delete task | Delete |
| Select range | Shift+Click |
| Add to selection | Ctrl+Click |
| Full screen toggle | F11 |

---

### 6.2 Copy-Paste

Copy selected tasks with Ctrl+C and paste with Ctrl+V, choosing whether to duplicate just the task name or the task's full details — including its assignees and checklist.

#### What it does

Duplicates one or more selected tasks as new tasks. Pasting with "Paste All Task Visible Fields" also copies the source task's assignees (Task Assignments) and checklist items onto each new task. Pasting with "Paste Task Name" copies only the name.

#### Who it's for

Project Managers duplicating similar tasks or blocks of tasks without re-building assignments and checklists by hand.

#### Why use it

Save time recreating repetitive tasks — a duplicated task keeps the same team and checklist so you don't have to manually re-add assignees or recreate checklist items on every copy.

#### How to Use It

1. Select one or more task rows in the grid (Shift+Click for a range, Ctrl+Click for individual rows)
2. Press Ctrl+C to copy
3. Select the destination row and press Ctrl+V to paste
4. Choose a paste mode from the dialog: **Paste All Task Visible Fields** or **Paste Task Name**
5. With multiple rows selected, each pasted task receives its own respective source task's assignees and checklist — nothing is mixed up between rows

#### What Gets Copied with "Paste All Task Visible Fields"

- **Assignees** — the same Task Assignments as the source, reusing each assignee's existing Project Resource and preserving that assignee's allocated hours so the original distribution is kept; the owner flag is taken from the source rather than auto-promoting the first assignee; schedule records (TAS) generate automatically when the pasted task has dates
- **Checklist items** — the same items in the same order, always created unchecked regardless of the source's completion state
- **Visible fields** — any other field that is a visible grid column, including Estimated Hours if shown

**Not copied:** logged time (timesheet actuals) is never duplicated onto the pasted task.

---

## 7. Data and Export

### 7.1 Filters and Predefined Views

**Note:** Filters are documented as a standalone feature. See the Project Task Filters Feature Reference for complete documentation.

![Screenshot of the filter dropdown menu showing All Tasks, Completed, Milestone, Active, Sprints, My Tasks, My Work, and Owner](https://klient.com/wp-content/uploads/2026/07/project-workspace-filter-dropdown-views-scaled.png)

#### Predefined Filters

- All Tasks
- Completed Tasks
- Milestone Tasks
- Active Tasks
- Task Status
- Sprints
- My Tasks
- My Work
- Owner

---

### 7.2 Export

Export workspace data as CSV, PDF, PNG, or MS Project format.

![Screenshot of the Export button dropdown showing CSV, PDF, PNG, and MS Project options](https://klient.com/wp-content/uploads/2026/07/project-workspace-export-dropdown-formats-scaled.png)

#### How to Use It

1. Configure your workspace view
2. Click **Export** in the toolbar
3. Choose: **CSV** (grid data), **PDF** (visual layout), **MS Project** (XML)

#### Tips

- CSV only includes visible columns from your current preset
- The **Allow Export** custom setting must be enabled by your administrator

---

## 8. Advanced Project Tracking

### 8.1 Baselines

Create project baselines and compare actual progress against the planned schedule. Open the **Actions** menu in the toolbar, click **Create Baseline**, enter a Description, and optionally check **Set as Baseline** to mark it as the project’s baseline (this clears Set as Baseline on the project’s other baselines). Checking it also copies each task’s current Start Date and Due Date into its Planned Start Date (Krow__Planned_Start_Date__c) and Planned Due Date (Krow__Planned_Due_Date__c). Then turn on **Baseline** in **Toggle Options** to show those Planned dates as a bar beneath each task. Create Baseline is not available in the Global Workspace or in read-only mode.

---

### 8.2 Critical Path and Slack Time

Critical Path highlights the longest chain of dependent tasks that determines the project end date. Slack Time shows how much a non-critical task can slip without affecting the project end date. Toggle both via toolbar toggles.

---

### 8.3 Dependencies and Milestones

Create task dependencies from the timeline and track key milestones with visual markers.

![Screenshot of the timeline showing dependency lines connecting task bars, a milestone diamond, and a milestone with payment marker](https://klient.com/wp-content/uploads/2026/07/project-workspace-timeline-dependencies-milestones-scaled.png)

#### How to Use It

**Create Dependencies:** Hover over a task bar, drag from the connector circle at the end to another task bar to create a finish-to-start dependency.

**Milestones:** Diamond shapes appear for zero-duration tasks. Milestones with payments show a distinct indicator. Toggle visibility via toolbar.

---

### 8.4 Task Indicators

Visual status badges, color coding for priority and status, and progress tracking on task bars. Toggle Task Indicators on/off via the toolbar. [XXX - Verify exact color mapping and available indicator types]

#### Chatter Indicator

A **Chatter** icon appears in the Task Indicators column for any task with at least one Chatter post or comment (automated field-tracking posts don't count). Hover over it for the tooltip **"Task has Chatter Post/Comment"**; click it to open the task's side panel directly to the Chatter tab. In the column, it sits between the attachment icon and the checklist icon.

---

### 8.5 Predecessors Column

Add and edit task dependencies directly in the grid using a validated WBS+type shorthand, without leaving the Grid View.

#### What it does

Surfaces the **Predecessors** column in the grid's column chooser (it existed before but was off by default and easy to miss) and replaces its raw-WBS text box with a validated inline editor. Type comma-separated `WBS+type` tokens — e.g. `3FS, 5SS` — to link the current task to predecessor tasks 3 (Finish-to-Start) and 5 (Start-to-Start).

#### Who it's for

Project Managers who want to view and manage task dependencies directly in the grid, without opening the Predecessor tab on each task's side panel.

#### Why use it

Manage dependencies for many tasks at a glance, in the same grid where you already manage WBS and scheduling — instead of opening the side panel one task at a time.

![Screenshot of the Workspace grid's Predecessors column showing two examples: task 3.2 with a single predecessor "3.1FS", and task 3.3 with two comma-separated predecessors "3.1FS,3.2SS", with the Gantt timeline showing the resulting dependency arrow](https://klient.com/wp-content/uploads/2026/09/project-workspace-predecessors-column-wbs-type-editor-2-scaled.png)

#### How to Use It

1. Right-click any column header and enable **Predecessors** from the column list (see 5.6 Column Header Right-Click Menu) — it is not shown by default.
2. Click a task's Predecessors cell and type one or more tokens separated by commas: the predecessor's **WBS number** immediately followed by a two-letter **type code** — `FS` (Finish-to-Start), `SS` (Start-to-Start), `FF` (Finish-to-Finish), or `SF` (Start-to-Finish). Omit the type to default to `FS` (e.g. `3` is treated as `3FS`). The screenshot above shows both cases: one task with a single predecessor (`3.1FS`) and another with two (`3.1FS,3.2SS`).
3. Start typing a WBS number to get matching-task autocomplete suggestions.
4. Press Enter or click away to save. Your entries are compared to the task's existing links by task and type: new entries create links, removed entries delete them, and changing only the type updates the existing link, keeping its lag.

#### Validation

If any token references an unknown WBS number, uses an invalid type code, references the task itself, or would create a circular dependency, a toast notification reports the problem (for example, **"Invalid entry ... - use WBS or WBS+type (e.g. "3FS")"**) and the cell stays open so you can fix it — nothing is saved until every token is valid.

You can list the same predecessor more than once with different types, e.g. `3FS, 3FF`. Listing the same WBS with the same type twice (`3FS, 3FS`, or `3, 3FS`, since a bare WBS means FS) is reported the same way (**"... is entered more than once - the same WBS can only be listed once per link type"**).

#### Tips

- This column edits WBS and dependency type only. **Lag** is still set on the Predecessor tab of the task's side panel (see the Task Side Panel Feature Reference) and is preserved when you edit a task's predecessors from this column.
- **Tasks with children (subtasks) cannot be linked from this column yet** — the backend does not yet support dependencies on parent tasks, so this is blocked here to avoid links that would silently disappear on reload. Use the Predecessor tab for those tasks in the meantime.
- In the **Global view** (see 1.1 Global Workspace) the column shows each task's predecessors, numbered within its own project, but is read-only. Open the project to edit them.

---

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Global Workspace | Views | Browse and drill into all projects |
| 1.2 | Project Workspace | Views | Manage a single project |
| 1.3 | Grid View | Views | Customizable task grid |
| 1.4 | Timeline/Gantt View | Views | Visual scheduling |
| 1.5 | Assignment View | Views | Resource allocation hours |
| 2.1 | Task Creation | Tasks | Create tasks and build WBS |
| 2.2 | Inline Editing | Tasks | Edit fields directly in grid |
| 2.3 | Task Side Panel | Tasks | Full task details |
| 2.4 | Drag-and-Drop | Tasks | Reorder and reschedule |
| 2.5 | Bulk Operations | Tasks | Mass actions |
| 3.1 | Resource Assignment | Resources | Assign team members |
| 4.1 | Presets | Customization | Save view configurations |
| 4.2 | Column Configuration | Customization | Control visible columns |
| 4.3 | Themes and Skins | Customization | Dark theme |
| 5.1 | Toggle Options | Toolbar | Timeline overlays |
| 5.2 | Full Screen | Toolbar | Maximize workspace |
| 5.3 | Search | Toolbar | Find tasks |
| 5.4 | Right-Click Menu | Toolbar | Task actions; also lists the Actions menu |
| 5.5 | Expand/Collapse | Toolbar | Toggle hierarchy |
| 5.6 | Column Header Menu | Toolbar | Quick filters, wrap, sort |
| 6.1 | Keyboard Shortcuts | Productivity | All shortcuts |
| 6.2 | Copy-Paste | Productivity | Duplicate tasks with assignees & checklist |
| 7.1 | Filters | Data | Filter by criteria |
| 7.2 | Export | Data | CSV, PDF, PNG, MS Project |
| 8.1 | Baselines | Tracking | Compare planned vs actual |
| 8.2 | Critical Path | Tracking | Schedule-critical tasks |
| 8.3 | Dependencies | Tracking | Link tasks, milestones |
| 8.4 | Task Indicators | Tracking | Visual status badges |
| 8.5 | Predecessors Column | Tracking | Edit dependencies inline via WBS+type |

**Total Features: 29**
