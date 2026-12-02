---
title: "Task Side Panel - Feature Reference"
type: "Feature Reference"
feature: "Task Side Panel"
category: "Klient PSA Basics"
published: "2026-11-19"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008wI9KAI"
keywords: "task side panel, feature reference, task editing, resource scheduling, time tracking, keyboard shortcuts, field sets, tab visibility, klient psa, 43 features"
---

# Task Side Panel - Feature Reference

> Comprehensive documentation for all 43 Task Side Panel capabilities organized by category, covering panel core, details tab, schedule tab, time tab, collaboration tabs, task lifecycle, and admin configuration.

*Feature Reference · [Task Side Panel](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008wI9KAI)*

---

Feature Reference

# Task Side Panel

Comprehensive documentation for all Task Side Panel capabilities organized by category. Total Features: 43

Panel Core & Navigation

[1.1 Task Side Panel](#feature-1-1) [1.2 Keyboard Shortcuts](#feature-1-2) [1.3 Unsaved Changes](#feature-1-3) [1.4 Multi-Context Support](#feature-1-4)

Details Tab

[2.1 Field Set Form](#feature-2-1) [2.2 Task Name Editing](#feature-2-2) [2.3 RTA Expand Modal](#feature-2-3) [2.4 Auto-Status](#feature-2-4) [2.5 Date Validation](#feature-2-5)

Schedule Tab

[3.1 Scheduling Mode](#feature-3-1) [3.2 Role Selection](#feature-3-2) [3.3 Add Resource](#feature-3-3) [3.4 Community Users](#feature-3-4) [3.5 Team Assignment](#feature-3-5) [3.6 Resources Table](#feature-3-6) [3.7 Inline Editing](#feature-3-7) [3.8 Over-Scheduling](#feature-3-8) [3.9 Per-Row Actions](#feature-3-9) [3.10 Email Notify](#feature-3-10) [3.11 Align Hours](#feature-3-11) [3.12 Assignment Split](#feature-3-12) [3.13 Available Resources](#feature-3-13) [3.14 Time & Actuals](#feature-3-14) [3.15 Swap & Reassign](#feature-3-15)

Time Tab

[4.1 Timer Widget](#feature-4-1) [4.2 Time Entries](#feature-4-2) [4.3 Time Badge](#feature-4-3) [4.4 Timesheet Field Set](#feature-4-4) [4.5 Timesheet Protection](#feature-4-5) [4.6 Archived Prevention](#feature-4-6)

Collaboration Tabs

[5.1 Predecessor](#feature-5-1) [5.2 Repeat](#feature-5-2) [5.3 Notes](#feature-5-3) [5.4 Files](#feature-5-4) [5.5 Chatter](#feature-5-5) [5.6 Checklist](#feature-5-6) [5.7 Spend](#feature-5-7) [5.8 Subtasks](#feature-5-8)

Task Lifecycle

[6.1 Delete Task](#feature-6-1) [6.2 Delete Permissions](#feature-6-2)

Admin Configuration

[7.1 Tab Visibility](#feature-7-1) [7.2 Default Tab](#feature-7-2) [7.3 Field Sets](#feature-7-3)

---

## 1. Panel Core & Navigation

### 1.1 Task Side Panel Interface

A slide-in panel with 11 specialized tabs for complete task management.

#### What it does

Opens a multi-tab panel containing 11 specialized tabs when you click any task. Provides access to task editing, scheduling, time tracking, collaboration, and financial data without page navigation.

#### Who it's for

All Klient PSA users who work with tasks — project managers, team members, consultants, and administrators.

#### Why use it

Eliminates context switching between task record pages and project views. All task management operations are consolidated in one accessible interface.

Each tab loads its contents the first time you open it. Returning to a tab you have already opened does not reload it, so the panel opens quickly and stays responsive as you move between tabs.

![Screenshot of the Klient PSA Task Side Panel slide-in interface in the Workspace view, showing the tabbed navigation bar with DETAILS, PREDECESSOR, SCHEDULE, REPEAT, NOTES, CHATTER, CHECKLIST, SPEND and TIME tabs plus a More overflow menu, with the DETAILS tab active and its editable task fields below](https://klient.com/wp-content/uploads/2026/07/task-side-panel-workspace-details-tab-tabbed-navigation.png)

#### How to Use It

1. Navigate to the **Workspace**, **Kanban Board**, or **Resource Planner**.
2. Click on any **task name** or **task row**.
3. The panel slides in from the right with the default tab active.
4. Click any **tab name** to switch between tabs.
5. Click the **X** button or press **Escape** to close.

#### Header Save Buttons

When you edit a task, **Save** and **Save & Close** appear in the panel header, to the left of the **X** button. They stay hidden until there are unsaved changes, and they appear only when the Details tab is available.

- **Save** saves the task and keeps the panel open.
- **Save & Close** saves the task, shows the success message, refreshes the view behind the panel and closes the panel, exactly like the **Save & Close** button at the bottom of the Details tab.
- If a validation rule blocks the save (for example, a Due Date before the Start Date), the error is shown and the panel stays open so you can correct it.

On narrow panels, tabs that don't fit in the header move into the **More** menu, so the delete icon, **Save**, **Save & Close** and **X** stay on one row.

### 1.2 Keyboard Shortcuts

Keyboard shortcuts for saving, closing, and deleting tasks.

#### What it does

Provides keyboard shortcuts: Ctrl+S (save), Ctrl+Shift+S (save and close), Escape (close), Ctrl+Delete (delete task).

#### Who it's for

Power users and keyboard-driven workflows.

#### Why use it

Reduces mouse clicks and speeds up repetitive task management.

| Action | Windows | Mac |
| --- | --- | --- |
| Save | Ctrl+S | Cmd+S |
| Save and Close | Ctrl+Shift+S | Cmd+Shift+S |
| Close Panel | Escape | Escape |
| Delete Task | Ctrl+Delete | Cmd+Backspace |

Ctrl+Shift+S (Cmd+Shift+S on Mac) does the same as clicking **Save & Close** in the panel header.

### 1.3 Unsaved Changes Detection

Confirmation dialog that prevents accidental data loss when closing with unsaved changes.

#### What it does

Monitors field changes and shows a dialog asking whether to discard unsaved changes when closing the panel.

#### Who it's for

All users editing task details.

#### Why use it

Prevents accidental loss of edits when navigating away.

Switching to another tab and back does not discard edits you have in progress. Unsaved changes are only prompted when you close the panel.

### 1.4 Multi-Context Support

The panel adapts tab visibility and behavior based on the current project view.

#### What it does

Shows or hides specific tabs depending on Workspace, Kanban Board, Resource Planner, or Global Workspace context.

#### Who it's for

Users who work across multiple project views.

#### Why use it

Context-appropriate experience — only relevant tabs for each view.

![Stacked comparison of the Klient PSA Task Side Panel showing the PREDECESSOR tab available in the Workspace view versus the FILES and SUBTASKS tabs available in the Kanban Board view](https://klient.com/wp-content/uploads/2026/07/task-side-panel-workspace-vs-kanban-tabs.png)

| View | PREDECESSOR | FILES | SUBTASKS |
| --- | --- | --- | --- |
| Workspace | Shown | Hidden | Hidden |
| Kanban Board | Hidden | Shown | Shown |
| Resource Planner | Hidden | Hidden | Shown |

## 2. Details Tab

### 2.1 Field Set-Driven Editable Form

Editable task form controlled by the Task Detail field set.

#### What it does

Renders fields from the Task Detail (Krow__Task_Detail) field set on Krow__Task__c. Admins can add, remove, or reorder fields.

#### Who it's for

All users viewing or editing task properties.

#### Why use it

Configurable, focused view of task fields without navigating to the full record page.

![Screenshot of the Details tab displaying the editable form with fields including Parent Task, Start Date, Due Date, Task Type, Status, Priority, Estimated Hours, and Description with Save buttons](https://klient.com/wp-content/uploads/2026/07/task-side-panel-details-tab-editable-form-scaled.png)

### 2.2 Inline Task Name Editing

Edit the task name directly in the panel header (up to 80 characters).

### 2.3 Rich Text Area Expand Modal

Full-screen modal for editing rich text fields with auto-save.

![Screenshot of the Rich Text Area expand modal displayed over the Task Side Panel showing a full-screen text editing area with formatting toolbar and a Done button to close](https://klient.com/wp-content/uploads/2026/07/task-side-panel-rich-text-expand-modal-scaled.png)

### 2.4 Auto-Status Logic

100% → Completed, 1-99% → In Progress, 0% → Not Started. Status updates automatically when Percent Complete changes.

### 2.5 Date Validation

Validates that Due Date is not earlier than Start Date. Error: "Due Date should be greater than Start Date!!"

## 3. Schedule Tab

### 3.1 Scheduling Mode Selector

Choose how resource hours are calculated. Options: Normal, Fixed Effort, Fixed Duration, % Actual Workday, Manual.

### 3.2 Role Selection

Inline combobox to choose which Project Assignment (role) a resource uses for this task.

### 3.3 Add Resource Search

Search active Project Resources and Teams by name. Teams shown with "(Team)" suffix.

![Screenshot of the Schedule tab Add Resource search field with a dropdown list showing matching project resources with profile photos and a team result marked with Team suffix](https://klient.com/wp-content/uploads/2026/07/task-side-panel-add-resource-search-dropdown.png)

### 3.4 Show Community Users

Toggle to include external community and portal users in search results.

### 3.5 Team Assignment

Add entire teams in one action. Team Lead set as task owner. Inactive members filtered out.

### 3.6 Assigned Resources Table

Sortable table: Owner, Resource, Role, Start Date, End Date, Hours, %, Hold, Actions.

![Screenshot of the Assigned Resources table showing columns for Owner checkbox, Resource name with photo, Role dropdown, Start Date, End Date, Hours input, Percentage input, Hold checkbox](https://klient.com/wp-content/uploads/2026/07/task-side-panel-assigned-resources-inline-editing.png)

### 3.7 Inline Editing

Click Role, Start Date, End Date, Hours, or % to edit inline. Changes saved on Enter or selection.

### 3.8 Over-Scheduling Warning

Confirmation dialog when scheduled hours exceed available capacity.

### 3.9 Per-Row Actions

Action menu: Edit Schedule, Assignment Split, Align Sch with Logged, Task Assignment Schedule.

![Screenshot of the Assigned Resources table with the action menu expanded on one row showing four options Edit Schedule, Assignment Split, Align Sch with Logged, and Task Assignment Schedule](https://klient.com/wp-content/uploads/2026/07/task-side-panel-row-action-menu.png)

### 3.10 Email Notification

Send notification email to assigned resource with task details.

### 3.11 Align Scheduled with Logged

Irreversible action: removes unworked scheduled hours within a date range to match actual logged hours.

![Screenshot of the Align Schedule with Logged Hours modal displaying Clear From and Clear Until date fields, a red warning message about the irreversible action, and Cancel and Save buttons](https://klient.com/wp-content/uploads/2026/07/task-side-panel-align-schedule-logged-hours-modal.png)

### 3.12 Assignment Split

Transfer a task assignment to a different resource with date range control.

### 3.13 Available Resources

View all project resources with scheduled and available hours. Search by Teams, Roles, Skills, Status.

![Screenshot of the Available Resources section with a table showing Resource name, Role, Scheduled Hours, Available Hours columns and Add buttons](https://klient.com/wp-content/uploads/2026/07/task-side-panel-available-resources-section-scaled.png)

### 3.14 Time and Actuals

Read-only table: Resource, Scheduled Hours, Total Hours Logged, Total Billable Hours, Remaining Hours.

### 3.15 Swap and Reassign

Reassign a task's resource directly from the Schedule tab.

## 4. Time Tab

### 4.1 Timer Widget

Built-in play/stop timer for real-time time tracking with automatic hour logging.

![Screenshot of the Time tab showing the timer widget with play and stop buttons, a total time display, the Add New Time button, and time entries with Date and Hours columns](https://klient.com/wp-content/uploads/2026/07/task-side-panel-time-tab-timer-widget.png)

### 4.2 Time Entry Management

Add, edit, and delete time entries manually. Date and Hours columns with edit/remove icons per row.

### 4.3 Total Time Badge

Formatted hours badge on the TIME tab label for quick reference.

### 4.4 Timesheet Detail Field Set

Admin-configurable columns on the Time tab via the Timesheet Detail field set.

### 4.5 Timesheet Protection

Submitted, approved, and invoiced timesheet entries are protected from editing and deletion.

### 4.6 Archived Project Prevention

Prevents time logging on archived projects.

## 5. Collaboration Tabs

### 5.1 Predecessor Tab

Manage task dependencies with lag values. Workspace view only.

![Screenshot of the Task Side Panel's Predecessor tab listing a predecessor task as "3.1 - Add documentation in PGI", showing the WBS number displayed in front of the task name](https://klient.com/wp-content/uploads/2026/09/task-side-panel-predecessor-tab-wbs-prefix.png)

Each predecessor now lists its **WBS number in front of the task name** (e.g. "3.1 - Add documentation in PGI"), so tasks are easy to tell apart on large projects where several tasks share similar names. Lag is still edited here; the WBS number is display-only.

### 5.2 Repeat Tab

Configure recurring task patterns.

### 5.3 Notes Tab

Click the NOTES tab to manage task notes. Enter a title and click Add New Note to open the description field, then click Save to create the note. Existing notes display in a table showing Title, Body, and Created Date. Use the edit icon to modify a note or the delete icon to remove it.

### 5.4 Files Tab

Manage file attachments. Kanban and Board views only.

### 5.5 Chatter Tab

Salesforce Chatter feed integrated into the side panel.

### 5.6 Checklist Tab

Task checklist with counter badge showing open items.

![Screenshot of the Checklist tab displaying a list of checklist items with checkboxes and the CHECKLIST tab label showing a blue counter badge with the number of open items remaining](https://klient.com/wp-content/uploads/2026/07/task-side-panel-checklist-tab-counter-badge.png)

### 5.7 Spend Tab

Read-only financial metrics: Estimated Hours, Scheduled Hours, Total Hours Logged, Budgeted Cost, Total Cost Amount, Total Billable Amount, and more.

![Screenshot of the Spend tab displaying read-only financial fields including Estimated Hours, Scheduled Hours, Total Hours Logged, Budgeted Cost, Total Cost Amount, Expected Revenue, and Total Billable Amount](https://klient.com/wp-content/uploads/2026/07/task-side-panel-spend-tab-financial-metrics.png)

### 5.8 Subtasks Tab

Create and manage subtasks. Kanban and Board views only. Columns driven by Subtask Details field set.

## 6. Task Lifecycle

### 6.1 Delete Task Modal

Confirmation dialog showing affected parent and child tasks before deletion.

![Screenshot of the Delete Task confirmation dialog showing message about deleting task and subtasks, count of affected tasks, task names list, and Cancel and Delete buttons](https://klient.com/wp-content/uploads/2026/07/task-side-panel-delete-task-confirmation-modal-scaled.png)

### 6.2 Permission-Based Delete Visibility

Delete button visible to: Project Admin (always), Task Owner, Project Owner. Hidden for all others. "Enable Task Status Updates Only" can further restrict.

## 7. Admin Configuration

### 7.1 Tab Visibility

13 checkbox fields on Klient User Configuration to show/hide individual tabs. Hierarchy: User > Profile > Organization.

![Screenshot of the Klient User Configuration custom setting record showing checkbox fields for Disable Detail Display, Disable Schedule Display, Disable Spend Display, Disable Time Display toggles](https://klient.com/wp-content/uploads/2026/07/task-side-panel-klient-user-configuration-tab-toggles-scaled.png)

### 7.2 Default Tab Selection

Default to Task Time Tab or Default to Task Schedule Tab. If both checked, Time takes precedence. If neither, DETAILS opens by default.

### 7.3 Field Set Customization

Four configurable field sets: Task Detail (Details tab), Task Financials (Spend tab), Subtask Details (Subtasks tab), Timesheet Detail (Time tab).

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Task Side Panel Interface | Panel Core | Open and navigate the task panel |
| 1.2 | Keyboard Shortcuts | Panel Core | Save, close, delete with keyboard |
| 1.3 | Unsaved Changes Detection | Panel Core | Prevent accidental data loss |
| 1.4 | Multi-Context Support | Panel Core | Context-appropriate tab visibility |
| 2.1 | Field Set-Driven Form | Details Tab | Edit task fields |
| 2.2 | Inline Task Name Editing | Details Tab | Rename tasks quickly |
| 2.3 | Rich Text Area Modal | Details Tab | Edit long text fields |
| 2.4 | Auto-Status Logic | Details Tab | Automatic status update from % complete |
| 2.5 | Date Validation | Details Tab | Prevent invalid date ranges |
| 3.1-3.15 | Schedule Tab (15 features) | Schedule Tab | Resource scheduling and management |
| 4.1-4.6 | Time Tab (6 features) | Time Tab | Time tracking and protection |
| 5.1-5.8 | Collaboration Tabs (8 features) | Collaboration | Dependencies, notes, files, chatter |
| 6.1-6.2 | Task Lifecycle (2 features) | Lifecycle | Delete with permissions |
| 7.1-7.3 | Admin Configuration (3 features) | Admin | Tab visibility, defaults, field sets |

**Total Features: 43**
