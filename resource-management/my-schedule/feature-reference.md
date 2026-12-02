---
title: "My Schedule - Feature Reference"
type: "Feature Reference"
feature: "My Schedule"
category: "Resource Management"
published: "2026-10-29"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009MfdKAE"
keywords: "my schedule reference, feature reference, task assignment schedule, gantt planner, schedule viewing, schedule editing, metrics, presets, Klient PSA, Salesforce resource scheduling"
---

# My Schedule - Feature Reference

> Complete reference for all 16 My Schedule capabilities including schedule viewing, editing, metrics, and customization options.

*Feature Reference · [My Schedule](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009MfdKAE)*

---

Feature Reference

# My Schedule

Comprehensive documentation for all My Schedule capabilities organized by category.

Schedule Viewing

[1.1 Planner Board (Gantt View)](#feature-1-1) [1.2 Date Range Navigation](#feature-1-2) [1.3 Project Filter](#feature-1-3) [1.4 Resource Filter (Hidden)](#feature-1-4) [1.5 Task Assignment Rows](#feature-1-5)

Schedule Editing

[2.1 Inline Editing](#feature-2-1) [2.2 Create Schedule Entry](#feature-2-2) [2.3 Confirmation Modal](#feature-2-3) [2.4 Read-Only Mode](#feature-2-4)

Task Schedule Metrics

[3.1 Start/Due Date Display](#feature-3-1) [3.2 Estimated Hours](#feature-3-2) [3.3 Scheduled Hours](#feature-3-3) [3.4 Variance Indicator](#feature-3-4)

Planner Customization

[4.1 Group & Sort by Role](#feature-4-1) [4.2 Preset Saving](#feature-4-2) [4.3 Filter UI](#feature-4-3)

---

## 1. Schedule Viewing

### 1.1 Planner Board (Gantt View)

Personal Gantt timeline showing your task assignments with daily scheduled hours.

#### What it does

Displays a Gantt-style planner board filtered to the current user, showing all Krow__Task_Assignment_Schedule__c records as horizontal bars across a daily timeline. Each bar represents scheduled hours for a specific task assignment.

#### Who it's for

Consultants, team members, and any resource who needs to view their personal schedule of task assignments across projects.

#### Why use it

Gives you an at-a-glance view of your workload across all projects so you can plan your week and identify scheduling conflicts before they become problems.

![Screenshot of the My Schedule planner with a task assignment row tooltip open, showing Status, Start Date, End Date, Role and Total Schedule Hours](https://klient.com/wp-content/uploads/2026/07/my-schedule-f1-task-metrics-tooltip-v2-scaled.png)

#### How to Use It

1. Open **App Launcher** and select the **Klient PSA** app.
2. On the **Home** page, click the **/ MY SCHEDULE** tab.
3. The Resource Planner loads inside the page, automatically scoped to you and displaying the My Schedule Planner view.
4. Review the Gantt timeline to see your task assignment schedule bars across the date range.
5. Hover over a schedule bar to view a tooltip with task details including project name, hours, and dates.

#### Tips

- My Schedule uses the same Resource Planner engine but sets `is_my_schedule=true`, which automatically filters to your resource record.
- The planner board respects your organization's working days and hours configuration.
- Schedule bars display the daily hours value directly on the bar for quick scanning.

### 1.2 Date Range Navigation

Previous/next controls to navigate the schedule timeframe forward and backward.

#### What it does

Provides navigation arrows to move the visible date range forward or backward. The planner shifts the Gantt timeline to show the next or previous set of days, allowing you to review upcoming or past schedule periods.

#### Who it's for

Any resource who needs to look ahead at future assignments or review past scheduling to plan their time.

#### Why use it

Quickly scan weeks ahead to see when you have availability or heavy workload periods without leaving the planner view.

#### How to Use It

1. Click the **right arrow** to move the date range forward.
2. Click the **left arrow** to move the date range backward.
3. The planner refreshes to display task assignment schedules within the new date window.

#### Tips

- The date range displayed depends on your current zoom level (day, week, or month view).

### 1.3 Project Filter

Dropdown to filter your schedule by a specific project.

#### What it does

Provides a project dropdown filter that narrows the displayed schedule to show only task assignments belonging to a selected Krow__Project__c. When a project is selected, all other project assignments are hidden from the Gantt timeline.

#### Who it's for

Resources working on multiple projects who need to focus on a single project's schedule at a time.

#### Why use it

Reduces visual noise when you are assigned to many projects and need to concentrate on one project's tasks and deadlines.

#### How to Use It

1. Locate the **Project** filter dropdown in the planner toolbar.
2. Select a project from the dropdown list to filter your schedule.
3. The Gantt timeline updates to show only task assignments for the selected project.
4. Clear the filter to return to viewing all projects.

#### Tips

- The project filter only shows projects where you have active Krow__Project_Assignment__c records.
- Combine with date range navigation to review a specific project's schedule across different time periods.

### 1.4 Resource Filter (Hidden)

The resource filter is automatically hidden in My Schedule mode since results are scoped to the current user.

#### What it does

When the planner loads in My Schedule mode (`is_my_schedule=true`), the Resource filter control is automatically hidden from the toolbar. The planner pre-filters all data to the logged-in user's resource record, so no resource selection is needed.

#### Who it's for

All My Schedule users. This behavior is automatic and keeps the interface clean and focused on your personal schedule.

#### Why use it

Simplifies the My Schedule interface by removing controls that are not relevant when viewing only your own assignments, reducing clutter and confusion.

#### How to Use It

1. Open the **Klient PSA** app and click the **/ MY SCHEDULE** tab on the **Home** page.
2. The planner automatically loads in My Schedule mode with the resource filter hidden.
3. No action is needed — the filter is removed automatically when `is_my_schedule` is active.

#### Tips

- If you need to view other resources' schedules, use the full **Resource Planner** instead of My Schedule.
- The hidden resource filter also means the planner toolbar is more compact, giving more space to the Gantt area.

### 1.5 Task Assignment Rows

Individual task assignment entries showing scheduled hours per day on the Gantt timeline.

#### What it does

Each row in the planner represents a Krow__Task_Assignment_Schedule__c record linked to a specific Krow__Project_Assignment__c. Rows display as schedule bars on the Gantt, with the daily hours shown on each bar segment. The left panel shows the task name, project, and role information.

#### Who it's for

Consultants and team members reviewing their daily task-level schedule breakdown.

#### Why use it

Understand exactly how your hours are allocated at the task level each day, making it easy to see if you are over- or under-scheduled.

#### How to Use It

1. In the My Schedule planner, review the left-side panel to see your task assignments listed by project.
2. Each row shows the task name and associated project information.
3. Look at the timeline on the right to see colored bars representing your task assignments, with each day's value reflecting your Scheduled Hours.
4. Hover over any bar segment to see the exact hours scheduled for that day.

#### Tips

- Rows are grouped by project by default, so all tasks for the same project appear together.
- The schedule bar color may vary by project to help visually distinguish different assignments.
- Click on a row to expand and see additional task details.

## 2. Schedule Editing

### 2.1 Inline Editing

Edit your schedule directly in the planner when Krow__Enable_Editable_My_Schedule__c is enabled.

#### What it does

When the Krow__Krow_Configuration__c setting `Krow__Enable_Editable_My_Schedule__c` is turned on, you can click directly on schedule bar cells in the Gantt to edit daily hours. Changes are saved to the underlying Krow__Task_Assignment_Schedule__c records.

#### Who it's for

Resources who are empowered to manage their own schedule allocations, in organizations where self-scheduling is permitted.

#### Why use it

Allows team members to adjust their own schedule without needing a project manager to make changes, enabling faster schedule updates and greater autonomy.

#### How to Use It

1. Ensure your administrator has enabled **Krow__Enable_Editable_My_Schedule__c** in Krow Configuration.
2. Open the **Klient PSA** app and click the **/ MY SCHEDULE** tab on the **Home** page.
3. Click on a schedule cell in the Gantt area for the day you want to edit.
4. Enter the new hours value for that day.
5. The change is saved and the schedule totals update automatically.

#### Tips

- Inline editing is only available when `Krow__Enable_Editable_My_Schedule__c` is set to **true** in your org's Krow Configuration.
- Read-only users cannot edit even when the setting is enabled — the system checks user permissions.
- Changes made via inline editing are immediately reflected in schedule metrics such as Scheduled Hours and Variance.

### 2.2 Create Schedule Entry

Modal dialog for creating new schedule entries directly from the planner.

#### What it does

Opens a modal form that allows you to create a new Krow__Task_Assignment_Schedule__c record. You select the project, task, and date range, then specify the hours to schedule. The new entry appears on the Gantt timeline after saving.

#### Who it's for

Resources who need to add new schedule blocks for tasks that do not yet have schedule entries in the visible date range.

#### Why use it

Quickly add schedule entries without leaving the planner, keeping your workflow in one place instead of navigating to individual task records.

#### How to Use It

1. Ensure inline editing is enabled (Krow__Enable_Editable_My_Schedule__c must be on).
2. Click on an empty cell in the Gantt area to open the create schedule modal.
3. Select the **Project** and **Task** for the new schedule entry.
4. Set the **Start Date** and **End Date** for the schedule period.
5. Enter the **Hours** to allocate.
6. Click **Save** to create the Krow__Task_Assignment_Schedule__c record.

#### Tips

- You can only create schedule entries for projects where you have an active Krow__Project_Assignment__c.
- The modal pre-fills the date based on the cell you clicked in the Gantt.
- This feature requires the editable My Schedule setting to be enabled.

### 2.3 Confirmation Modal

Confirmation dialog that appears before schedule changes are saved.

#### What it does

Displays a confirmation dialog when you make changes to schedule entries, asking you to confirm before the update is committed. This prevents accidental edits from being saved immediately.

#### Who it's for

All users with edit access to My Schedule who want a safety check before committing changes.

#### Why use it

Acts as a safety net to prevent unintended schedule modifications, especially useful when working quickly across multiple cells.

#### How to Use It

1. Make an edit to a schedule entry (e.g., change daily hours or move a schedule bar).
2. A confirmation modal appears showing the proposed change details.
3. Click **Confirm** to save the change, or **Cancel** to discard it.

#### Tips

- The confirmation modal shows the old and new values so you can verify the change before committing.
- Canceling reverts the Gantt display to the previous state without saving anything.

### 2.4 Read-Only Mode

Default mode where the schedule is view-only and no edits can be made.

#### What it does

When `Krow__Enable_Editable_My_Schedule__c` is not enabled (the default), or when the user has read-only permissions, the planner displays schedule data without allowing any modifications. All schedule cells are non-interactive for editing purposes.

#### Who it's for

Resources in organizations where schedule management is handled by project managers, or users with read-only Klient permission sets.

#### Why use it

Provides a safe way for team members to view their schedule without risk of accidental changes, ideal for organizations that centralize schedule management.

#### How to Use It

1. Open the **Klient PSA** app and click the **/ MY SCHEDULE** tab on the **Home** page.
2. The planner loads in read-only mode by default.
3. Browse your schedule, use filters and navigation, but note that schedule cells are not editable.

#### Tips

- Read-only mode is the default behavior. Editing must be explicitly enabled by an administrator.
- Even in read-only mode, you can still use all viewing features: navigation, filters, tooltips, and presets.
- If you need edit access, ask your Klient administrator to enable `Krow__Enable_Editable_My_Schedule__c` in Krow Configuration.

## 3. Task Schedule Metrics

### 3.1 Start/Due Date Display

Shows the start and due dates for each task assignment in the planner side panel.

#### What it does

The Krow__Start_Date__c and Krow__End_Date__c fields on Krow__Task_Assignment_Schedule__c define the date range of each schedule row, which determines how the corresponding task-assignment bar is positioned and sized on the My Schedule Planner timeline.

#### Who it's for

Resources who need to quickly see when their task assignments begin and end without opening individual records.

#### Why use it

Provides immediate visibility into task deadlines directly in the planner, helping you prioritize work and plan around key dates.

#### How to Use It

1. In the My Schedule planner, look at the task assignment row in the left panel.
2. The **Start Date** and **Due Date** are displayed alongside each task assignment entry.
3. These dates correspond to the start and end positions of the schedule bar on the Gantt.

#### Tips

- Start Date maps to the `Krow__Start_Date__c` field and Due Date maps to `Krow__End_Date__c` on Krow__Task_Assignment_Schedule__c.
- If a task spans beyond the visible date range, the bar extends to the edge of the timeline.
- Hover over the schedule bar for a tooltip showing the exact date range.

### 3.2 Estimated Hours

Displays the estimated hours for each task to provide a scheduling target.

#### What it does

Shows the Estimated Hours value from the related task in the metrics panel. This represents the total hours originally planned for the task, giving you a target against which actual scheduled hours can be compared.

#### Who it's for

Resources and project managers who need to compare planned effort against the actual schedule allocation.

#### Why use it

Helps you gauge whether you have scheduled enough time for a task or if adjustments are needed to meet the original estimate.

#### How to Use It

1. In the My Schedule planner, locate the metrics displayed for each task assignment row.
2. The **Estimated Hours** value shows the originally planned hours for the task.
3. Compare this value with Scheduled Hours (3.3) and Variance (3.4) to assess schedule health.

#### Tips

- Estimated Hours is pulled from the parent task record and represents the planning baseline.
- If Estimated Hours shows as blank, the task may not have an estimate set yet — coordinate with your project manager.
- Use Estimated Hours together with Variance to quickly spot under- or over-scheduled tasks.

### 3.3 Scheduled Hours

Shows the total hours currently scheduled across all schedule entries for a task assignment.

#### What it does

Displays the sum of all daily scheduled hours from Krow__Task_Assignment_Schedule__c records for the task assignment. This is the actual total time you have blocked on your planner for the task.

#### Who it's for

Resources tracking their total time commitment per task and project managers monitoring schedule coverage.

#### Why use it

Instantly see how many total hours you have scheduled for a task without manually adding up daily values, making it easy to verify adequate coverage.

#### How to Use It

1. In the My Schedule planner, find the **Scheduled Hours** metric for each task assignment row.
2. This value is the sum of all daily hours allocated in the Gantt for that task.
3. Compare with Estimated Hours to check if the task is fully scheduled.

#### Tips

- Scheduled Hours updates automatically when you edit daily schedule values (if inline editing is enabled).
- The My Schedule hours display on schedule bars shows the daily breakdown, while this metric shows the total.
- A Scheduled Hours value higher than Estimated Hours may indicate over-allocation for the task.

### 3.4 Variance Indicator

Shows the difference between estimated and scheduled hours to highlight scheduling gaps.

#### What it does

Calculates and displays the variance between Estimated Hours and Scheduled Hours for each task assignment. A positive variance means you have scheduled fewer hours than estimated (under-scheduled), while a negative variance means you have scheduled more (over-scheduled).

#### Who it's for

Resources and project managers who need to quickly identify tasks that are not fully scheduled or are over-allocated.

#### Why use it

Provides an instant visual indicator of scheduling health per task, so you can address gaps before they impact delivery timelines.

#### How to Use It

1. In the My Schedule planner, review the **Variance** column in the task metrics panel.
2. A value of **0** means the task is fully scheduled to match the estimate.
3. A **positive value** indicates remaining hours that need to be scheduled.
4. A **negative value** indicates the task is over-scheduled beyond the estimate.

#### Tips

- Focus on tasks with large positive variance first — these are the most under-scheduled.
- Negative variance is not always a problem; some tasks legitimately require more hours than originally estimated.
- The variance updates in real time as you modify schedule entries (when editing is enabled).

## 4. Planner Customization

### 4.1 Group & Sort by Role

Organize your schedule entries by project role for a role-centric view of your assignments.

#### What it does

Switches the planner grouping to organize task assignments by Krow__Project_Role__c. Instead of grouping by project, entries are grouped under role headers (e.g., Developer, Consultant, Lead), showing all tasks where you hold that role regardless of project.

#### Who it's for

Resources who hold multiple roles across projects and want to see their schedule organized by the type of work they are doing.

#### Why use it

Helps you understand how your time is distributed across different responsibilities, making it easier to balance workload by role type.

#### How to Use It

1. In the My Schedule planner, locate the **Group By** selector in the toolbar.
2. Select **Role** to switch from the default project grouping to role grouping.
3. The planner re-organizes all task assignment rows under role headers.
4. Each role section shows tasks from all projects where you hold that role.

#### Tips

- The Role view uses the Krow__Project_Role__c field from your Krow__Project_Assignment__c records.
- Tasks without an assigned role appear in an ungrouped section.
- You can save the Role grouping as a preset (see 4.2) so it loads automatically next time.

### 4.2 Preset Saving

Save your filter and view configurations as reusable presets.

#### What it does

Allows you to save the current planner configuration — including selected filters, grouping, sort order, and date range preferences — as a named preset. Presets can be loaded later to instantly restore your preferred view without re-configuring each setting.

#### Who it's for

Resources who frequently switch between different views of their schedule (e.g., role view vs. project view, or filtered to a specific project).

#### Why use it

Saves time by eliminating repetitive filter and view setup steps, letting you jump straight to your preferred schedule view with one click.

#### How to Use It

1. Configure the planner with your desired filters, grouping, and view settings.
2. Click the **Preset** dropdown button in the toolbar.
3. Select **Save** and enter a name for your preset.
4. To load a saved preset, click the **Preset** dropdown and select the preset name.

#### Tips

- Presets are saved per user — other team members cannot see or modify your presets.
- Create separate presets for different work contexts, such as "Weekly Planning" or "Project X Focus."
- The My Schedule preset configuration is stored separately from the full Resource Planner presets.

### 4.3 Filter UI

Updated filter interface for streamlined schedule filtering.

#### What it does

Provides an updated filter toolbar (introduced January 2026) with a cleaner layout for applying project filters and other criteria to the My Schedule view. The filter UI consolidates filtering controls into a more intuitive arrangement while hiding controls not applicable to My Schedule mode.

#### Who it's for

All My Schedule users who apply filters to narrow down their visible schedule entries.

#### Why use it

The improved layout makes it faster to find and apply filters, with clearer visual feedback on active filter state and a more streamlined toolbar design.

#### How to Use It

1. In the My Schedule planner, use the **filter controls** in the toolbar area.
2. Apply filters such as project selection to narrow the displayed schedule entries.
3. Active filters are visually indicated in the toolbar so you know when filtering is applied.
4. Click **Clear** to remove all active filters and show the full schedule.

#### Tips

- The filter UI in My Schedule mode hides resource-related filters since the view is already scoped to your resource.
- Filter settings can be saved as part of a preset (see 4.2) for quick recall.
- The clear filters option only appears when at least one filter is active.

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Planner Board (Gantt View) | Schedule Viewing | View personal Gantt timeline of task assignments |
| 1.2 | Date Range Navigation | Schedule Viewing | Navigate schedule forward/backward in time |
| 1.3 | Project Filter | Schedule Viewing | Filter schedule by specific project |
| 1.4 | Resource Filter (Hidden) | Schedule Viewing | Auto-hidden filter in My Schedule mode |
| 1.5 | Task Assignment Rows | Schedule Viewing | View individual task schedule entries with daily hours |
| 2.1 | Inline Editing | Schedule Editing | Edit schedule hours directly in the planner |
| 2.2 | Create Schedule Entry | Schedule Editing | Add new schedule entries via modal |
| 2.3 | Confirmation Modal | Schedule Editing | Confirm before saving schedule changes |
| 2.4 | Read-Only Mode | Schedule Editing | View-only schedule (default mode) |
| 3.1 | Start/Due Date Display | Task Schedule Metrics | View task start and end dates |
| 3.2 | Estimated Hours | Task Schedule Metrics | See planned hours per task |
| 3.3 | Scheduled Hours | Task Schedule Metrics | See total scheduled hours per task |
| 3.4 | Variance Indicator | Task Schedule Metrics | Compare estimated vs. scheduled hours |
| 4.1 | Group & Sort by Role | Planner Customization | Organize schedule by project role |
| 4.2 | Preset Saving | Planner Customization | Save and load planner configurations |
| 4.3 | Filter UI | Planner Customization | Streamlined filter interface |

**Total Features: 16**
