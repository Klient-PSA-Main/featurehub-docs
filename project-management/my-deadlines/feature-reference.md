---
title: "My Deadlines - Feature Reference"
type: "Feature Reference"
feature: "My Deadlines"
category: "Project Management"
published: "2026-11-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AB8fKAG"
keywords: "My Deadlines, task deadlines, deadline management, task filtering, Salesforce PSA, project tasks, Klient PSA, column picker, presets"
---

# My Deadlines - Feature Reference

> Complete baseline reference for the My Deadlines personal task workspace in Klient PSA — pill navigation, configurable task grid, quick-add, filters, presets, and calendar view.

*Feature Reference · [My Deadlines](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AB8fKAG)*

---

Feature Reference

# My Deadlines

Complete reference for every capability in the My Deadlines personal task workspace — pill navigation, the Ready to Work pill, the configurable task grid, quick-add, search, the task detail panel, bulk actions, standard and custom filters, presets and preset sharing, and calendar view with task details, time off and holidays.

**What is My Deadlines?** My Deadlines is a personal workspace that gathers every task assigned to you into one place, organized by due date. Open it from the **App Launcher** → search **My Deadlines**. When the page loads, it opens on the **Today** pill so you see what is due now first.

Navigation & Overview

[1.1 Pill Navigation](#feature-1-1) [1.2 Ready to Work](#feature-1-2)

Task Grid

[2.1 Task Table](#feature-2-1) [2.2 Column Picker](#feature-2-2) [2.3 Row Actions](#feature-2-3) [2.4 Assigned Column](#feature-2-4)

Task Management

[3.1 Quick-Add Task](#feature-3-1) [3.2 Search Tasks](#feature-3-2) [3.3 Task Detail Panel](#feature-3-3) [3.4 Bulk Actions](#feature-3-4) [3.5 Refresh](#feature-3-5)

Filters & Presets

[4.1 Standard Filters](#feature-4-1) [4.2 Custom Filters](#feature-4-2) [4.3 Project Column Filter](#feature-4-3) [4.4 Presets](#feature-4-4) [4.5 Preset Sharing](#feature-4-5)

Calendar View

[5.1 Calendar View](#feature-5-1) [5.2 PTO & Holidays](#feature-5-2) [5.3 Task Details](#feature-5-3)

---

## 1. Navigation & Overview

### 1.1 Pill Navigation

Color-coded pills filter the task list by due-date bucket, each showing a live count badge.

#### What it does

Displays eight interactive pills at the top of the page: **All**, **No Due Date**, **Overdue**, **Today**, **This Week**, **Next Week**, **Later**, and **Ready to Work** (see 1.2). Each pill shows a live count of matching tasks, and the active pill is highlighted. The page opens on the **Today** pill by default.

#### Who it's for

All users who want to focus on tasks by urgency or timeline.

#### Why use it

Instantly surface the tasks that need attention now — overdue items, today's work, or upcoming deadlines — without manually configuring date filters.

![My Deadlines pill row showing All, No Due Date, Overdue, Today, This Week, Next Week and Later with count badges](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000011L5Bh&d=%2Fa%2FN300000PxeHZ%2FX5yXwrQVB_3Qjlp0ui5vw2vEeaFzhsGljH.Xdyv1h1k&asPdf=false)

Pill navigation bar showing the due-date filter pills with task count badges

#### How to Use It

1. Click any pill to filter the task list to that time bucket.
2. Click **All** to return to the full unfiltered list.

#### How the buckets are defined

- **No Due Date** — tasks with no due date set.
- **Overdue** — due date before today.
- **Today** — due today.
- **This Week** — due between today and the end of the current week.
- **Next Week** — due during the following week.
- **Later** — due after next week.

**All** combines the six due-date buckets. **Ready to Work** is based on predecessors, not due dates, so it is not part of **All**.

#### Tips

- The count on each pill updates live as tasks are created, completed, or their due dates change.
- My Deadlines opens on **Today** each session unless a Preset sets a different starting view.

### 1.2 Ready to Work

A pill that lists the tasks you can start now, because every task they depend on is done.

#### What it does

The **Ready to Work** pill, the last pill in the row, shows your assigned tasks that have at least one predecessor and whose predecessors all meet their relation type. It shows a live count like the other pills. On this pill only, two extra columns, **Predecessor** and **Relation Type**, show what each task was waiting on.

#### Who it's for

Team members working on projects with task dependencies, and managers who want to see what their team can pick up next.

#### Why use it

See which dependent tasks are unblocked without opening each task or checking its predecessors by hand.

![My Deadlines on the Ready to Work pill listing five Smile - Manufacturing & Commissioning tasks, each with its predecessors and relation types (Finish-to-Start, Start-to-Start, Finish-to-Finish, Start-to-Finish), and +1 more on Project Closure Meeting](https://klient.com/wp-content/uploads/2026/10/my-deadlines-ready-to-work-pill-predecessor-columns-scaled.png)

#### How to Use It

1. Click the **Ready to Work** pill.
2. Read the **Predecessor** and **Relation Type** columns: each predecessor is on its own line, sorted by name.
3. If a task has more than three predecessors, click **+N more** to open the **All predecessors** list.
4. Click the info icon on the **Relation Type** header to see what each relation type means.

#### When a task is ready

- **Finish-to-Start** — the task can't start until the predecessor is finished. The predecessor must be **Completed**.
- **Finish-to-Finish** — the task can't finish until the predecessor is finished. The predecessor must be **Completed**.
- **Start-to-Start** — the task can't start until the predecessor has started. The predecessor must be **In Progress** or **Completed**.
- **Start-to-Finish** — the task can't finish until the predecessor has started. The predecessor must be **In Progress** or **Completed**.
- A **Canceled** predecessor never holds a task back.
- Every predecessor must be satisfied for the task to appear.

#### What is not listed

- Tasks with no predecessors. They appear on the due-date pills only.
- Completed and canceled tasks, unless your filter asks for them.
- Project phases are ignored as predecessors, so a task whose only predecessors are phases is not listed.

#### Tips

- Ready to Work works with search, the project column filter, standard and custom filters, presets, Manager View, and Calendar View, which then shows only the ready tasks' due dates.
- The **Predecessor** and **Relation Type** columns can be resized but not removed, sorted, or saved in a preset.
- A predecessor you don't have access to shows as **Restricted task**. It still counts when deciding whether the task is ready.
- If nothing is ready, the pill shows: *Nothing is ready yet — tasks show here once their predecessors are done.*

## 2. Task Grid

### 2.1 Task Table

The main grid displaying tasks matching the active pill and filter, with sortable columns.

#### What it does

Displays tasks in a table with locked columns (**Select checkbox**, **Actions**, **Task Name**, **Assigned**) plus configurable columns in between. All column headers are sortable. In the **All** pill view, a **Due Section** column groups tasks by time bucket.

#### Who it's for

All users who need to see and sort task details in a structured list.

#### Why use it

See all relevant task information in one place, sorted and organized to match your workflow.

#### How to Use It

1. Click any column header to sort by that field; click again to reverse the sort direction.
2. Click a task name or the edit icon to open its details.

#### Tips

- **Priority** and **Status** appear as color-coded badges; the **Due Date** is color-coded too (for example, overdue dates show in red).
- In the **All** pill, a **Due Section** column appears to show each task's time bucket, and sorting on it follows the natural bucket order (No Due Date, Overdue, Today, This Week, Next Week, Later).

### 2.2 Column Picker

A popover for toggling which fields appear in the task table, backed by the My Deadline Columns FieldSet.

#### What it does

Opens a **Columns** popover via the gear icon in the toolbar. Displays checkboxes for available fields. The default field list is: **Priority**, **Status**, **Project**, **Start Date**, **Due Date**, **Percent Complete**, **Estimated Hours**, **Total Hours Logged**, **Sprint**, **Task Type**, and **Milestone**. The available field list is controlled by the My Deadline Columns (`Krow__My_Deadline_Columns`) FieldSet on the Task object — admins can add fields post-deployment.

#### Who it's for

All users who want to customize which task details are visible in the table.

#### Why use it

Show only the fields relevant to your current work; reduce visual noise and focus on what matters.

![My Deadlines Columns popover with checkboxes for Priority, Status, Project, Start Date, Due Date and other configurable fields](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000011KzuI&d=%2Fa%2FN300000PxeJB%2FKiBkgovpyuaCt025BwAwuXrH.b_8.ygNksbCRqmuTQk&asPdf=false)

Column Picker popover showing available columns with checkboxes and Apply button

#### How to Use It

1. Click the gear icon (**Choose columns**) in the toolbar.
2. Check or uncheck fields in the **Columns** popover.
3. Click **Apply** to update the table, or **Cancel** to discard changes.

#### Tips

- Column choices apply to the current session immediately, but are not stored permanently until you save them into a Preset (see 4.4). Save the Preset to keep your column layout for next time.

### 2.3 Row Actions

Per-row icon buttons for taking action on individual tasks directly from the table.

#### What it does

Displays up to five action icons per task row: **open** the record page in a new tab (always shown), **edit** task (shown when you can update the task), **Attachments** (shown only if the task has files), **Checklist** (shown only if the task has checklist items), and **Time** (clock icon — blue if time has been logged, gray if not).

#### Who it's for

Users with edit or view access to tasks.

#### Why use it

Act on individual tasks — edit details, log time, view attachments — without navigating away from the page.

#### How to Use It

1. Locate the task row in the table.
2. Click the pencil icon to open the **Task Detail Panel**, or the open-window icon to open the task record in a new tab.
3. Click the Attachments, Checklist, or Time icon to open the panel directly on that tab.

#### Tips

- The clock icon color indicates whether time has been logged: blue means time exists; gray means none logged yet.
- Attachment and Checklist icons are hidden when no related records exist, keeping the row clean.

### 2.4 Assigned Column

A locked right-side column showing who is assigned to each task, with a shortcut to the Schedule tab.

#### What it does

Displays up to three assignee avatars per task. If a task has more than three assignees, an overflow indicator (…) appears. The task owner's avatar is visually distinguished. Clicking the avatars opens the **Schedule** tab of the Task Detail Panel.

#### Who it's for

Anyone working on shared tasks who needs to see assignees at a glance.

#### Why use it

Identify task ownership and team membership without opening each task, and jump straight to managing assignments.

#### How to Use It

1. Look at the **Assigned** column to see assignee avatars.
2. Hover an avatar to see the assignee's name.
3. Click the avatars to open the task's **Schedule** tab and manage assignments.

## 3. Task Management

### 3.1 Quick-Add Task

An inline task creation form that allows adding tasks — with a project assignment — without leaving the page.

#### What it does

Expands an inline form below the toolbar when the **+** button is clicked. Contains a task name field (up to 80 characters) and a project search field with typeahead — type 2 or more characters to see matching project suggestions. New tasks are created with a start date and due date of today and are owned by you.

#### Who it's for

Users with create access to tasks.

#### Why use it

Create tasks and assign them to a project in one step, without navigating to the task creation screen or leaving your current view.

![My Deadlines inline quick-add form with task name input and project typeahead search field showing project suggestions](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000011KrGq&d=%2Fa%2FN300000PxeO1%2FdshqHWKrEfJRoOAeEUTUvpAAvMImDAm968oHlRPaUh4&asPdf=false)

Quick-add task form expanded with project search typeahead showing suggestions

#### How to Use It

1. Click the **+** button (**Quick add task**) in the toolbar.
2. Enter a task name in the text field (maximum 80 characters).
3. Type at least 2 characters in the project field to search; select a project from the suggestions.
4. Click **Add** to create the task — it appears in the list immediately.
5. Click the **X** (**Close**) button to collapse the form without creating a task.

#### Tips

- The project search returns up to 10 matches and excludes archived projects and project/task templates.
- Assigning a project at creation prevents tasks from being created without a project association.
- The new task defaults to today's date — open it afterward to adjust the due date if needed.

### 3.2 Search Tasks

An inline search bar that filters the visible task list by task name as you type.

#### What it does

Expands a search input when the magnifying glass button is clicked. Filters the current task list by task name in real time as you type.

#### Who it's for

All users.

#### Why use it

Quickly find a specific task within a large list without changing the active pill or filter.

#### How to Use It

1. Click the magnifying glass (**Search tasks**) button in the toolbar.
2. Type to filter the list by task name.
3. Click **X** (**Close**) to clear the search and collapse the bar.

#### Tips

- Search matches anywhere in the task name and is not case-sensitive.
- Search applies within the currently active pill. Switch to **All** to search across all tasks.

### 3.3 Task Detail Panel

A side panel for viewing and editing a task's full details without leaving My Deadlines.

#### What it does

Opens a side panel with five tabs: **Details** (task fields), **Files** (attachments), **Checklist** (subtask items), **Time** (time log entries), and **Schedule** (task assignments).

#### Who it's for

Users with edit access to tasks.

#### Why use it

Edit task details, log time, manage attachments and checklists — all in context, without leaving the page.

#### How to Use It

1. Click the pencil (edit) icon on any task row to open the panel on the **Details** tab, or click a row's Attachments, Checklist, Time, or Assigned icon to open directly on that tab.
2. Switch between the **Details**, **Files**, **Checklist**, **Time**, and **Schedule** tabs as needed.
3. Changes save within the panel; the task list refreshes shortly after you close it.

### 3.4 Bulk Actions

Multi-task operations for updating status or deleting multiple tasks at once.

#### What it does

When one or more tasks are selected via their row checkboxes, a right-side panel slides in showing **Set Status** buttons (one per available task status) and a **Delete** button. The panel header shows the count of selected tasks.

#### Who it's for

Users with edit or delete access to tasks.

#### Why use it

Update or remove multiple tasks at once rather than editing each individually.

#### How to Use It

1. Check the boxes next to the tasks you want to act on.
2. In the right panel, click a status button to apply that status to all selected tasks, or click **Delete** to remove them.
3. Click **X** to deselect all and close the panel.

#### Tips

- Setting the status to **Completed** also marks each selected task complete, so it moves out of your active buckets and into the **Completed Tasks** filter.

### 3.5 Refresh

A toolbar button that reloads task data and pill counts on demand.

#### What it does

Re-queries your tasks and updates the table and pill counts. The list also refreshes automatically a moment after you close the Task Detail Panel.

#### Who it's for

All users.

#### Why use it

Pull in tasks created or changed elsewhere — by teammates or automation — without reloading the whole page.

#### How to Use It

1. Click the **Refresh** icon in the toolbar.
2. The task list and pill counts reload with the latest data.

## 4. Filters & Presets

### 4.1 Standard Filters

Five built-in filter options for quickly switching between common task views.

#### What it does

Provides five built-in filters accessible from the filter dropdown: **My Work** (the default), **Completed Tasks**, **Milestone Tasks**, **Task Status** (multi-select), and **Sprints** (multi-select). **My Work**, **Milestone Tasks** and **Sprints** show open work only — a task that is complete, or whose status is **Canceled**, is left out. **Completed Tasks** and **Task Status** lift that exclusion.

#### Who it's for

All users.

#### Why use it

Switch between the most common task views instantly without creating a custom filter.

#### How to Use It

1. Click the filter dropdown in the toolbar (it shows the active filter name, e.g. **My Work**).
2. Select a standard filter from the list.
3. For **Task Status** or **Sprints**, a modal opens — titled **Filter by Status** or **Filter by Sprint** — where you select one or more values and click **Display Task**.

#### Tips

- To see canceled tasks, choose **Task Status** and select **Canceled**. They do not appear under **My Work**, which shows open work only.
- A custom filter that targets the status field behaves the same way as **Task Status** — it returns completed and canceled tasks rather than filtering them out.

### 4.2 Custom Filters

Named filter configurations you create, save, rename, and delete for repeated use.

#### What it does

Allows creating named filter configurations (**New**, **Save As**, **Edit**, **Rename**, **Delete**) that appear in the filter dropdown alongside the standard filters.

#### Who it's for

All users who work with recurring filter combinations.

#### Why use it

Save frequently used filter combinations for instant recall without reconfiguring each time.

#### How to Use It

1. Open the filter dropdown and click **New** to build a filter, then save it with a name.
2. Use **Edit**, **Rename**, or **Delete** on a saved custom filter to manage it.
3. Click a custom filter's name in the dropdown to apply it.

#### Tips

- Custom filters are personal — they are not shared with other users.

### 4.3 Project Column Filter

An inline filter in the Project column header for narrowing tasks to specific projects.

#### What it does

A filter icon in the **Project** column header opens a dropdown with checkboxes for each project in the current view, plus **Clear** and **Apply** buttons.

#### Who it's for

All users who work across multiple projects and want to focus on one at a time.

#### Why use it

Filter tasks to one or more specific projects within the current pill view without changing your global filter.

#### How to Use It

1. Make sure the **Project** column is visible (add it via the Column Picker if needed).
2. Click the filter icon in the **Project** column header.
3. Check the projects you want to show.
4. Click **Apply**. Click **Clear** to remove the project filter.

### 4.4 Presets

Named view configurations that save and restore your entire My Deadlines setup.

#### What it does

Saves and restores your entire view: active filter, visible columns and their order, and calendar or grid mode. The **Preset (Default)** cannot be modified, renamed, or deleted. Custom presets support **Save**, **Save As**, **Rename**, **Share**, and **Delete** actions (see 4.5 for sharing).

#### Who it's for

All users who work in multiple contexts and need to switch views quickly.

#### Why use it

Switch instantly between different working contexts without manually reconfiguring filters, columns, and view mode each time.

#### How to Use It

1. Configure your view (filters, columns, calendar or grid).
2. Click the **Presets** dropdown → **Save As** → enter a name → **Save**.
3. To activate a saved preset, click the **Presets** dropdown and select it.
4. Use **Save** to update the active preset in place, or **Rename** / **Delete** to manage it.

#### Tips

- Column choices made in the Column Picker are part of the preset — save the preset after adjusting columns to persist both together.
- The starting view each session (including which pill or calendar mode is active) follows your saved default preset.

### 4.5 Preset Sharing

Share a preset with other project resources so your team works from the same deadline view.

#### What it does

The **Share** action in the preset dropdown opens **Sharing Settings**, where you choose who sees the preset. People you share with see it in their own preset list, marked as shared, and can apply it or copy it with **Save As**. They can't change it.

#### Who it's for

Team leads and project managers who want everyone to use the same columns, filter and view.

#### Why use it

Set up a deadline view once and share it, instead of each person rebuilding the same columns and filters.

![My Deadlines Sharing Settings dialog showing the five Who sees this preset? options, with Share preset with list of Project Resources selected and Bailey Noir and Jenny Red added under Project Resource(s), above the Cancel and Save buttons](https://klient.com/wp-content/uploads/2026/10/my-deadlines-preset-sharing-settings-modal.png)

#### How to Use It

1. Select one of your own presets in the preset dropdown.
2. Open the preset dropdown and click **Share**.
3. Under **Who sees this preset?**, choose an option:

  - **Only I can see this preset** — not shared.
  - **All Project Resources can see this preset** — every project resource, including people added later.
  - **Only Internal Project Resources can see this Preset**
  - **Only External Project Resources can see this Preset** — only project resources with a Community Plus licence can see it.
  - **Share preset with list of Project Resources** — search for people by name and add them.

4. Click **Save**. To change or stop sharing, open **Share** again and pick another option.

#### What people you share with see

- The preset is listed after their own presets, with a person icon. Hovering it shows **Shared by** and your name.
- It is read-only: **Save**, **Rename**, **Share** and **Delete** are unavailable. **Save As** creates their own copy, which is not shared.
- Opening a shared preset never changes your preset or your default, and never replaces their own default.

#### Which tasks appear

- **Standard filters** (such as **My Work**): each person sees their own tasks, in your columns and layout.
- **Custom filters**: everyone sees the tasks your filter selects, not just their own, limited to the records they can access. The filter shows its name, and hovering it shows: *Data is being shown based on the custom filter used in shared preset*.
- A copy made with **Save As** from a preset that uses your custom filter switches to **My Work**, because the filter belongs to you.
- A Manager View selection saved in the preset applies only if that person is also a manager who can view the same resource. Otherwise they see their own deadlines.

#### Tips

- Share is unavailable on **Preset (Default)** and on presets shared with you.
- Only active project resources with an active Salesforce user can be found in the list search.

## 5. Calendar View

### 5.1 Calendar View

An alternative timeline view that plots tasks on a calendar by due date.

#### What it does

Switches the task display from the table grid to a calendar with three layout modes: **Day**, **Week**, and **Month**. Tasks appear as events on their due dates. Pill and filter selections carry over from the grid view. Clicking an event opens the **Task Detail Panel**.

#### Who it's for

All users who prefer a timeline perspective on their workload.

#### Why use it

Visualize upcoming deadlines on a timeline; see where work is concentrated across days, weeks, or months.

#### How to Use It

1. Click the **Calendar View** button in the toolbar.
2. Select **Day**, **Week**, or **Month** layout.
3. Use **Previous** and **Next** to navigate. Click **Today** to return to the current date.
4. Click any event to open its **Task Detail Panel**.
5. Click **Back to Grid View** to return to the table.

#### Tips

- The calendar respects your active pill filter — activate **Overdue** then switch to calendar to see overdue tasks plotted by their original due dates.
- Calendar mode can be saved as part of a Preset so the view opens in calendar automatically.

### 5.2 PTO & Holidays on the Calendar

Approved time off and company holidays plotted on the calendar alongside task due dates.

#### What it does

Draws each approved time-off request and each company holiday as an all-day bar across the days it covers, in the same calendar that shows task due dates. Time off renders indigo, holidays amber. A multi-day absence appears as one continuous bar. Bars are context only — clicking one does not open the **Task Detail Panel**.

#### Who it's for

Anyone planning around their own absences, and managers checking a deadline against who is away.

#### Why use it

See immediately when a due date falls on your time off or a company holiday, without leaving the page to check a separate calendar.

![My Deadlines calendar in Month layout with task events, an indigo multi-day PTO bar and an amber Holiday bar](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N3000018RsTp&d=%2Fa%2FN300000PxdN7%2FToHumokYN08.KucnomkUndwpBSZN4kPcNjRsAcmu5AA&asPdf=false)

My Deadlines Calendar View showing task due dates with PTO and Holiday bars

#### How to Use It

1. Click the **Calendar View** button in the toolbar.
2. Absences load for the visible range automatically — no toggle to switch on.
3. Hover any absence bar to see its full detail, including the time range of a partial day.
4. Use **Day**, **Week** or **Month** and the **Previous** / **Next** controls as usual; absences follow the dates you navigate to.

#### What appears

| Bar | Source | Label |
| --- | --- | --- |
| Time off (indigo) | Approved Time Off (`Krow__Time_Off__c`) for the viewed resource | **PTO — **[Type], plus **(4h)** when the request is a partial day |
| Holiday (amber) | Holiday Dates (`Krow__Holiday_Dates__c`) on the Holiday Schedule attached to the resource's most recent Work Schedule | **Holiday — **[Holiday name] |

#### Scope in Manager View

- Viewing your own calendar shows your own absences.
- Viewing a team member shows that person's absences.
- **My Team (incl. me)** combines every member of the team and prefixes each bar with the resource name. A holiday covering the whole team is left unprefixed so the holiday name stays readable.

#### Tips

- Only **Approved** time off is drawn. Submitted, recalled and rejected requests render nothing, which keeps the calendar consistent with the Resource Planner and utilization figures.
- A holiday only appears for a resource whose most recent Work Schedule points at a Holiday Schedule that has Holiday Dates. If holidays are missing for one person, that chain is where to look.
- Due-date pills filter tasks only — absences stay visible whichever pill is active.

### 5.3 Task Details on the Calendar

Each task on the calendar shows its project color and the task fields your administrator chooses.

#### What it does

Draws every task with a stripe in its project's color, or grey when the project has no color. In **Month** layout each task shows its name. In **Week** and **Day** layouts each task also lists its details as **Label: value** lines under the name. Hovering a task in any layout shows its name and every detail.

#### Who it's for

Anyone who plans from the calendar and wants to see a task's project, status or priority without opening it.

#### Why use it

Tell tasks from different projects apart at a glance and see where each one stands, without opening them one by one.

![My Deadlines Calendar View in Week layout for Nov 15 to 21, 2026, with the All pill selected: tasks from five projects, each card with a project-color stripe and Project, Status, Priority, Start Date and Estimated Hours lines under the task name](https://klient.com/wp-content/uploads/2026/11/my-deadlines-calendar-week-view-task-details-scaled.png)

#### How to Use It

1. Click the **Calendar View** button in the toolbar.
2. In **Month** layout, hover a task to see its details.
3. Choose **Week** or **Day** to see the details under each task name.
4. Click a task to open its **Task Detail Panel**.

![My Deadlines Calendar View in Month layout for November 2026: hovering the task Reporting & Scheduling shows a tooltip with Project: GlobalMedia - Managed Services, Status: In Progress, Priority: Normal, Start Date: Nov 11, 2026 and Estimated Hours: 12](https://klient.com/wp-content/uploads/2026/11/my-deadlines-calendar-hover-task-details-scaled.png)

#### Which details appear

- By default: **Project**, **Status**, **Priority**, **Start Date** and **Estimated Hours**. Administrators choose the fields in the My Deadline Calendar Fields (`Krow__My_Deadline_Calendar_Fields`) field set on Klient Task (`Krow__Task__c`); see the My Deadlines Admin Guide.
- Up to eight fields appear, in the field set's order. Long text fields never appear.
- A field you can't read is left out, and the calendar still loads.
- Blank values are skipped. Dates and numbers follow your locale, checkboxes read **Yes** or **No**, lookups show the related record's name, and values longer than 120 characters are shortened.

#### Tips

- When the current filter returns more than 2,500 tasks, the calendar shows names and project colors only, with the message **Showing task names only**. Apply a filter that returns fewer tasks to see the details again.
- A task you edit from the calendar moves to its new due date straight away, and the calendar stays on the pill you were on.

## Quick Reference Index

| # | Sub-feature | Section | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Pill Navigation | Navigation & Overview | Filter tasks by due-date bucket |
| 1.2 | Ready to Work | Navigation & Overview | See tasks whose predecessors are done |
| 2.1 | Task Table | Task Grid | View and sort all tasks in a structured list |
| 2.2 | Column Picker | Task Grid | Choose which fields appear in the table |
| 2.3 | Row Actions | Task Grid | Open, edit, or act on individual tasks |
| 2.4 | Assigned Column | Task Grid | See assignees and jump to the Schedule tab |
| 3.1 | Quick-Add Task | Task Management | Create tasks with project assignment inline |
| 3.2 | Search Tasks | Task Management | Filter visible tasks by name |
| 3.3 | Task Detail Panel | Task Management | View and edit all task fields in context |
| 3.4 | Bulk Actions | Task Management | Set status or delete multiple tasks at once |
| 3.5 | Refresh | Task Management | Reload task data and pill counts on demand |
| 4.1 | Standard Filters | Filters & Presets | Switch between built-in task views |
| 4.2 | Custom Filters | Filters & Presets | Save and reuse named filter configurations |
| 4.3 | Project Column Filter | Filters & Presets | Narrow tasks to specific projects |
| 4.4 | Presets | Filters & Presets | Save and restore full view configurations |
| 4.5 | Preset Sharing | Filters & Presets | Share a preset with other project resources |
| 5.1 | Calendar View | Calendar View | Visualize deadlines on a Day/Week/Month calendar |
| 5.2 | PTO & Holidays on the Calendar | Calendar View | See approved time off and company holidays beside due dates |
| 5.3 | Task Details on the Calendar | Calendar View | See each task's project color and key fields on the calendar |

**Total Features: 19**
