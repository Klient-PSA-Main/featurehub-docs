---
title: "Klient 51.3 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009WzxKAE"
keywords: "my timesheet new interface, group timesheet rows by project task, edit project task in comment mode, project agent ai workspace, drag drop avatar task assignment, quickbooks receipt sync, resource planner role grouping, upgrade to 51.3, kanban preset sharing"
---

# Klient 51.3 Release Notes

> This release transforms daily workflows with a modernized My Timesheet interface featuring intelligent grouping and enhanced Comment Mode editing, one-click AI assistance through the integrated Project Agent in Workspace

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009WzxKAE)*

---

Released on: March 12, 2026

# 🔥 My Timesheet : UI Modernization

The My Timesheet page has been refreshed with a cleaner, more intuitive interface.

The header now features an inline metrics bar that shows logged hours, utilization percentage, and billable vs. non-billable hours, with a progress bar and tooltips, replacing the previous badge boxes. Status labels now display as styled pills (Saved, Submitted, Approved, Rejected, Recalled).

View options such as Hide Weekends, Comments Mode, and other toggles have been consolidated behind a gear icon to reduce toolbar clutter. Today's date column is highlighted with a blue top border for easier orientation, and comment icons now change from slate to blue when a note is present.

Save interactions are also improved — a spinner remains visible for the full save duration, and buttons are disabled until saving is complete, preventing accidental double submissions.

![Screenshot 2026-03-11 at 8.13.28 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000vmdr5&d=%2Fa%2FN300000JOOmE%2FnsT3RN4ZQBu2EYi6PCjNPU6v1_hgEIfIUUohTv.MFkI&asPdf=false)

# 💡My Timesheet: Modify lines in comments mode.

Comment Mode in My Timesheet is no longer just for adding notes. You can now change Project and Task assignments, add new rows, and take quick actions — all without leaving Comment Mode.

**What's New:**

Editable Project and Task Fields

The Project and Task columns are now editable dropdowns directly in Comment Mode. Select a different Project and the Task dropdown automatically filters to show only the tasks associated with that Project.

**Add New Rows:**

You can now add new timesheet rows while in Comment Mode — no need to switch back to the standard view.

**Quick Actions Menu in Comment Mode:**

The kebab menu (⋮) available in standard view is now also available in Comment Mode. Each row provides the same quick access to View Project, View Task, View Timesheet, and Delete Row actions — without switching views.

**Status Protection:**

Rows with a Submitted or Approved status remain read-only to protect entries already in the approval workflow.![K - Modify Lines in Comments Mode-Image - 1.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dM2U&feoid=00N1P00000A2Spm&refid=0EMN300000alZ7F)

# 🔥💡My Timesheet: Group Rows by Project and Task

Timesheet entries can now be grouped by Project and Task combination using a new Group Rows icon in the timesheet panel. When enabled, rows sharing the same Project and Task are consolidated under a single header that displays aggregated daily and weekly hours, reducing visual clutter and making it easier to review logged time at a glance.

Each group can be expanded or collapsed independently, with states saved across sessions. Child rows retain full edit and delete functionality, and grouping automatically updates when rows are added, edited, copied from a previous week, or copied from a schedule.

![Screenshot 2026-03-11 at 8.21.45 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000vmYoB&d=%2Fa%2FN300000JORQj%2FLva74IdSsYEwkBuQUpiNKpBZR__bCy8KmVRRGDLRjxs&asPdf=false)

# 💡Resource Planner: Group by Role and Sort by Role

The Global Resource Planner now supports grouping and sorting by Role, giving teams clearer visibility into capacity and utilization across role types.

- Group by Role organises the planner into a three-level hierarchy — Roles at the top, Resources in the middle, and Project assignments at the bottom — with hours aggregated upward through each level. This option is available in the Settings panel alongside the existing Resource and Project grouping options.
- Sort by Role allows the planner grid to be sorted by Role Name, Resource Name, or Hours in ascending or descending order. Sort preferences adjust automatically when switching between grouping views.

![Screenshot 2026-03-11 at 6.19.01 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000vlXxW&d=%2Fa%2FN300000JNyq9%2FHXGp6PSGcvXxlspovifpEdYL871o0A4TFhF1m2OJSFU&asPdf=false)

# Resource Planner: Display Density Options - Compact and Comfy Views

Introduced a new Display Density feature in Resource Planner, allowing users to toggle between Compact and Comfy viewing modes. This enhancement provides flexibility in how Resource Planner controls and options are displayed, enabling users to choose the interface layout that best suits their workflow and screen space preferences.

**Key Features:Display Density:** A new Display Density icon has been added to the Resource Planner toolbar, offering two viewing modes:

- **Compact** (default): Settings and display options are accessible through organized panels, providing a cleaner, more streamlined interface with more screen space for viewing resource allocations

![Screenshot 2026-02-27 at 2.05.24 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000v6Q2F&d=%2Fa%2FN300000IycCv%2FE21A.9gqsPPzTc41XwaJXwxeFUYbUNWNyqofm0bCcaY&asPdf=false)

- **Comfy**: All settings and toggle options are displayed directly in the header toolbar as individual buttons and dropdowns, providing immediate visibility and quick access to all controls without requiring additional clicks

![Screenshot 2026-02-27 at 2.03.16 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000v6KGB&d=%2Fa%2FN300000IycEX%2FV6FUT_kYQxZDYdEbiYN.UnP0dDOBbWF7Vk4QyZlZi_E&asPdf=false)

**Preset Support:** The selected display density preference can be saved in Resource Planner presets, ensuring your preferred view mode is automatically applied when loading saved presets.

**Applies To:** The Display Density feature is available in both Global Resource Planner and Project Resource Planner across all views (Planned, Scheduled, Availability, and Utilization).

**How to Use:**

1. Navigate to Global Resource Planner or Project Resource Planner
2. Click the Display Density icon in the toolbar (grid icon)
3. Select either "Compact" or "Comfy" from the dropdown
4. The interface updates immediately to reflect your selection
5. Save your preference in a preset for future use

# Klient Task: Time Tab Enhancement with Scheduled vs Logged Hours Summary

Enhanced the Time Tab in the Side Task Panel to provide better visibility into task effort planning and tracking. The updated Time Tab now displays estimated hours, includes a comprehensive scheduled vs logged hours summary, and provides enhanced time entry details for improved time management and analysis.

**Key Enhancements:Estimated Hours Display:** A new read-only "Estimated Hours" field appears between the timer controls and Total Time field, giving users quick visibility into planned effort without navigating to the Details tab.

**Summary: Scheduled vs Logged Section:** A new collapsible summary section appears below the time entries table with two side-by-side cards:

- **By Resource Card**: Shows each resource's name, role, scheduled hours (from Task Assignment Schedules), and logged hours (from Time Entries)
- **By Role Card**: Shows aggregated scheduled and logged hours grouped by role

![rtaImage (1).jpeg](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000vg43G&d=%2Fa%2FN300000JKrRq%2FmtgJdEa5L0bdKg90.hOGJJftc8W_zhXxLoXUqmxE7nI&asPdf=false)

Users can click the summary header to expand/collapse the section (default: expanded). The summary automatically hides when the Add New Time form is open.

**Enhanced Time Entries Table:** Three new columns have been added to the time entries table:

- **Resource**: Displays the resource name (with full name visible on hover)
- **Role**: Shows the resource role
- **Notes**: Displays time entry notes (truncated at 50 characters with full text visible on hover)

**Table Sorting:** All table columns are now sortable—click any column header (Date, Resource, Role, Hours, Notes) to sort. Arrow icons (↑/↓) indicate the current sort column and direction. By default, entries are sorted by Date descending, showing the most recent entries first for easier access to recently logged time.

**User Benefits:**

- Quickly identify variances between planned (scheduled) and actual (logged) hours
- See who logged time and in what role without opening individual entries
- Review time entry notes directly in the table
- Find recent time entries faster with most recent entries appearing first
- Analyze time data from different perspectives using flexible sorting

**How to Access:**

1. Open any task in the Task Side Panel
2. Navigate to the Time tab
3. View the Estimated Hours field, enhanced time entries table with new columns, and the Summary section below the table

# Workspace: Undo and Redo Support for Task Field Edits

Introduced undo and redo functionality for task field edits in the Workspace Gantt view, allowing users to quickly reverse or reapply changes using familiar keyboard shortcuts. This enhancement provides greater confidence when editing tasks, enabling users to experiment with changes and easily revert them if needed.

**Supported Operations:Inline Cell Edits:** Undo and redo support for all standard field types including text fields, dates, dropdowns, numbers, checkboxes, duration, progress percentage, and status.

![NewGIF13-ezgif.com-optimize (2).gif](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000vWnUc&d=%2Fa%2FN300000JFYmP%2F3vaUZxlsuDzrZxt7ShDGHc9ICUx9YaLel3OTCyy0QTU&asPdf=false)

**Timeline Drag Operations:**

- Task move (dragging a task to change start date)
- Task resize (dragging the task bar end to change duration)

**Context Menu Status Changes:** Status updates made via right-click context menu can be undone and redone.

**Mass Field Updates:** When updating multiple tasks at once, a single undo operation (Ctrl+Z) reverts all changes from that batch operation.

**Assignment Hour Edits:** Changes to assignment hours in the assignment columns, including both existing and new assignments.

**Operations Not Tracked:**

The following operations are not tracked for undo/redo in this release:

- **Task Creation/Deletion**: Adding or deleting tasks
- **Task Reordering**: Drag-and-drop to move tasks to different positions in the hierarchy
- **Side Task Panel Actions**: Changes made through the Side Task Panel (such as status changes, hours scheduled, or time logged)
- **Assignee Changes**: Drag-drop avatar assignments and modal-based assignee additions/replacements
- **Description/Rich Text Fields**: Description and other Rich Text Area fields save directly to Salesforce via a separate editor
- **Lookup/Reference Fields**: Fields that open a lookup search dialog
- **Lag Edits**: Changes to predecessor lag values

**Keyboard Shortcuts:**

- **Undo**: Ctrl+Z (Windows) / Cmd+Z (Mac)
- **Redo**: Ctrl+Y (Windows) / Cmd+Y (Mac)
- **Redo (Alternative)**: Ctrl+Shift+Z (Windows) / Cmd+Shift+Z (Mac)

**Smart Context Awareness:**

- Shortcuts are automatically disabled when typing in input fields or text areas to prevent accidental undo/redo
- Shortcuts are disabled when modals or dialogs are open
- Each undo/redo action automatically saves changes to Salesforce
- Undo/redo functionality continues to work seamlessly after adding or removing columns in the Gantt+Assignment view

**Onboarding Coachmark:** When users first access Project Workspace or Editable Workspace after the upgrade, a helpful coachmark appears in the middle of the toolbar, introducing the undo/redo feature and explaining the keyboard shortcuts. Users can dismiss the coachmark by clicking "Don't show again" to prevent it from appearing in future sessions.

![Screenshot 2026-02-26 at 4.33.03 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000v2WUR&d=%2Fa%2FN300000IwCHl%2FdP0A_X3sG7eXYhGf_BxOVTo5eobFVIk_nayLH1yaY4g&asPdf=false)

**Shortcuts Legend:** The undo and redo keyboard shortcuts are now documented in the Shortcuts Legend panel, accessible via the keyboard icon in the Workspace toolbar.

![Screenshot 2026-02-26 at 4.38.21 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000v2ik6&d=%2Fa%2FN300000IwBqM%2FQ4SOFyYLbxKb49pRZlEevzBBeflR.0KowHjEJgbJ_Fk&asPdf=false)

**How to Use:**

1. Make changes to task fields in the Workspace Gantt view
2. Press Ctrl+Z (or Cmd+Z on Mac) to undo the most recent change
3. Press Ctrl+Y (or Cmd+Y on Mac) to redo a change that was undone
4. Continue using undo/redo to navigate through your edit history
5. Each undo/redo action automatically saves to Salesforce

# Improve It v51.3

## Timesheet Configuration: Updated Label and Description for SCH/BILL/VAR Display Setting

Updated the custom setting label and description in Klient Timesheet Configuration to provide clearer guidance on the SCH/BILL/VAR column display functionality.

**Changes Made:**

- **Label Updated**: From "Display Task Hours on Timesheet" to "Show SCH/BILL/VAR on Timesheet Approval"
- **Description Updated**: Now clearly explains that when enabled, the SCH (Scheduled), BILL (Billable Log), and VAR (Variance) columns will be displayed in the Time Entry modal on the Mass Timesheet Approval page (accessed by clicking the clock icon to view individual time entries)

**What This Setting Controls:** When enabled, users viewing time entries on the Mass Timesheet Approval page will see three additional read-only columns:

- **SCH** – Task Assignment Scheduled hours
- **BILL** – Billable hours logged
- **VAR** – Variance between scheduled and logged hours

These columns help approvers understand the context of time entries against task budgets.

## 🚨Jira Time Tracker: Jira Sync Mode for Projects

**🚨Upgrade Consideration:**

Introduced a new custom setting in **Krow__Krow_Configuration__c** named **Krow__Enable_Sync_for_Jira_Time_Tracker_App__c**. This is an **org-level custom setting** that determines the Jira sync mode for the Jira app.

If a customer has **Jira Sync package** and wants to use the Jira sync mode in the Jira app, they will need to enable this setting.

- **If the setting is TRUE:** The Jira app will display projects based on the sync configuration — meaning projects where the **Jira Project ID field matches the current Jira project ID** where the app is opened. It will also show **tasks that have “Enable in Jira for Time Entry” set to true**.
- **If the setting is FALSE:** Projects and tasks will be displayed based on **Project Assignments and Task Assignments**.

## 💡My Timesheet: Visual Highlighting for PTO and Holiday Days

Enhanced the My Timesheet page with visual highlighting to make PTO and Holiday days stand out at a glance. Day columns now display a light purple background when they contain PTO or Holiday hours, making it easy to identify non-working days without scanning individual rows.

**Key Features:**

- **PTO days** – Display with a light purple background in the date column
- **Holiday days** – Display with a light purple background in the date column
- Highlighting appears in both standard view and Comments Mode

![Screenshot 2026-03-13 at 5.52.21 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000vwbOC&d=%2Fa%2FN300000JTfUg%2FBgjLTIPr3P.izMhCQ0cmVJZmFNMrONIExAHyHHcei3A&asPdf=false)

This visual distinction helps users quickly identify their time-off days when reviewing their weekly timesheet, improving the overall readability and usability of the timesheet interface.

**How to Access:** Navigate to My Timesheet and view any week containing PTO or Holiday entries. The highlighting automatically appears on the corresponding date columns.

## 🚨🔥💡Kanban: Enhanced Sorting with Additional Field Types

Enhanced Kanban board sorting functionality to support additional field types beyond date fields, providing users with more flexible options for organizing and prioritizing tasks. Previously, Kanban cards could only be sorted by date-based fields. This enhancement expands sorting capabilities to include task-specific fields for better task management and prioritization.

**Newly Added Sort By Options:**

- **Task Name** – Alphabetically sort tasks (A→Z or Z→A) for easier navigation
- **Status** – Alphabetically sort tasks by their current status (A→Z or Z→A)
- **Priority** – Alphabetically sort by priority level (A→Z or Z→A)
- **Estimated Hours** – Numerically sort by estimated effort (ascending or descending)
- **Hours Logged** – Numerically sort by actual time logged (ascending or descending)

![NewGIF14-ezgif.com-optimize.gif](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000wGgRi&d=%2Fa%2FN300000JdN9t%2FKiE7JJb5jOcFr2UZlwjQNuWe1yrHMqSBb3r9fSE_Drg&asPdf=false)

**How to Use:**

1. Navigate to any Kanban board (Project Kanban or Global Kanban)
2. Click the Settings (gear) icon in the top-right corner
3. Use the "Group By" dropdown to select how you want to group your tasks
4. Use the "Sort By" dropdown to select your preferred sorting field
5. Use the "Sort Order" dropdown to choose Ascending (ASC) or Descending (DESC)
6. Tasks will automatically re-order based on your selection

**Additional Notes:**

- All sorting options support both ascending and descending order
- Field-Level Security is respected—users only see sort options for fields they can access
- Applies to both Project Kanban and Global Kanban views

**🚨Upgrade Consideration:**

Existing customers need to manually add the new sorting fields to the "Kanban Sorting Fields" fieldset to make them available in Kanban sorting options. Navigate to Setup > Object Manager > Klient Task > Field Sets > Kanban Sorting Fields, then drag the desired fields (Task Name, Status, Priority, Estimated Hours, Hours Logged) from the available fields list into the fieldset.

## 🔥Kanban Preset: Share Saved Views with Your Team

Stop recreating the same Kanban Board views across your team. Preset owners can now share their saved views directly with project team members — so everyone stays aligned without the extra setup.

**Share Presets with Team Members**

A new Share button now appears in the preset toolbar. Click it to open the Sharing Settings dialog and choose who can see your saved view:

- Only I can see this preset — Keeps the preset private (default).
- All Project Resources can see this preset — Share with everyone assigned to the project.
- Only Internal Project Resources can see this Preset — Share with internal project resources only.
- Only External Project Resources can see this Preset — Share with external project resources only. Note: Only project resource users with a Community Plus license will be able to see shared presets.
- Share preset with list of Project Resources — Select specific project resources to share with.

Once shared, the preset automatically appears in each recipient's preset dropdown — no action needed on their end.![Screenshot 2026-03-18 at 2.19.38 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000wH2Di&d=%2Fa%2FN300000JdNOP%2FZVphhuWYmyNKjxgXcSsfSlkDQ9JqPQjYGGj07PLfTqQ&asPdf=false)

**Ownership and Permissions**

Only the preset owner can modify sharing settings. Recipients can use the shared preset to view the board but cannot change who it is shared with.

## 💡Project Import Wizard: Support for Completed and Archived Projects

Enhanced the Project Import Wizard to support importing tasks from completed and archived projects. Previously, the Existing Projects tab only displayed active projects. This enhancement allows users to reuse task structures from successfully delivered or archived projects without needing to keep them active.

**Key Enhancements:Default View:** By default, the Existing Projects tab displays only active projects, reducing initial list clutter while showing the most relevant projects for import.

**Enhanced Filter Options:** The existing Filter functionality in the Existing Projects tab has been enhanced with a new Project Status section, providing granular control over which projects are displayed:

- **Project Status Filters** (new): Select from multiple status options to filter projects by their current status
- **Category Filters** (existing): Filter by Internal, Customer, or Onboarding categories
- By default, Complete, Archived and Canceled projects are unchecked, but can be easily included by checking the appropriate filter options

![Project Import Wizard - Allow to import completed projects-Image - 1.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000v6DEi&d=%2Fa%2FN300000IyaZJ%2FBhxU4e8hTVN6Zoi.CzUFuGUkdIbszySK0zPZfv66Rs4&asPdf=false)

**Filter Logic:** The filter operates with the following logic:

- **OR between statuses**: Selecting multiple project statuses (e.g., Not Started, In Progress, Complete) will show projects matching any of the selected statuses
- **AND with Archived**: The Archived filter works independently and is combined with status filters using AND logic. For example, selecting "Complete" and "Archived" will show only archived projects that also have a Complete status

**Status Column:** A new Status column has been added to the Existing Projects table (alongside Name and Category), displaying each project's current status with color-coded badges based on the Project Status color mapping configuration.

![Screenshot 2026-02-27 at 12.04.45 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000v6NCQ&d=%2Fa%2FN300000Iyaav%2FuNqVpXL_9Cvop1EruqF8z1MJbb3x5tMCx.Ib_J5AOUA&asPdf=false)

**Enhanced Search:** The search functionality queries all projects (Active, Complete, and Archived) regardless of current filter settings, ensuring users can find any project by searching even if it's Complete or Archived.

**How to Use:**

1. Navigate to Project Import Wizard
2. Click on the "Existing Projects" tab
3. Click the Filter icon to access filter options
4. Check "Complete" and/or "Archived" to include completed or archived projects in the list
5. Select the desired project to import tasks from

This enhancement enables teams to efficiently reuse proven task structures and project templates from previously completed work.

## Project Analytics: Enhanced Task Visibility with Summary Section

Enhanced the Project Analytics component with a new Task Summary section, providing project managers with instant visibility into task distribution and status directly from the Project record page.

**Task Summary Metrics:** The Task Summary section displays three key task counts:

- **Total Tasks** – All tasks on the project
- **Open Tasks** – Incomplete tasks
- **Completed** – Finished tasks

![Screenshot 2026-02-25 at 4.40.10 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000uyXVW&d=%2Fa%2FN300000ItQPJ%2FtdPCjxuhM7u2YgfrckmLMJ9V6aqCdwQW8qjo1d53z3A&asPdf=false)

Click any count to open a modal showing the relevant task list with Task Name, Status, Due Date, and Owner. Within the modal, task names are clickable links that open the task record in a new tab.

![Screenshot 2026-02-25 at 4.40.58 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000uyYsz&d=%2Fa%2FN300000ItQQv%2F58v2PrQkv6wL3Nu7QJiJ1b1dXEDPHm7ze1Gtn0S335I&asPdf=false)

**How to Access:** Open any Project record and locate the Project Analytics component. The Task Summary section appears within the component.

**Additional Notes:**

- Counts display as 0 when no tasks exist
- Modal displays "No tasks found" when no tasks match the filter
- Task lists respect user profile permissions
- This feature activates automatically on all Project record pages that include the Project Analytics component.

## Klient Task: Checklist Order Preserved During Task Template Insertion

Fixed an issue where Task Checklist items lost their sort order when inserting tasks from templates or cloning projects. Previously, checklist items were ordered only by their creation date, ignoring any custom ordering set by users in the source task or template. The system now preserves the original checklist item order during task template insertion and project cloning operations, ensuring checklists appear in the same sequence as the source.

## Klient Task: Estimated Hours Field in Assigned Resource Table

Enhanced the Assigned Resource table on the Schedule Tab with a new "Est. Hours" column, allowing users to view and update estimated hours directly within the task assignment interface. The field automatically populates with the value from the Task Assignment's Estimated Hours field and can be edited inline for quick adjustments.

![Screenshot 2026-02-25 at 4.49.34 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000uyBeh&d=%2Fa%2FN300000ItQCQ%2F0xdhyp7beKbipNnlGcgWA4qme._Fx8Qsojidi_sbUvM&asPdf=false)

**How to Access:**

1. Open any task in the Side Task Panel
2. Navigate to the Schedule Tab
3. View the Assigned Resource table with the new "Est. Hours" column
4. Click on the field to edit and update the estimated hours as needed

## 🔥Workspace: Copy Task Assignments via Avatar Drag and Drop

Introduced the ability to copy task assignments from one task to another by dragging team member avatars in the Project Workspace Gantt view. This streamlines the workflow when the same resource needs to be assigned to multiple tasks—instead of opening the assignment modal, searching for the resource, and adding them manually for each task, users can now simply drag the avatar from one task row and drop it onto another.

**Key Capabilities:Drag Avatars to Copy Assignments:** Drag a team member's avatar from any task's Assignee column and drop it onto another task row to copy that assignment. When dropping onto a task without existing assignees, the user becomes the Task Owner. When dropping onto a task with existing assignees, the user is added as a Contributor.

**Visual Drop Indicators:**

- **Green dashed border** – Appears on valid drop targets during drag operation
- **Red dashed border** – Appears on invalid targets (same task, or when the user is already assigned to that task)

![NewGIF12-ezgif.com-optimize.gif](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000v2Zk2&d=%2Fa%2FN300000IwA33%2Fh5entzdZ.Z3Ufr4nkNb1YT87Abo6YnjdLiAVEt8I_.w&asPdf=false)

**Instant Visual Feedback:** The avatar appears immediately on the target task. If the assignment cannot be completed, the change is automatically reversed to maintain data integrity.

**Smart Validation:** Prevents duplicate assignments—attempting to drop onto a task where the resource is already assigned is prevented.

**Consistent Sorting:** Assignees are sorted consistently (owners first, then alphabetically by name) across the column display, drag operations, and the Show Assignees modal.

**Important Notes:**

- Assignment hours (estimated, scheduled, logged) are NOT copied—new assignments start with 0 hours
- Other task column values (Start Date, Duration, Status, % Complete, Priority) remain unchanged
- Only individual avatars can be dragged; the "+X" overflow indicator is not draggable

**How to Use:**

1. Navigate to Project Workspace Gantt view
2. Hover over any team member avatar in the Assignee column until the grab cursor appears
3. Click and drag the avatar to another task row
4. Release to drop—a green border indicates a valid drop target
5. The avatar appears immediately on the target task

**Where Available:** This feature is available in Project Workspace Gantt view (Single Workspace, Editable Workspace). The feature is disabled in read-only scenarios including Global Workspace view, read-only Gantt configurations, or for guest users.

## 🔥💡Workspace: Assignees Column Responsive Display with Overflow Indicator

Enhanced the Assignees column in Workspace to dynamically display avatars based on column width, with a new overflow indicator and modal for viewing all assignees. Previously, the Assignees column displayed a maximum of three assignees regardless of available space.

**Key Enhancements:**

1. **Responsive Avatar Display:** The Assignees column now shows as many assignee avatars as can fit within the current column width. Resizing the column automatically adjusts the number of visible avatars, making better use of available screen space.
2. **Overflow Indicator:** When there are more assignees than can be displayed, a **+X** indicator appears showing the count of hidden assignees (e.g., +3). This replaces the previous ellipsis (...) which did not indicate how many assignees were hidden.
3. **Hover Tooltip:** Hovering over the +X indicator displays a tooltip with the names of the hidden assignees (e.g., "3 more: John Doe, Jane Smith, Bob Wilson").
4. **Assignee Modal:** Clicking the +X overflow indicator opens a modal displaying the complete list of assignees for that task, matching the Kanban board behavior. The modal shows:

  1. Avatar image for each assignee
  2. Assignee name
  3. The task owner is highlighted with an orange border around their avatar and display an "Owner" badge

5. **Owner Priority:** The task owner always appear first in both the avatar display and the modal, ensuring the primary assignee is always visible even in narrow columns.
6. **Minimum Column Width:** The Assignees column now has a minimum width of 80px to ensure at least one avatar is always visible.

![Screenshot 2026-02-25 at 4.19.14 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dM2U&feoid=00N1P00000A2Spm&refid=0EMN300000ZpLXh)

﻿![Screenshot 2026-02-25 at 4.20.14 PM.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dM2U&feoid=00N1P00000A2Spm&refid=0EMN300000ZpHdm)

**Where to Access:**

- Assignees column in Single Workspace, Editable Workspace, and Global Workspace
- Resize the column by dragging the column border to adjust the number of visible avatars
- Click the +X indicator to open the assignees modal and view all assignees

## 🔥 Workspace: Project Agent Icon Added to Action Icons

Added a new agent icon to the left action icons in Workspace for both projects and tasks, providing quick access to AI-powered assistance directly from the Workspace grid. Clicking the agent icon opens the side panel to the Project Agent tab, enabling users to interact with the Project Agent without navigating away from their current view.

**Key Features:For Projects:**

- Click the agent icon to open the Project Agent panel with full project context
- Available in both Global Workspace and Single Workspace views
- Only the PROJECT AGENT tab is displayed when opened from a project, providing a focused agent interaction for project-level assistance

![Screenshot 2026-02-27 at 12.31.39 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000v6QQP&d=%2Fa%2FN300000Iyb2L%2FOmt5Dw8FMWy1IHuMSbmkJrUI9Tn_Xz4WxJc8pxwduvo&asPdf=false)

**For Tasks in Global Workspace:**

- Click the agent icon to open the agent panel for the specific task
- Only the PROJECT AGENT tab is shown, providing a focused agent interaction without task editing capabilities
- Task context is preserved, allowing the agent to provide assistance specific to the selected task

**For Tasks in Single/Editable Workspace:**

- Click the agent icon to open the agent panel for the specific task
- All standard tabs (Details, Predecessor, Schedule, Repeat, Notes, Chatter, Checklist, Spend, Time) remain available alongside the Project Agent tab, providing full task editing capabilities with agent assistance

**Visual Improvements:**

- Agent icon uses optimized colors for better visibility in both light theme (gray) and dark theme (lighter gray)
- Column width is enforced for all users, overriding any outdated saved presets

**How to Access:**

1. Navigate to Global Workspace or Project Workspace
2. Locate the action icons on the left side of the grid (before the WBS column)
3. Click the agent icon for any project or task row
4. The side panel opens directly to the Project Agent tab for immediate AI assistance

**Note:**

The agent icon is visible to all users in the Workspace action icons. However, access to the Project Agent functionality requires the **Klient Agent package**. Users without the Agent package will see the icon but will not be able to use the agent features.

## 🔥💡Vendor Invoice: Filter, Sort, and Resource Visibility

Finding the right vendor and creating invoices in bulk just got faster. The Generate Vendor Invoice page now includes real-time search, sortable columns, and at-a-glance resource visibility — so you can spend less time scrolling and more time processing invoices.

**Filter Vendors:**

Use the search button form at the top of the page to generate your vendor list by date range, approval status, and vendor selection. Then, narrow your results further using the Filter vendors picklist above the table — select a vendor and the table updates instantly. A counter (e.g., "Showing 7 of 7 vendors") keeps you informed of how many results are in view.

![Screenshot 2026-02-23 at 4.10.43 PM.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000uyJ2k&d=%2Fa%2FN300000ItIra%2FXuMyVcq6OfCn9e385ckdIgixWKASweoUyoNm4VM8Vho&asPdf=false)

**Search Vendor:**

A search bar now sits above the vendor table. Start typing a vendor or resource name and the table filters instantly — matching rows are highlighted, and a running count tells you exactly how many vendors are in view.

**Sortable Columns:**

Click the Vendor or Resources column header to sort results alphabetically in ascending or descending order. A directional arrow on the header indicates the active sort. After each new search, results automatically reset to sort by vendor name.

## Invoice PDF: Date Format Display in Footer

Added date format indicator to Invoice PDF footer for improved clarity. The footer now displays the date format being used (e.g., "MM-DD-YYYY") on the left side, helping users understand how dates are formatted throughout the invoice document. The existing footer text and page numbers have been repositioned to the right side of the footer.

**Changes include:**

- New dateFormatDisplay property added to display the uppercase date format pattern
- Footer layout updated with date format on the left, custom footer text and page numbers on the right
- Date format is displayed in uppercase for better readability (e.g., "Date Format | MM-DD-YYYY")

## 🚨 QuickBooks Integration: Receipt File Sync to salesforce.

Receipt attachments now sync in both directions between QuickBooks and Salesforce. When syncing Purchase transactions, receipt files attached in QuickBooks are automatically downloaded and linked to the corresponding Expense records in Salesforce — complementing the existing sync-to-QuickBooks capability.

**What's NewAutomatic Receipt Download from QuickBooks:**

When enabled, receipt files attached to Purchase transactions in QuickBooks are automatically downloaded and attached to the corresponding Expense records in Salesforce during sync.

**New Configuration Setting:**

A new Sync Receipt Files From QB checkbox is available on the QB Integration Detail configuration page. Administrators can enable or disable this feature per integration. The setting is disabled by default.

**Duplicate Prevention:**

The system embeds the QuickBooks Attachable ID in each downloaded file name (e.g., receipt_QBATTID_12345.pdf) and checks for this marker before downloading — preventing duplicate files from being created during subsequent syncs.

**Reliable Processing:**

Large volumes of attachments are processed in batches that respect Salesforce callout limits (95 downloads per Queueable execution). If a download fails, the error is logged in the Log object without interrupting the rest of the sync.

🚨 **Upgrade Consideration1. Enable the Feature:**

A new custom field (Sync_Receipt_Files_From_QB__c) has been added to the QB_Integration_Detail__c object. The field defaults to false (disabled). To begin syncing receipts from QuickBooks, an administrator must enable the Sync Receipt Files From QB checkbox on the QB Integration Detail page.

**2. Configure Named Credential:**

A new Named Credential must be created to allow file downloads from the QuickBooks CDN:

| Setting | Value |
| --- | --- |
| Label | Intuit Financial Documents |
| Name | Intuit_Financial_Documents |
| URL | `[https://financialdocument.platform.intuit.com](https://financialdocument.platform.intuit.com/)` |
| Identity Type | Anonymous |
| Authentication Protocol | No Authentication |
| Generate Authorization Header | Unchecked |
| Allow Merge Fields in HTTP Header | Checked |
| Allow Merge Fields in HTTP Body | Checked |

**Note**: The existing Sync Receipt Files To QB setting (for syncing receipts to QuickBooks) remains enabled by default. The two settings operate independently — you can enable one, both, or neither based on your sync requirements.

## 🚨💡QuickBooks Integration: Project Mapping on Expense Lines During Purchase and Vendor Bill Sync

Expenses synced from QuickBooks now carry their Project assignment into Salesforce. When Purchase or Vendor Bill transactions are synced, the system reads the ProjectRef from each line in QuickBooks and maps it to the corresponding Klient Project on the Expense Line — giving you accurate project-level expense tracking without manual data entry.

**What's NewAutomatic Project Mapping:**

During sync, the system reads the ProjectRef on each QuickBooks expense line and matches it to a Klient Project using the QB_Project_Id__c field on the Project record. The mapped Project is then populated on the corresponding Expense Line in Salesforce. This applies to both Purchase and Vendor Bill transactions.

**Change Detection:**

The Project field is now included in the sync's change detection logic. If a Project reference is updated or removed in QuickBooks, the corresponding Expense Line in Salesforce will reflect that change on the next sync.

**Backward-Compatible:**

If a QuickBooks transaction does not include a ProjectRef, the Expense Line Project field is set to null — consistent with previous behavior. No existing sync workflows are affected.

🚨 **Upgrade Consideration**

Populate QuickBooks Project IDs: The custom field QB_Project_Id__c on the Project__c The object must be populated for each Klient Project that should map to a corresponding QuickBooks Project. Without this value, the Project field on synced Expense Lines will remain empty.

## Klient Preload: Survey Configuration and Project Import Wizard Pages Added

Enhanced the Klient Preload functionality to include two additional pages for streamlined testing and verification workflows. The Klient Preload page now opens the Survey Configuration and Project Import Wizard (Task Templates) pages alongside other configured pages.

**Pages Added:**

- **Survey Configuration** – Opens the Configure Survey page for creating and managing surveys (added as the last tab)
- **Project Import Wizard (Task Templates)** – Opens the New Project page with the Task Templates tab pre-selected for importing task templates (added as the 3rd tab)

**How to Use:** Navigate to the Klient Preload tab in your Salesforce org and click Confirm. All configured pages, including the newly added Survey Configuration and Project Import Wizard pages, will open in new browser tabs for verification.

# Operation Fix it v51.3

## My Deadlines: Due Date Display Issue

Fixed an issue where the Due Date field on the My Deadlines page was displaying dates one day before the actual date for users in timezones behind UTC (e.g., US Eastern, US Pacific). The system now correctly displays the Due Date as stored in Salesforce, regardless of the user's timezone, ensuring consistency with the Task record and Workspace grid.

## Side Task Panel: Support Timesheet Detail Field Set on TIME Tab

The Side Task Panel's TIME Tab now supports the **Timesheet Detail Field Set**. Fields configured in the field set are dynamically displayed when adding or editing time entries, allowing users to populate custom fields directly from the Side Task Panel — without navigating to the full Timesheet Detail record.

Previously, the TIME Tab did not render field set fields in the add/edit time form. This update brings it in line with field set behavior available elsewhere in Klient.

## My Timesheet: Utilization Display Setting Not Working

Fixed an issue where the custom setting "Disable Utilization Display On Timesheet" was not properly hiding utilization metrics on the My Timesheets page. When this setting was enabled in Klient Timesheet Configuration, utilization metrics were still displayed. The system now correctly respects this setting and hides all utilization metrics when the "Disable Utilization Display On Timesheet" option is enabled.

## My TImesheet: Custom Picklist Fields Becoming Inactive on New Timesheet Rows

Fixed an issue where custom picklist fields on timesheet line entries became greyed out and uneditable when adding new rows after saving. All custom picklist fields now remain fully editable on new rows until the timesheet is submitted or approved.

## Workspace: Locale-Based Week Start Day for Date Pickers

Fixed an issue where date picker calendars in the Workspace grid always displayed Monday as the first day of the week, regardless of the user's locale setting. The date picker calendars now automatically display the correct week start day based on the user's Salesforce locale setting.

**Key Changes:**

- Users in countries that traditionally start the week on Sunday (United States, Canada, Japan, Israel, Brazil, Mexico, and others) will see calendars displaying Sunday through Saturday
- Users in countries that follow the ISO 8601 standard (United Kingdom, Germany, France, Australia, and most of Europe) will see calendars displaying Monday through Sunday

**Applies To:**

- Inline date editors when editing date columns directly in the Workspace grid
- Date picker in the Mass Update dialog

This improvement ensures the calendar interface matches users' regional expectations, making date selection more intuitive and reducing confusion when selecting dates at week boundaries.

## Klient Task: Date Display Issue on Schedule Tab

Fixed an issue where the Start Date and Due Date fields on the Schedule Tab of the Side Task Panel were displaying one day earlier than the actual task dates for users in timezones behind UTC (e.g., US Eastern, US Pacific). The system now displays the correct date values regardless of the user's timezone by preventing unwanted timezone conversion for date-only fields.

## Klient Task: Lag Days Field Visibility on Predecessor Tab

Fixed an issue where the Lag Days input field on the Predecessor tab in the Side Task Panel on Workspace became too small to view typed values when predecessor task names were very long. The table column widths have been adjusted to ensure the Lag Days field maintains sufficient size for users to see what they're typing, regardless of task name length.

## Klient Task: Removed ESAPI Security Checks from Gantt and Workspace Queries for Non-Currency Users

Removed restrictive field-level security checks on currency-related fields from Task Assignment and Task queries in the Gantt and Workspace modules. This preventive improvement ensures that users without currency field permissions do not encounter access issues when viewing the Workspace or Gantt chart. Object-level accessibility checks remain in place and no user-facing behavior change is expected.

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
