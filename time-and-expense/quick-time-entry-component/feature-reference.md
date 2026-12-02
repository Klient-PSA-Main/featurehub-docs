---
title: "Quick Time Entry Component - Feature Reference"
type: "Feature Reference"
feature: "Quick Time Entry Component"
category: "Time & Expense"
published: "2026-12-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009PaHKAU"
keywords: "quick time entry, feature reference, time tracking, timer, task side panel, field set, timesheet, Salesforce PSA, project time, Quick Time project list, Pipeline assignments, Close Time Entry, quick_Time_Entry, My Timesheet filter"
---

# Quick Time Entry Component - Feature Reference

> Complete reference for Quick Time Entry Component capabilities: time entry form, built-in timer, Task Side Panel, placement options, and validation rules.

*Feature Reference · [Quick Time Entry Component](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009PaHKAU)*

---

Feature Reference

# Quick Time Entry Component

Comprehensive documentation for all Quick Time Entry Component capabilities organized by category.

Core Interface

[Widget](#quick-time-entry-widget) [Account Lookup](#account-lookup) [Project Selection](#project-selection) [Task Selection](#task-selection) [Milestone Lookup](#milestone-lookup) [Role Selection](#role-selection) [Billable](#billable-checkbox) [Hours Input](#hours-input) [Date Picker](#date-picker) [Notes](#notes-field) [Save](#save-button) [Custom Fields](#custom-fields-via-field-set)

Timer (Stopwatch)

[Start/Play](#start-play-button) [Pause](#pause-button) [Resume](#resume-functionality) [Stop & Save](#stop-and-save) [Display](#timer-display) [Persistence](#state-persistence) [Validation](#timer-validation)

Task Side Panel — Time Tab

[Time Table](#time-entry-table) [Add New Time](#add-new-time-button) [Add/Edit Modal](#add-edit-modal) [Delete](#delete-time-entry) [Sortable Columns](#sortable-columns) [Task Summary](#task-summary) [By Resource](#by-resource-summary) [By Role](#by-role-summary) [Estimated Hours](#task-estimated-hours) [Total Time](#total-time)

Placement & Configuration

[Klient Home](#klient-home-page) [Utility Bar](#utility-bar) [Task Record Page](#task-record-page) [Global Action](#global-action) [Project Typeahead](#enable-project-typeahead) [Picklist Mode](#show-project-task-as-picklist)

Validation & Business Rules

[Assignment Required](#project-assignment-required) [Task Linked](#task-linked-to-project) [Template Restriction](#template-project-restriction) [Archived Restriction](#archived-project-restriction) [Close Time Entry](#close-time-entry-flag) [Approval Lock](#timesheet-approval-lock)

---

## Quick Time Entry Form — Core Interface

The core form fields and controls that make up the Quick Time Entry widget. Available on the Klient Home page (out of the box), Utility Bar (Console Apps only), Global Action, and Task Record Page.

### 1.1 Quick Time Entry Widget

#### What

Lightweight time entry form with Account, Project, Task, Milestone, Role, Billable, Hours, Date, and Notes fields. Each save creates a `Krow__Timesheet_Detail__c` record visible on My Timesheets.

#### Who

All Klient PSA users who log time against projects. Users must have a Project Assignment with a Project Role on the relevant project.

#### Why

Captures project time without navigating away from current work. Reduces context switching and ensures accurate time recording throughout the day.

**How to Use:**

1. Open Quick Time Entry from the Home page, Utility Bar, or Global Action.
2. Select an Account (optional) to filter available projects.
3. Choose a Project and Task.
4. Fill in Role, Hours, Date, and optional Notes.
5. Click **Save** to create the time entry.

Each save creates a separate row on My Timesheets. To log time for multiple tasks, save each entry individually.

![Quick Time Entry form displaying Account, Project, Task, Milestone, Role, Billable, Hours, Date, and Notes fields on the Klient Home page](https://klient.com/wp-content/uploads/2026/07/quick-time-entry-widget-all-fields.png)

### 1.2 Account Lookup

Search and select an Account to filter the list of available projects. When an Account is selected, only projects associated with that Account appear in the Project field. Clearing the Account shows all the projects you can log time to.

### 1.3 Project Selection

Dropdown or type-ahead search for selecting a project. Displays the selected project as a pill. Behavior is controlled by the **Show Project/Task as Picklist** setting in Klient Configuration — when it is on, the field displays as a dropdown picklist; when it is off, the field supports type-ahead search.

**Which projects are listed:** Quick Time lists the projects you have a project assignment on, plus global projects. It leaves out archived projects and templates, projects with **Close Time Entry** ticked on the project, projects where your project assignment has Status **Closed** or **Close Time Entry** ticked, and projects whose start date is in the future. Assignments with Status **Pipeline** or **Soft Booked** are listed, the same as **Booked**. To keep a tentative project out of Quick Time, tick **Close Time Entry** on the project or on the assignment until the work is booked.

When **Show Project/Task as Picklist** is on, the list currently also includes projects where only your assignment has **Close Time Entry** ticked, and projects that have not started yet.

![Klient PSA Quick Time Entry Project field with a partial search term typed and the type-ahead dropdown open showing two matching project results](https://klient.com/wp-content/uploads/2026/07/quick-time-entry-f2-project-typeahead.png)

### 1.4 Task Selection

Dropdown or type-ahead search for selecting a task. Only tasks belonging to the selected project are shown. Like the Project field, behavior is controlled by the Enable Project Typeahead custom setting.

### 1.5 Milestone Lookup

Optional field to associate the time entry with a project milestone. Milestones are filtered to the selected project.

### 1.6 Role Selection

Dropdown or search for the user's project role. The Role field requires a Project Role to be set on the user's Project Assignment (`Krow__Project_Resources__c`). If no role is assigned, this field will be empty.

### 1.7 Billable Checkbox

Mark the time entry as billable or non-billable. May default based on the task's billable setting. Can be overridden by the user on each entry.

### 1.8 Hours Input

Enter the number of hours worked. Supports three input formats:

- **Decimal period:** `1.5` (one and a half hours)
- **Decimal comma:** `1,5` (one and a half hours)
- **Clock format:** `1:30` (one hour thirty minutes)

All three formats represent the same value and are stored identically.

### 1.9 Date Picker

Select the date for the time entry. Defaults to today's date. Use the calendar picker or type the date directly.

### 1.10 Notes Field

Textarea for optional comments or work description. Notes appear on the time entry row in My Timesheets and in the Task Side Panel time table.

### 1.11 Save Button

Creates a `Krow__Timesheet_Detail__c` record. Each save creates a separate row on My Timesheets. After saving, the form resets for the next entry while retaining Account, Project, and Date selections for convenience.

### 1.12 Custom Fields via Field Set

Additional fields configured through the `Krow__Timesheet_Detail_Fieldset` field set on the `Krow__Timesheet_Detail__c` object. Supports all standard field types including picklists, lookups, checkboxes, and text fields. The same field set is shared with My Timesheets and the Task Side Panel Time tab, so fields added here also appear there.

![Quick Time Entry widget showing additional custom fields from the Krow__Timesheet_Detail_Fieldset alongside standard time entry fields](https://klient.com/wp-content/uploads/2026/07/quick-time-entry-widget-all-fields.png)

## Built-in Timer (Stopwatch)

An integrated stopwatch that tracks elapsed time in real time and auto-populates the Hours field when stopped.

### 2.1 Start/Play Button

#### What

Begins tracking time with a real-time HH:MM:SS display. Requires a Project and Task to be selected before the timer can start.

#### Who

Users who prefer tracking actual elapsed time rather than estimating hours after the fact.

#### Why

Ensures accurate time capture for tasks where duration is unpredictable. Eliminates guesswork and rounding.

**How to Use:**

1. Select a Project and Task in the Quick Time Entry form.
2. Click the **Play** button to start the timer.
3. Work on the task while the timer runs.
4. Click **Pause** to temporarily stop, or **Stop** to finish.
5. The Hours field auto-populates with the elapsed time. Click **Save**.

![Quick Time Entry timer in active state showing elapsed time in HH:MM:SS format with pause and stop controls visible](https://klient.com/wp-content/uploads/2026/07/quick-time-entry-timer-running.png)

### 2.2 Pause Button

Temporarily stops the timer without resetting it. The timer display freezes at the current elapsed time. Click the Play button again to resume.

### 2.3 Resume Functionality

Continue timing after a pause. The timer resumes from where it stopped and accurately tracks the total work duration, excluding paused time.

### 2.4 Stop and Save

Stops the timer and auto-populates the Hours field with the total elapsed time (excluding pauses). The user can then adjust the value if needed before clicking Save.

### 2.5 Timer Display

Shows elapsed time in **HH:MM:SS** format, updating in real time. The display is visible on the Quick Time Entry component while the timer is running.

### 2.6 State Persistence

Timer state is saved in browser cookies. If you navigate to another page or tab within Salesforce, the timer continues running and its state is preserved. Note: closing the browser or clearing cookies will reset the timer.

### 2.7 Validation

The Play button is disabled until a Project (and Task, if required by settings) is selected. This ensures every timed entry is associated with the correct project and task from the start.

## Task Side Panel — Time Tab

View and manage time entries for a specific task from the Task Side Panel. Accessed from Project Workspace, Kanban, or Resource Planner — **not** from the Task record page.

### 3.1 Time Entry Table

#### What

Displays all time entries for the selected task in a table with Date, Resource, Role, Hours, and Notes columns. Supports sorting and inline actions.

#### Who

Project managers reviewing time logged against tasks, and team members verifying their own entries.

#### Why

Provides a consolidated view of all time entries for a task without leaving the project workspace. Enables quick review and editing.

**How to Use:**

1. Open the Task Side Panel from Project Workspace, Kanban, or Resource Planner.
2. Click the **Time** tab.
3. Review time entries in the table. Click column headers to sort.
4. Click an entry to edit, or use the remove icon to delete.

![Task Side Panel Time tab displaying a table of time entries with Date, Resource, Role, Hours, and Notes columns](https://klient.com/wp-content/uploads/2026/07/quick-time-entry-f5-time-entry-table-scaled.png)

### 3.2 Add New Time Button

Opens the Add/Edit modal pre-filled with the current task. Click **+ Add New Time** at the top of the Time tab to create a new entry without leaving the side panel.

### 3.3 Add/Edit Modal

A modal form for creating or editing time entries. Fields include Hours, Date, Resource, Role, Billable, and Notes. When editing an existing entry, all fields are pre-populated with current values.

![Task Side Panel Add/Edit modal for creating or modifying a time entry with form fields for Hours, Date, Resource, Role, and Notes](https://klient.com/wp-content/uploads/2026/07/quick-time-entry-f6-add-edit-time-entry.png)

### 3.4 Delete Time Entry

Remove a time entry using the close/remove icon on the entry row. A confirmation prompt appears before the record is deleted. Deleted entries cannot be recovered.

### 3.5 Sortable Columns

Click any column header (Date, Resource, Role, Hours, Notes) to sort the time entry table in ascending or descending order. Useful for finding the most recent entries or identifying the highest-hour entries.

### 3.6 Task Summary: Scheduled vs Logged

A collapsible section at the bottom of the Time tab comparing planned (scheduled) hours against actual (logged) hours for the task. Helps identify tasks that are over or under budget.

![Task Side Panel Time tab bottom section showing collapsible Task Summary with Scheduled vs Logged hours comparison](https://klient.com/wp-content/uploads/2026/07/quick-time-entry-f7-task-summary.png)

### 3.7 By Resource Summary

Table within the Task Summary showing Resource, Role, Scheduled, and Logged hours for each team member who has logged time on the task.

### 3.8 By Role Summary

Table within the Task Summary showing Role, Scheduled, and Logged hours grouped by project role rather than individual resource.

### 3.9 Task Estimated Hours

Read-only display of the task's estimated hours as defined on the task record. Provides context for evaluating whether logged time is on track.

### 3.10 Total Time

Read-only display of the total hours logged on the task across all resources. Updated automatically as time entries are added, edited, or deleted.

Custom fields added to the `Krow__Timesheet_Detail_Fieldset` field set appear on Quick Time Entry, My Timesheets, and the Task Side Panel Time tab. The Task Side Panel automatically excludes Billable, Project Resource, and Project Role, since those are already rendered as dedicated fields in the form.

## Placement and Configuration

Options for where and how to deploy the Quick Time Entry component, plus key custom settings that control its behavior.

### 4.1 Klient Home Page

Quick Time Entry is available out of the box on the managed Klient Home page. No admin setup is required — users see the widget immediately after Klient PSA installation.

### 4.2 Utility Bar

Quick Time Entry can be added to the Utility Bar in **Console Apps only**. The out-of-the-box managed Klient apps cannot be modified, so this requires creating a custom Console App and adding the Quick Time Entry component to its Utility Bar configuration.

![Quick Time Entry widget displayed in the Salesforce Console App Utility Bar at the bottom of the screen for persistent access](https://klient.com/wp-content/uploads/2026/07/quick-time-entry-f8-utility-bar.png)

### 4.3 Task Record Page

Quick Time Entry can be added as a Lightning component on the Task (`Krow__Task__c`) record page via Lightning App Builder. This pre-fills the Project and Task fields based on the record context.

### 4.4 Global Action

Quick Time Entry can be configured as a Global Action for quick access from any record's action bar or the global actions menu in the navigation bar.

### 4.5 Enable Project Typeahead

A custom setting that controls whether the Project and Task fields use type-ahead search (enabled) or dropdown picklist (disabled). When enabled, users can type to search; when disabled, all options appear in a dropdown list.

### 4.6 Show Project/Task as Picklist

Custom setting for picklist mode on the component. When active, Project and Task fields render as standard picklist dropdowns rather than type-ahead search fields.

## Validation and Business Rules

Rules enforced by the system when creating or editing time entries. These validations protect data integrity and enforce project governance.

### 5.1 Project Assignment Required

Users must have a Project Assignment (`Krow__Project_Resources__c`) **and** a Project Role on that assignment to log time against a project. Without both, the user cannot select the project in Quick Time Entry.

### 5.2 Task Linked to Project

Tasks must be associated with a project. Attempting to log time against an unlinked task produces the error: *"Task is not linked to a project."*

### 5.3 Template Project Restriction

Time cannot be logged against template projects. Attempting to do so produces the error: *"You cannot enter time on a Template Project."*

### 5.4 Archived Project Restriction

Time cannot be logged against archived projects. Archived projects are excluded from the Project selection in Quick Time Entry.

### 5.5 Close Time Entry Flag

When `Krow__Closed_for_Time_Entry__c` is checked on the Task Assignment, no new time entries can be logged for that task. **Important:** this flag does not automatically revert when the task is reopened — an admin or project manager must manually uncheck it.

### 5.6 Timesheet Approval Lock

When a timesheet is submitted and approved, all associated time entries become read-only. Users cannot edit, delete, or add time entries to an approved timesheet period until the approval is recalled or rejected.

## Quick Reference Index

| # | Feature | Category | Key Detail |
| --- | --- | --- | --- |
| 1.1 | [Quick Time Entry Widget](#quick-time-entry-widget) | Core Interface | Main form with all input fields for logging time |
| 1.2 | [Account Lookup](#account-lookup) | Core Interface | Filters project list by selected Account |
| 1.3 | [Project Selection](#project-selection) | Core Interface | Dropdown or typeahead controlled by custom setting |
| 1.4 | [Task Selection](#task-selection) | Core Interface | Shows tasks for selected project |
| 1.5 | [Milestone Lookup](#milestone-lookup) | Core Interface | Optional milestone association |
| 1.6 | [Role Selection](#role-selection) | Core Interface | Requires Project Role on assignment |
| 1.7 | [Billable Checkbox](#billable-checkbox) | Core Interface | May default from task settings |
| 1.8 | [Hours Input](#hours-input) | Core Interface | Supports decimal period, comma, and clock formats |
| 1.9 | [Date Picker](#date-picker) | Core Interface | Defaults to today |
| 1.10 | [Notes Field](#notes-field) | Core Interface | Optional work description |
| 1.11 | [Save Button](#save-button) | Core Interface | Creates Krow__Timesheet_Detail__c record |
| 1.12 | [Custom Fields via Field Set](#custom-fields-via-field-set) | Core Interface | Krow__Timesheet_Detail_Fieldset on Krow__Timesheet_Detail__c |
| 2.1 | [Start/Play Button](#start-play-button) | Timer | Requires Project and Task before starting |
| 2.2 | [Pause Button](#pause-button) | Timer | Temporarily stops without resetting |
| 2.3 | [Resume Functionality](#resume-functionality) | Timer | Continues from paused state |
| 2.4 | [Stop and Save](#stop-and-save) | Timer | Auto-populates Hours field |
| 2.5 | [Timer Display](#timer-display) | Timer | HH:MM:SS real-time display |
| 2.6 | [State Persistence](#state-persistence) | Timer | Saved in browser cookies |
| 2.7 | [Validation](#timer-validation) | Timer | Play disabled until Project/Task selected |
| 3.1 | [Time Entry Table](#time-entry-table) | Task Side Panel | Date, Resource, Role, Hours, Notes columns |
| 3.2 | [Add New Time Button](#add-new-time-button) | Task Side Panel | Opens modal pre-filled with current task |
| 3.3 | [Add/Edit Modal](#add-edit-modal) | Task Side Panel | Create or edit time entries |
| 3.4 | [Delete Time Entry](#delete-time-entry) | Task Side Panel | Requires confirmation before deletion |
| 3.5 | [Sortable Columns](#sortable-columns) | Task Side Panel | Click headers to sort asc/desc |
| 3.6 | [Task Summary](#task-summary) | Task Side Panel | Scheduled vs Logged comparison |
| 3.7 | [By Resource Summary](#by-resource-summary) | Task Side Panel | Hours by team member |
| 3.8 | [By Role Summary](#by-role-summary) | Task Side Panel | Hours by project role |
| 3.9 | [Task Estimated Hours](#task-estimated-hours) | Task Side Panel | Read-only from task record |
| 3.10 | [Total Time](#total-time) | Task Side Panel | Sum of all logged hours |
| 4.1 | [Klient Home Page](#klient-home-page) | Configuration | Available out of the box |
| 4.2 | [Utility Bar](#utility-bar) | Configuration | Console Apps only; requires custom app |
| 4.3 | [Task Record Page](#task-record-page) | Configuration | Via Lightning App Builder |
| 4.4 | [Global Action](#global-action) | Configuration | Access from any record's action bar |
| 4.5 | [Enable Project Typeahead](#enable-project-typeahead) | Configuration | Controls typeahead vs dropdown |
| 4.6 | [Show Project/Task as Picklist](#show-project-task-as-picklist) | Configuration | Picklist mode for Project/Task fields |
| 5.1 | [Project Assignment Required](#project-assignment-required) | Validation | Assignment + Role needed |
| 5.2 | [Task Linked to Project](#task-linked-to-project) | Validation | Error if task unlinked |
| 5.3 | [Template Project Restriction](#template-project-restriction) | Validation | Cannot log time on templates |
| 5.4 | [Archived Project Restriction](#archived-project-restriction) | Validation | Archived projects excluded |
| 5.5 | [Close Time Entry Flag](#close-time-entry-flag) | Validation | Krow__Closed_for_Time_Entry__c blocks new entries |
| 5.6 | [Timesheet Approval Lock](#timesheet-approval-lock) | Validation | Approved timesheets are read-only |

**Total Features: 40**
