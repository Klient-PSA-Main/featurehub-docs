---
title: "Global Kanban - Feature Reference"
type: "Feature Reference"
feature: "Global Kanban"
category: "Project Management"
published: "2026-06-06"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000093BZKAY"
keywords: "Global Kanban, Kanban board, task management, drag-and-drop, filters, presets, side task panel, field sets, Salesforce PSA, cross-project, card display, Group By, Sort By, hide columns, column visibility, hidden columns, assignee filter, filter by assignee, WBS parent task picker, parent task"
---

# Global Kanban - Feature Reference

> Comprehensive documentation for all Global Kanban capabilities organized by category, covering Board Core, Task Management, View Configuration, Filtering, Presets, and Card Display.

*Feature Reference · [Global Kanban](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000093BZKAY)*

---

Feature Reference

# Global Kanban

Comprehensive documentation for all Global Kanban capabilities organized by category, covering board navigation, task management, view configuration, filtering, presets, and card customization.

Board Core and Navigation

[1.1 Global Kanban Board](#feature-1-1) [1.2 Project Kanban Board](#feature-1-2) [1.3 New Tab Dropdown Menu](#feature-1-3) [1.4 Kanban Board Tab](#feature-1-4)

Task Management

[2.1 Quick Add Task Bar](#feature-2-1) [2.2 Create New Task Form](#feature-2-2) [2.3 Drag-and-Drop Between Columns](#feature-2-3) [2.4 Move Task to New Parent](#feature-2-4) [2.5 Side Task Panel](#feature-2-5) [2.6 Inline Field Editing](#feature-2-6) [2.7 Delete Task](#feature-2-7) [2.8 Parent Task Picker](#feature-2-8)

View Configuration

[3.1 Group By Dropdown](#feature-3-1) [3.2 Sort By Dropdown](#feature-3-2) [3.3 Sort Order](#feature-3-3) [3.4 Compact View Toggle](#feature-3-4) [3.5 Hide Empty Columns Toggle](#feature-3-5) [3.6 Search / Find Bar](#feature-3-6) [3.7 Column Headers with Task Counts](#feature-3-7) [3.8 Load More](#feature-3-8) [3.9 Hide Columns](#feature-3-9) [3.10 Hide Column from Header](#feature-3-10) [3.11 Hide Columns Coachmark](#feature-3-11) [3.12 Hidden Column Behavior](#feature-3-12)

Filtering System

[4.1 Standard Task Filters](#feature-4-1) [4.2 Standard Project Filters](#feature-4-2) [4.3 Custom Filters](#feature-4-3) [4.4 Filter Logic](#feature-4-4) [4.5 NONE Column](#feature-4-5) [4.6 Assignee Filter](#feature-4-6)

Presets System

[5.1 Save / Save As Preset](#feature-5-1) [5.2 Rename / Delete Preset](#feature-5-2) [5.3 Share Presets](#feature-5-3) [5.4 Preset Coachmark](#feature-5-4)

Card Display and Customization

[6.1 Assignee Display](#feature-6-1) [6.2 Currency Formatting](#feature-6-2) [6.3 Percent Complete Labels](#feature-6-3) [6.4 Project Color](#feature-6-4) [6.5 Card Fields (Field Set Driven)](#feature-6-5)

---

## 1. Board Core and Navigation

### 1.1 Global Kanban Board

Cross-project task view accessible from the Klient PM app, displaying all tasks from all projects on a single visual board.

#### What it does

Displays tasks from every project in your org on one Kanban board. Tasks are organized into columns based on the active **Group By** field, giving you a unified view of work across all projects.

#### Who it's for

Project Managers, Team Leads, and Resource Managers who need visibility across multiple projects simultaneously.

#### Why use it

Eliminates the need to open each project individually. Spot bottlenecks, reassign work, and track progress across your entire portfolio from a single screen.

![Annotated screenshot of the complete Global Kanban interface showing toolbar, columns, cards, quick add bar, and filter controls](https://klient.com/wp-content/uploads/2026/06/global-kanban-f1-full-interface-toolbar-overview-scaled.png)

#### How to Use It

1. Open the **App Launcher** and select **Klient PM**.
2. Click the **Global Kanban** tab in the navigation bar.
3. The board loads with tasks organized into columns based on the default **Group By** field.
4. Use the toolbar controls to filter, sort, and customize your view.

#### Tips

- The Global Kanban has its own card field set separate from the Project Kanban. Admins can configure each independently.
- Use **Project Filters** to narrow down which projects appear on the board.
- Save your preferred configuration as a **Preset** to quickly return to it later.

### 1.2 Project Kanban Board

Single-project Kanban view launched from a Quick Action button on the project record page.

#### What it does

Opens a Kanban board scoped to a single project. Shows only the tasks belonging to that project, organized into columns by the active **Group By** field.

#### Who it's for

Project Managers and team members working within a specific project who want a visual task board for that project only.

#### Why use it

Provides a focused Kanban view without cross-project noise. Ideal for sprint planning, daily standups, and project-specific task management.

![Screenshot showing the Kanban quick action button on a Klient Project record page launching the Project Kanban view](https://klient.com/wp-content/uploads/2026/06/global-kanban-f2-project-kanban-quick-action-button-scaled.png)

#### How to Use It

1. Navigate to a **Project (Krow__Project__c)** record page.
2. Click the **Kanban** Quick Action button in the action bar.
3. The Project Kanban board opens, showing only tasks for that project.

#### Tips

- The Project Kanban uses the **Project Kanban Card Fields (Krow__K_ProjectTaskBoard_Fields)** field set, which is separate from the Global Kanban card field set.
- Project-level filters are not available on the Project Kanban since it is already scoped to a single project.

### 1.3 New Tab Dropdown Menu

Navigation dropdown that opens other Klient workspaces in a new browser tab.

#### What it does

Provides a dropdown menu on the Kanban toolbar that lets you quickly navigate to other Klient workspaces. Each selection opens in a new browser tab.

#### Who it's for

All Klient users who need to move between different workspaces while keeping their Kanban board open.

#### Why use it

Saves time by eliminating the need to navigate through the App Launcher. Keep your Kanban open while accessing other tools.

#### How to Use It

1. Click the **New Tab** dropdown icon on the Kanban toolbar.
2. Select from: **Global Workspace**, **Resource Planner**, **Create New Project**, **Project Workspace**, **Global Kanban**, **Project Resource Planner**, or **Project Status Report**.
3. The selected workspace opens in a new browser tab.

#### Tips

- Project-specific options require a project context to be available.

### 1.4 Kanban Board Tab

Dedicated tab in the Klient PM app labeled "Global Kanban" for direct access.

#### What it does

Provides a persistent tab in the Klient PM navigation bar. Clicking it loads the Global Kanban board directly.

#### Who it's for

All Klient PM users who need regular access to the cross-project Kanban board.

#### Why use it

One-click access to the Global Kanban from anywhere within the Klient PM app.

#### How to Use It

1. Open the **Klient PM** app.
2. Click the **Global Kanban** tab in the navigation bar.

#### Tips

- If the tab is not visible, ask your administrator to add it to the Klient PM app navigation.

---

## 2. Task Management

### 2.1 Quick Add Task Bar

Fast task creation input at the top of the board.

#### What it does

Provides a text input at the top of the Kanban board for rapid task creation. Type a task name and press Enter to instantly create a new task.

#### Who it's for

Project Managers and team members who need to capture tasks quickly during meetings.

#### Why use it

Minimizes friction for task creation. Capture ideas as fast as you can type, then refine details later.

![Screenshot of the Quick Add task input bar at the top of the Kanban board with placeholder text](https://klient.com/wp-content/uploads/2026/06/global-kanban-f3-quick-add-bar-fast-task-creation.png)

#### How to Use It

1. Click the **Quick Add** input bar at the top of the board.
2. Type the task name.
3. Press Enter to create the task.
4. The new task card appears on the board.

#### Tips

- Quick Add creates a task with only the name. Use the **Side Task Panel** or **inline editing** to add details.
- The task is created with default field values.

### 2.2 Create New Task Form

Full task creation form accessed via the + icon in a column header.

#### What it does

Opens a complete task creation form via the **+** icon in a column header. Fields are controlled by the **Kanban New Task Form Fields (Krow__K_ProjectTaskBoard_Add)** field set.

#### Who it's for

Users who need to create a task with multiple fields populated from the start.

#### Why use it

Fill in dates, status, role, and estimated hours in a single step.

#### How to Use It

1. Hover over a column header to reveal the **+** icon.
2. Click the **+** icon to open the form.
3. Fill in the available fields.
4. Click **Save** to create the task.

#### Tips

- The grouping field value is automatically set based on the column.
- Admins customize fields by editing the **Kanban New Task Form Fields (Krow__K_ProjectTaskBoard_Add)** field set.
- The **Parent Task** field opens the current project’s work breakdown structure as a tree — see 2.8 Parent Task Picker (WBS Tree).

### 2.3 Drag-and-Drop Between Columns

Move a task card to a different column to update the grouping field value.

#### What it does

Drag a task card from one column to another. The grouping field value updates automatically to match the destination column.

#### Who it's for

All Kanban users who need to update task status, priority, or other grouping fields quickly.

#### Why use it

The fastest way to update a grouping value. Visual and intuitive for standups and sprint reviews.

#### How to Use It

1. Click and hold a task card.
2. Drag it to the target column.
3. Release. The grouping field updates automatically.

#### Tips

- The updated field depends on the active **Group By** selection.
- Works with both picklist and lookup grouping fields.

### 2.4 Move Task to New Parent

Change a task parent in the project hierarchy using the Move Task icon.

#### What it does

Change a task position in the work breakdown structure via the **Move Task** icon. Reassign to a different parent or make it top-level.

#### Who it's for

Project Managers reorganizing task hierarchy.

#### Why use it

Reorganize project structure without navigating away from the board.

#### How to Use It

1. Click the **Move Task** icon on the card.
2. Select the new parent task or top-level.
3. Confirm the move.

### 2.5 Side Task Panel

Click a task card to open a detail panel with tabs for comprehensive task management.

#### What it does

Opens a side panel with tabbed access to: **Details**, **Schedule**, **Time**, **Checklist**, **Files**, **Subtasks**, **Chatter**, **Notes**, and **Repeat**.

#### Who it's for

All Kanban users who need detailed task information without leaving the board.

#### Why use it

Access everything about a task in one place. Edit fields, log time, manage checklists, attach files, and collaborate.

![Screenshot of the Side Task Panel displaying the Details tab with editable fields opened by clicking a Kanban card](https://klient.com/wp-content/uploads/2026/06/global-kanban-f5-side-task-panel-details-tab.png)

#### How to Use It

1. Click any task card on the board.
2. The **Side Task Panel** opens on the right.
3. Navigate between tabs as needed.
4. Click outside or close to dismiss.

### 2.6 Inline Field Editing

Click directly on card fields to edit them without opening the Side Task Panel.

#### What it does

Direct editing of fields on task cards. Supports picklist, date, number, text, and checkbox fields.

#### Who it's for

All users needing quick field updates without opening a detail view.

#### Why use it

Fastest way to update individual fields during board reviews.

### 2.7 Delete Task

Delete a task from the Side Task Panel, with restrictions to prevent data loss.

#### What it does

Permanently deletes a task. Tasks with timesheet entries cannot be deleted. Only the task owner or administrator can delete.

#### Who it's for

Task owners and administrators removing unneeded tasks.

#### Why use it

Keep your board clean. Built-in restrictions protect tasks with logged time.

### 2.8 Parent Task Picker (WBS Tree)

Choose a task's parent from a searchable tree of the current project's work breakdown structure.

#### What it does

Replaces the open parent-task lookup with a picker that opens the current project's work breakdown structure as an expandable tree. Only tasks belonging to that project can be selected as a parent.

#### Who it's for

Project Managers and team members creating tasks directly from the board.

#### Why use it

Prevents selecting a parent from an unrelated project, and shows where the new task will sit in the hierarchy at the moment you choose.

![The create-task dialog with a Parent Task picker scoped to the current project's work breakdown structure](https://klient.com/wp-content/uploads/2026/07/project-kanban-parent-picker-scaled.png)

#### How to Use It

1. Open the **Create New Task** form from a column header (see 2.2).
2. Click the **Select a parent task…** field to open the tree.
3. Type in **Filter this project's tasks…** to narrow the list.
4. Expand branches and click a task to select it as the parent.
5. Use the **✕** in the field to clear the selection.

#### Tips

- The tree is scoped to the current project — tasks from other projects never appear.
- The field is read-only by design; a parent is chosen from the tree rather than typed.
- To re-parent a task that already exists, use 2.4 Move Task to New Parent instead.

---

## 3. View Configuration

### 3.1 Group By Dropdown

Select which field determines the board columns.

#### What it does

Controls which field organizes tasks into columns. Options come from the **Kanban Grouping Options (Krow__Kanban_Grouping_Options)** field set.

#### Who it's for

All Kanban users wanting different task organization views.

#### Why use it

Group by status for workflows, by priority for triage, by sprint for iterations, or by owner for workload.

![Screenshot of the Kanban Settings dropdown showing Group By, Sort By, and Sort Order select menus with available options](https://klient.com/wp-content/uploads/2026/06/global-kanban-f6-settings-group-sort-order-menus.png)

### 3.2 Sort By Dropdown

Choose which field orders cards within each column.

#### What it does

Controls card order within columns. Options come from the **Kanban Sorting Fields (Krow__K_ProjectTaskBoard_SortFields)** field set.

#### Who it's for

Users who want to prioritize card order within columns.

#### Why use it

Surface important cards at the top by due date, priority, or hours logged.

### 3.3 Sort Order

Toggle between ascending and descending order.

### 3.4 Compact View Toggle

Reduce card height to show more tasks per column. This toggle is unavailable while every column is hidden.

![Toggle Options dropdown on the Global Kanban showing Compact View, Hide Empty Columns, and the Hide Columns panel with a count badge, Show all and Hide all links, a search box, and the column checkbox list with task counts](https://klient.com/wp-content/uploads/2026/08/global-kanban-f17-toggle-options-hide-columns-panel.png)

### 3.5 Hide Empty Columns Toggle

Hide columns with no tasks to save horizontal space. It only affects columns that have no tasks — to hide a column that still contains cards, use 3.9 Hide Columns. This toggle is unavailable while every column is hidden.

### 3.6 Search / Find Bar

Text search across visible cards on the board.

### 3.7 Column Headers with Task Counts

Each column shows its label and task count.

### 3.8 Load More

Load additional cards beyond the initial 25-per-column limit.

### 3.9 Hide Columns

Hide specific columns — including columns that contain cards — and restore them at any time.

#### What it does

Adds a **Hide Columns** section inside **Toggle Options** listing every column as a checkbox with its task count, plus **Show all** and **Hide all** shortcuts and a search box. Unlike 3.5 Hide Empty Columns, it can hide a column that still holds tasks.

#### Who it's for

Anyone working a wide board who only needs a subset of the workflow stages in view.

#### Why use it

Narrows a crowded board to the stages that matter without deleting, reordering, or re-grouping anything. The choice is remembered with the Preset.

![Kanban board showing the control used to hide and restore specific columns, with a column hidden from view](https://klient.com/wp-content/uploads/2026/07/global-kanban-hide-columns-scaled.png)

#### How to Use It

1. Open **Toggle Options** from the board toolbar.
2. Click **Hide Columns** to expand the panel.
3. Use **Search columns…** to find a column in a long list.
4. Select a column's checkbox to hide it; clear the checkbox to bring it back.
5. Use **Hide all** or **Show all** to change every column at once.

#### Tips

- A count beside the **Hide Columns** heading shows how many columns are currently hidden.
- Hidden columns are saved as part of the Preset, so the layout returns when you reload or reopen it (see 5.1 Save / Save As Preset).
- A column already hidden by **Hide Empty Columns** shows as checked but cannot be changed here — that toggle controls it.
- Each column can also be hidden directly from its header — see 3.10.
- Hiding a column changes more than what you see; see 3.12 for how search, counts, and drag-and-drop behave.

### 3.10 Hide Column from Column Header

Each column header carries a hide icon, tooltipped **Hide Column**, that hides that single column without opening Toggle Options. Restore it from the **Hide Columns** panel (3.9).

![Two Kanban column headers showing the eye-slash hide icon beside the add-task icon, with the Hide Column tooltip displayed](https://klient.com/wp-content/uploads/2026/08/global-kanban-f18-column-header-hide-icon.png)

### 3.11 Hide Columns Coachmark

A first-run coachmark titled **New: Hide Columns** points to Toggle Options and explains that hidden columns can be restored at any time. It carries a **Don't show again** option and can be dismissed with the close button.

### 3.12 Hidden Column Behavior

A hidden column is treated as absent from the board rather than merely invisible: its tasks are excluded from board search results and from board-wide task counts, and it cannot receive a dragged card. Nothing is deleted — restoring the column brings it back with its cards unchanged.

Hide every column and the board is replaced by an **All columns are hidden** message explaining that every column has been hidden on this view, with a **Show all columns** button to bring them straight back. While in that state the **Compact View** and **Hide Empty Columns** toggles are unavailable, since there is nothing left for them to act on.

![Global Kanban showing the All columns are hidden empty state with the message that every column has been hidden on this view and a Show all columns button](https://klient.com/wp-content/uploads/2026/08/global-kanban-f19-all-columns-hidden-empty-state.png)

---

## 4. Filtering System

### 4.1 Standard Task Filters

![Screenshot of the Task Filter dropdown expanded showing All Tasks, My Tasks, Active Tasks, Completed, and custom filters](https://klient.com/wp-content/uploads/2026/06/global-kanban-f8-task-filter-dropdown-standard-options.png)

### 4.2 Standard Project Filters (Global Kanban Only)

![Screenshot of the Project Filter dropdown showing My Projects, All Projects, By Account, By Status, and custom filters](https://klient.com/wp-content/uploads/2026/06/global-kanban-f9-project-filter-dropdown-global-kanban.png)

### 4.3 Custom Filters

### 4.4 Filter Logic

### 4.5 NONE Column

### 4.6 Assignee Filter

Filter the board to one or more assignees from a searchable picker.

#### What it does

Adds an **Assignees** control to the board toolbar. Selecting one or more people narrows the board to their tasks. The control shows their avatars and a count while the filter is active, and filtering is applied server-side.

#### Who it's for

Managers reviewing one person's workload, and team members isolating their own tasks.

#### Why use it

Answers "what is this person working on?" across the board without building a custom filter or leaving the Kanban.

![Global Kanban Assignees filter panel open showing a selected assignee, the search box, and the full assignee list](https://klient.com/wp-content/uploads/2026/08/global-kanban-f14-assignee-filter-panel-scaled.png)

#### How to Use It

1. Click **Assignees** in the board toolbar.
2. Use **Search assignees…** to find a person.
3. Select one or more people; chosen names collect under **Selected** at the top of the panel.
4. Deselect a person to drop them from the filter, or use **Clear all** at the foot of the panel to remove every selection.
5. The **✕** on the **Assignees** control clears the filter without opening the panel.

#### Tips

- More than one assignee can be active at once — the board shows tasks for everyone selected.
- A task matches when a selected person is either its **owner** or a **task-assignment contributor** — the same people drawn as avatars on the card.
- The list of available people is built from existing task assignments, task owners, and the project's resources, so it reflects who is actually on the work.
- Available on both the Global Kanban and the Project Kanban. On the Global Kanban the list comes from your project resources and the filter matches tasks created in the last 12 months.
- This filters the board. It is unrelated to 6.1 Assignee Display, which controls how assignees are drawn on the cards.
- Combines with the filters in 4.1-4.4 and is saved with the Preset.

---

## 5. Presets System

### 5.1 Save / Save As Preset

![Screenshot of the Presets dropdown menu showing saved presets list and action buttons](https://klient.com/wp-content/uploads/2026/06/global-kanban-f10-presets-dropdown-save-rename-share.png)

### 5.2 Rename / Delete Preset

### 5.3 Share Presets

![Screenshot of the Share Preset interface allowing users to share their saved Kanban preset with other team members](https://klient.com/wp-content/uploads/2026/06/global-kanban-f11-share-presets-ui-kanban-views-team.png)

### 5.4 Preset Coachmark

![Screenshot of the Preset Coachmark popup showing Create your first preset message with Learn how link](https://klient.com/wp-content/uploads/2026/06/global-kanban-f13-preset-coachmark-guided-walkthrough.png)

---

## 6. Card Display and Customization

### 6.1 Assignee Display

![Close-up screenshot of a Kanban task card showing assigned resource avatars, project color stripe, and percent complete](https://klient.com/wp-content/uploads/2026/06/global-kanban-f12-kanban-card-assignee-avatars-project-color.png)

### 6.2 Currency Formatting

### 6.3 Percent Complete Labels

### 6.4 Project Color

### 6.5 Card Fields (Field Set Driven)
