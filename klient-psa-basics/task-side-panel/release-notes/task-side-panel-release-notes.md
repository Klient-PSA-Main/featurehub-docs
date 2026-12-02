---
title: "Task Side Panel - Release Notes"
type: "Release Notes"
feature: "Task Side Panel"
category: "Klient PSA Basics"
published: "2026-03-27"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008wDJKAY"
keywords: "task side panel, release notes"
---

# Task Side Panel - Release Notes

> The Task Side Panel is a comprehensive, multi-tab editing interface for complete task management within your Salesforce project views.

*Release Notes · [Task Side Panel](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008wDJKAY)*

---

Baseline Release

# Task Side Panel

Your complete task management hub — edit details, schedule resources, log time, and collaborate without leaving the project view.

#### What's New

The Task Side Panel is a comprehensive, multi-tab editing interface that slides in from the right when you click on any task in the Workspace, Kanban Board, or Resource Planner. With 11 specialized tabs covering everything from task details and resource scheduling to time tracking and checklists, the Task Side Panel brings the full power of task management into a single, context-aware panel — no page navigation required.

11

Specialized Tabs

4

Configurable Field Sets

4

Supported Views

## Task Side Panel: Manage Every Aspect of Your Tasks in One Place

### Task Side Panel: A multi-tab editing interface for complete task management within your project views

**Description:** The Task Side Panel eliminates the need to navigate away from your project view to manage tasks. Click any task in the Workspace, Kanban Board, or Resource Planner to open a slide-in panel with 11 tabs — each dedicated to a specific aspect of task management. Edit task details, schedule resources, log time, manage checklists, view financials, and collaborate through Chatter and Notes — all from a unified interface that adapts to your current view context.

![Screenshot of the Klient PSA Task Side Panel slide-in interface in the Workspace view, showing the tabbed navigation bar with DETAILS, PREDECESSOR, SCHEDULE, REPEAT, NOTES, CHATTER, CHECKLIST, SPEND and TIME tabs plus a More overflow menu, with the DETAILS tab active and its editable task fields below](https://klient.com/wp-content/uploads/2026/07/task-side-panel-workspace-details-tab-tabbed-navigation.png)

Task Side Panel open in Workspace showing tabbed interface with Details tab active

#### Key Capabilities

#### Complete Task Editing

Edit task fields, update status, set priorities, and manage dates — all driven by admin-configurable field sets. Save with keyboard shortcuts (Ctrl+S) or the dedicated Save button.

#### Resource Scheduling

Add individual resources or entire teams, assign roles, set hours and dates, and manage scheduling modes. View available resources, split assignments, and align scheduled hours with logged time.

#### Built-in Time Tracking

Start a live timer or manually add time entries directly from the Time tab. Protected timesheet entries (submitted, approved, or invoiced) cannot be edited or deleted.

#### Adaptive Multi-View Support

The panel adapts to your context — the Workspace shows the Predecessor tab for dependency management, while the Kanban Board shows Files and Subtasks tabs. All views share core tabs like Details, Schedule, and Time.

![Screenshot of the Klient PSA Task Side Panel Schedule tab showing the Assigned Resources table with sortable columns, inline editors for hours and dates, and the per-row action menu with scheduling options](https://klient.com/wp-content/uploads/2026/07/task-side-panel-schedule-tab-assigned-resources.png)

Schedule tab showing Assigned Resources table with inline editing and action menus

![Screenshot of the Klient PSA Task Side Panel Time tab showing the built-in timer widget with play and stop controls, total time display, and a list of time entries with edit and remove actions per row](https://klient.com/wp-content/uploads/2026/07/task-side-panel-time-tab-timer-widget.png)

Time tab with running timer and time entry list showing logged hours

#### Access

Open any task from the Workspace, Kanban Board, or Resource Planner by clicking on the task name or row.

#### Upgrade Considerations

- The Task Side Panel replaces the need to navigate to individual task record pages for most task management operations.
- Tab visibility is controlled per user via Klient User Configuration — review and configure before rollout.
- The Time tab now supports a Timesheet Detail Field Set for admin-configurable columns.
- Timesheet entries that are submitted, approved, or invoiced are now protected from editing and deletion within the panel.

## Features by Category

### Task Editing & Details

| Feature | Description |
| --- | --- |
| **Details Tab (Field Set-Driven)** | Edit task fields using the admin-configurable Task Detail field set. Includes inline task name editing, Rich Text Area expand modal with auto-save, auto-status logic, and date validation. |
| **Keyboard Shortcuts** | Ctrl+S to save, Ctrl+Shift+S to save and close, Escape to close, Ctrl+Delete to delete task. |
| **Unsaved Changes Detection** | Confirmation dialog warns when closing the panel with unsaved changes, preventing accidental data loss. |

### Resource Scheduling

| Feature | Description |
| --- | --- |
| **Add Resource Search** | Search and add individual Project Resources or entire Teams (with "(Team)" suffix). Toggle "Show Community Users" to include external portal users. |
| **Scheduling Modes** | Choose from Normal, Fixed Effort, Fixed Duration, % Actual Workday, or Manual scheduling modes per task. |
| **Assigned Resources Table** | Sortable table with inline editing for role, dates, hours, and percentage. Includes owner assignment, hold toggle, and over-scheduling warnings. |
| **Per-Row Actions** | Edit Schedule, Assignment Split, Align Scheduled with Logged hours, and Task Assignment Schedule — accessible from each resource row's action menu. |
| **Available Resources** | View all available project resources with scheduled and available hours. Search by Teams, Roles, Skills, and Status. |
| **Swap and Reassign** | Reassign a task's resource directly from the Schedule tab. |

### Time Tracking

| Feature | Description |
| --- | --- |
| **Timer Widget** | Built-in play/stop timer for real-time time tracking with automatic hour logging. |
| **Time Entry Management** | Add, edit, and delete time entries. Total hours displayed as a badge on the Time tab. |
| **Timesheet Protection** | Submitted, approved, and invoiced timesheet entries are protected from editing and deletion. |
| **Timesheet Detail Field Set** | Admin-configurable columns on the Time tab via the Timesheet Detail field set. |

### Collaboration & Documentation

| Feature | Description |
| --- | --- |
| **Checklist Tab** | Create and manage task checklists with a counter badge showing open items on the tab. |
| **Notes Tab** | Rich Text Area notes with auto-save and an expand modal for full-screen editing. |
| **Chatter Tab** | Salesforce Chatter feed integrated directly into the side panel for in-context collaboration. |
| **Files Tab** | Manage file attachments (available in Kanban and Board views). |
| **Subtasks Tab** | Create and manage subtasks (available in Kanban and Board views). |

### Task Dependencies & Scheduling

| Feature | Description |
| --- | --- |
| **Predecessor Tab** | Manage task dependencies with lag values (available in Workspace view). |
| **Repeat Tab** | Configure recurring task patterns. |

### Financial Tracking

| Feature | Description |
| --- | --- |
| **Spend Tab** | Read-only financial metrics driven by the Task Financials field set, including hours, costs, revenue, and billable amounts. |

### Task Lifecycle

| Feature | Description |
| --- | --- |
| **Delete Task** | Delete tasks with confirmation dialog showing affected child tasks. Permission-based: visible to Project Admins, Task Owners, and Project Owners. |

### Admin Configuration

| Feature | Description |
| --- | --- |
| **Tab Visibility** | 13 toggle checkboxes on Klient User Configuration to show/hide individual tabs per user or profile. |
| **Default Tab** | Configure whether the Time or Schedule tab opens by default. |
| **Field Set Customization** | Four field sets control tab content: Task Detail (Details), Task Financials (Spend), Subtask Details (Subtasks), and Timesheet Detail (Time). |

## Documentation

The following documentation is available for Task Side Panel:

- **Quick Start Guide** — Get started in 5 minutes
- **Feature Reference Guide** — Comprehensive documentation of all 43 sub-features
- **Admin Guide** — Setup, permissions, and troubleshooting
