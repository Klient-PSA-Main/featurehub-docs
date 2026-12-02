---
title: "Klient 49.11 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000003qzlKAA"
keywords: ""
---

# Klient 49.11 Release Notes

> We’re excited to announce new updates that enhance resource planning, task management, and workspace usability! The Resource Planner now features Skills Visibility, allowing you to view resource skills at a glance, and T

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000003qzlKAA)*

---

Released on: November 16, 2024

# My Work Page with Task Management, Search Enhancements, Project Filtering, and Calendar View

This release introduces a comprehensive "My Work" page designed for improved task organization and navigation. Key updates include:

- **My Work Tab**: Accessible to all PS users, featuring:

  - A **Create New Task Box** for quickly creating new tasks using the same functionality as in the Kanban board.
  - A **Search Task Box** for dynamic, case-insensitive searching of tasks.
  - A **Calendar Toggle** (default off) for calendar-based task viewing.
  - **Task Categories** with accordions for overdue tasks, today's tasks, this week's tasks, next week's tasks, and later tasks, display only tasks assigned to the user (excluding archived project tasks and completed tasks).

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000Ldt2K&d=%2Fa%2FN3000002nFG5%2FoGlB6FH3V2cBvntzFFoMvl1Z19eI6eHGT2KOJ.5m84w&asPdf=false)

- **Task List Components**: Each category displays total task counts and key columns, including:

  - A **Select Box** for mass updating tasks.
  - **Action Icons** for quick task management (view in Salesforce, edit, checklist, time).
  - Task names, priorities, project colors, due dates, and assignees are displayed.

- **Project Filtering**: Users can filter tasks by selecting/deselecting projects from a dropdown in the project column, with an indicator for active filters.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000LdnmZ&d=%2Fa%2FN3000002nFJJ%2FF9ltUstbtwuIy99zTPuaYP4iP3XAL48Cy710Lpd9Jag&asPdf=false)

- **Calendar View**: When enabled, displays all tasks within the selected date range for better visual management of deadlines.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000LeFnR&d=%2Fa%2FN3000002nFMX%2FKNe1eB3WnujOtJ.t7q8Ia93DEwKD2s.RD89Tb1gNg6s&asPdf=false)

These enhancements streamline task management, allowing users to efficiently track and organize their work.

# Resource Planner Enhancement: TAS/PAS Date Indicator & Grouping

This release introduces enhanced usability features to the Resource Planner, specifically managing **Task Assignment Schedule** (TAS) and **Project Assignment Schedule** (PAS) entries. Users can now benefit from dynamic date indicators for greater visibility, streamlined grouping for multi-week assignments, and flexible options to ungroup items as needed. These updates improve planning efficiency, ensure consistent timelines, and provide a more intuitive user experience.

**Feature Details and Enhancements:**

- **Dynamic Date Indicators for TAS/PAS Creation & Drag/Drop:**

  - When creating a new TAS or PAS entry or while dragging an existing TAS/PAS block of hours, the system now displays start and end dates directly on the block at either end. These date indicators dynamically adjust as the block is lengthened or shortened, offering real-time visual feedback on dates as adjustments are made.
  - **Applicable Views:** Available in both global and project-specific planners, with support for weekly and monthly scales.
  - ![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000ONHVx&d=%2Fa%2FN3000003wCgb%2FYaogYyxHsFltcITBTyoYR8sFvck_fNx_2a2Yvk83dfw&asPdf=false)
  -

  - ![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000ONPpY&d=%2Fa%2FN3000003wAzm%2FI6Fzba7Pfh4bluBxRVhSh9Dr_9GaYMUSFiFMyF1WXsE&asPdf=false)

- **Automatic Grouping and Synchronized Movement for TAS/PAS blocks of hours:**

  - TAS/PAS entries that span multiple weeks now automatically group, represented visually by a border outline. This grouping feature lets users move all related blocks together while maintaining each block's relative position within the group, simplifying the management of complex, multi-week assignments.
  - **Applicable Views:** Available on daily and weekly scales. Grouping displays in the *Planned view* for PAS and *Scheduled view* for TAS, though it will not show in exports.
  - ![image (3).png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000ONCSs&d=%2Fa%2FN3000003wABm%2FDvgfBATi6bXdE7n.xS3oT7Fmt.aXaM6mm47QDTkvO1A&asPdf=false)

- **Flexible Right-Click Ungrouping Options for TAS/PAS blocks of hours:**

  - A right-click option now appears on grouped TAS/PAS blocks of hours, allowing users to easily ungroup individual blocks. Upon ungrouping, the block loses its group outline and group ID, becoming fully independent.
  - ![image (4).png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000ONBLJ&d=%2Fa%2FN3000003wCiD%2FC1nSCFBGlaf8dVqDmsnPrq.R7DpPs618PDlGi8DH8UI&asPdf=false)

# Resource Request Enhancement: Remaining Availability View

The** Search Resources** interface of the Resource Request module has been enhanced with new viewing modes and buttons.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000ONNcm&d=%2Fa%2FN3000003wCVJ%2FaVwhi3NiVuvDlGQfXQhHmbrFdmnRvuLuFJQSyK_E_Us&asPdf=false)

**Customizable Mode Selection:**

- New options were added under the settings button that allow users to select their preferred viewing mode for more effective planning. The available modes include:

  - **Resource (Availability)** (set as the default)
  - **Resource (Remaining Availability)Enhanced Availability and Scheduling View:**

- The new *Resource *(*Remaining Availability)* viewing mode shows real-time calculated values representing each resource’s total availability minus the scheduled hours being fulfilled. This feature enables more informed decisions by providing a quick snapshot of each resource's true remaining capacity if they were selected to fulfill the resource request.

**Improved Resource Booking Functionality:**

- The previous checkbox for booking resources has been replaced with a new *Book* and *Propose* button, simplifying the booking experience. The intuitive button design makes it clear how to secure or suggest resources, speeding up the process and reducing potential errors.

This update offers improved customization for managing resource availability, more transparent availability metrics, and a streamlined booking process that enhances overall usability.

# Skills Visibility in Planner

This update enhances the **Resource Planner (Global & Project) and Resource Request** Page by providing users with quick access to **resource skills**. In the resource row in planner, an icon representing skills will be displayed next to the resource name. Clicking this icon will reveal a tooltip showcasing the top five skills of the resource, prioritized by proficiency rating. If multiple skills share the same proficiency rating, they will be displayed based on their creation date, from the most recently added to the oldest.

If a resource has no skills listed, the skill icon will not be shown. Additionally, a **"View All"** link will be included at the bottom of the tooltip, allowing users to open a new tab and navigate directly to the resource skill page. Moreover, hovering over the resource bar will display the** proficiency rating, **enhancing visibility and usability in managing resource capabilities. This improvement aims to streamline the resource management process and ensure users have immediate access to essential skill information.

![K - Resource Planner - Skills Visibility-Image - 1.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000ONOwk&d=%2Fa%2FN3000003wCjp%2Feun9cjuZd_N.eQ3K5WupwaRVk3RFhxDbK3.6sLcfZBw&asPdf=false)

# Column Sorting in Workspace Grid & Gantt Views

This update adds robust column sorting functionality for Grid and Gantt views within both Global and Project Workspaces, bringing intuitive sorting behavior, preset sorting retention, and improved task management flow. Below is an overview of the new sorting capabilities:

### Sorting Functionality in Grid & Gantt Views

**Column Sorting Options**:

- Users can now sort columns in **Ascending** or **Descending** order based on any supported column type in the Grid and Gantt views.
- Hovering over a sortable column header displays an ascending sort icon; clicking the header will sort it in ascending order. A subsequent click will toggle to descending.
- Sorting respects the task hierarchy:

  - Parent tasks are sorted first by the selected column, and child tasks within each parent are sorted independently.

- Only single-column sorting is allowed at a time for clarity and ease of use.
- Sorting applies across **Global Workspace** and **Project Workspace**.
- In Global Workspace, sorting occurs first at the parent project level and then cascades down to the task level within each project.

**Assignment UI**:

- Sorting is disabled in the Assignment UI.
- No sort icons are displayed on hover in Assignment UI, and any active sorting from the Grid or Gantt view is cleared when switching to this view.

**Save Sort in Presets**:

- When saving a preset, the column sorting preferences are also saved.
- If a sorted column is hidden, sorting defaults to WBS order, ensuring clarity and ease of organization.
- The WBS column remains visible and can serve as a sorting column itself.

**Task Management Restrictions**:

- Drag & drop, task movement and indent/outdent are disabled when sorting is active.
- Attempting to rearrange tasks when sorting is applied will trigger a warning message explaining the restriction.

### Clear Sorting

**Remove Sort**:

- When sorting is active, a "Remove Sort" icon appears in the menu bar.
- A tooltip labeled "Remove Sort - Column name" assists users with locating this feature.
- Clicking the icon clears any sorting, and the icon disappears to indicate that the default order is restored.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000LeFVj&d=%2Fa%2FN3000002nDFu%2Fw6YYOjbvZyD_9HiaIn4DheRziG7Qim_BViOf0ZsVUXg&asPdf=false)

This update enhances workspace navigation, supports more efficient task organization, and helps preserve intended task hierarchies within sorting.

# Workspace Grid Search

This update introduces a powerful search feature within the Workspace Grid, enabling quick and easy navigation of tasks and projects.

### Key Features:

**Intuitive Search Access**:

- A search icon has been added next to the new tab icon on the left side of the Grid view.
- When clicked, the icon transforms into a search text box with the placeholder text "Project/Task Name."
- The search box will automatically hide if it loses focus and has no text, streamlining the interface.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000LdhcF&d=%2Fa%2FN3000002nFrB%2F9qAPTTkBvgPdgV3VMP8VALt8ZT8IX7K_1ei1IixitJY&asPdf=false)

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000LdkdD&d=%2Fa%2FN3000002nFsn%2FDDq7llqNB63zWVB6u0th3hiZ1nk2hHuEROn75zImuok&asPdf=false)

**Search and Navigation**:

- Users can enter search terms and press Enter to initiate the search. The search is case-insensitive and provides a match count (e.g., 1/5).
- By pressing Enter repeatedly, users can navigate through each occurrence of the search term, with options to jump to the next or previous match using dedicated icons.
- If no matches are found, the display will show 0/0.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000LeACj&d=%2Fa%2FN3000002nFw1%2FNTJngDoDm65jgy3qgTl6KLYakUETmJwd0P5WH63UH40&asPdf=false)

**Clear and Refine Search**:

- Users can easily clear the search text using the backspace key or by clicking the cross icon within the search box.
- Clearing the search text will remove any row highlights, restoring the default view.

**Search Scope**:

- The search applies only to visible tasks and projects within the current view, excluding any hidden items to ensure relevant results.

This enhancement streamlines task discovery, making project and task navigation faster and more efficient.

# Improve it v49.11

We are constantly improving our product, and adding enhancements communicated to our customer success team. You will find below the list of improvements brought to you with this release.

## Sorting Enhancements in Planner Settings: 'Sort Grid By' and Task Sequence Options

The Planner settings under the gear icon now feature enhanced sorting options. The existing 'Sort by' label has been renamed to 'Sort Grid By,' and a new 'Sort Tasks By' option has been added, allowing users to sort tasks by either 'Task Name' (default) or 'WBS.' Selecting 'WBS' organizes tasks in WBS order within the planner. These settings can be saved to user presets for convenience.

## New Toggle to Hide Placeholder Resources in Resource Planner

A new toggle option, 'Hide Placeholders,' has been added to the group toggle dropdown in the Resource Planner. By default, this toggle is set to OFF. When enabled, placeholder resources are excluded from the resource planner view, and all metrics are adjusted accordingly. Users can also save this setting in their preset configurations for future use.

## Workspace Assignment view: Scheduled Revenue Column Visibility Based on Billing Type - C-00011404

The Scheduled Revenue column in the project workspace Assignment view is now only shown when the project billing type is set to Time & Expense. This enhancement ensures a cleaner, more focused interface by displaying only relevant columns based on the selected billing type, improving usability and reducing screen clutter.

## New 13-Week View Added to Resource Planner - C-00011714

A new 13-week view option has been added to the Resource Planner, allowing users to easily plan and visualize resources over a full quarter. This view provides a broader perspective on resource allocation and project timelines.

## New Checkbox to control Task Visibility in Project Status Report- C-00011728

A new checkbox labeled 'Visibility' has been added to the Task object. This feature allows users to designate specific tasks that should not be included in the project status reports, providing greater control over report content and improving the relevance of project updates.

## Assignment View Update: Static Custom Fields and Layout Personalization - C-00011795

Users can now personalize the Assignment view layout to display custom fields under the Project Assignment objects as static elements, eliminating the need for a scroll-down bar. These enhancements provide users with a more tailored experience and easier access to essential details about each resource's role.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWD9&feoid=00N1P00000A2Spm&refid=0EMN300000Dx6Rh)

## Added 'Related To' Field for Emails Sent from Invoice Object for Improved Tracking - C-00011968

A new 'Related To' field has been added to the emails sent using the 'Send Email' function on the Invoice object. This enhancement allows users to easily track and confirm email communications related to specific invoices, improving transparency and accountability.

## Confirmation Dialogue Added for 'Copy From Schedule' Action to Prevent Timesheet Reset - C-00011998

To prevent accidental reset of timesheet entries, a confirmation dialogue has been added when users click the 'Copy From Schedule' button. This enhancement ensures that users can confirm their intention to copy previous schedule entries, reducing the risk of unintentional data loss.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWD9&feoid=00N1P00000A2Spm&refid=0EMN3000009LDhp)

## Project Resource Planner Improvement: Default View Remembers User's Last Selection

The Project Resource Planner has been enhanced to save the last opened view (Planned, Scheduled, Availability, or Utilization) for each user. When the planner is reopened, the last used view will load by default, streamlining the user experience and allowing for quicker access to the preferred planning context.

## Enhanced Global Workspace: PA Pictures Added to Assignee Column

The Global Workspace Assignee column has been updated to display PA (Project Assignee) pictures, similar to how TA (Task Assignee) pictures are shown in the Project Workspace Assignee column. This enhancement improves visual identification of team members, making it easier for users to recognize and differentiate between assignees at a glance.

## New Dropdown Menu Options Added to Project and Global Kanban for Enhanced Navigation

The dropdown menu options in both Project Kanban and Global Kanban have been enhanced to improve user navigation. In Project Kanban, users will now see options for Global Workspace, Project Workspace, Global Kanban, Resource Planner, Project Resource Planner, Project Status Report, and Create New Project.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWD9&feoid=00N1P00000A2Spm&refid=0EMN300000Dx6xx)

In Global Kanban, the dropdown will feature Global Workspace, Resource Planner, and Create New Project, with a tooltip indicating 'New Tab' for clarity. Selecting any option will open the corresponding page in a new tab, facilitating smoother workflow transitions.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWD9&feoid=00N1P00000A2Spm&refid=0EMN300000Dx6zZ)

## New Toggle to Hide Completed Projects in Resource Planner

A new toggle option, 'Hide Completed Projects,' has been added to the group toggle dropdown in the Resource Planner. By default, this toggle is set to OFF. When enabled, completed projects are excluded from the resource planner view, and all metrics are adjusted accordingly. Users can also save this setting in their preset configurations for future use.

## Shortcut Legends Modal Updates: New Keyboard Shortcuts for Emoji Search and Task Side Panel

The Shortcut Legends Modal has been updated to enhance user accessibility. A new keyboard shortcut for emoji search and to open the Task Side Panel has been added for both Windows and Mac.

## Enhanced Assigned Resources Section: Wider Name Column in Task Side Panel

The Assigned Resources section in the Schedule tab of the Task Side Panel has been updated for improved readability. The resource name column is now wider, allowing users to view resource names clearly.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWD9&feoid=00N1P00000A2Spm&refid=0EMN300000E2Leb)

## Resource Planner Update: Maintain State for Expanded/Collapsed Tasks on Auto-Refresh

The Planner Interface has been updated to maintain the state of expanded or collapsed tasks and views during auto-refresh, ensuring a seamless experience without the need to re-expand or re-collapse. This enhancement improves user efficiency and navigation within the planner.

## New Dropdown Menu Options Added to Project and Global Resource Planner for Enhanced Navigation

The dropdown menu options in both Project Resource Plan and Global Resource Planner have been enhanced to improve user navigation. In Project Resource Plan, users will now see options for Global Workspace, Project Workspace, Global Kanban, Resource Planner, Project Resource Planner, Project Status Report, and Create New Project.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWD9&feoid=00N1P00000A2Spm&refid=0EMN300000E2bWT)

﻿In Global Resource Planner, the dropdown will feature Global Workspace, Resource Planner, and Create New Project, with a tooltip indicating 'New Tab' for clarity. Selecting any option will open the corresponding page in a new tab, facilitating smoother workflow transitions.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWD9&feoid=00N1P00000A2Spm&refid=0EMN300000E2Y8o)

## New Dropdown Menu Option Added to Project and Global Workspace for Enhanced Navigation

A new dropdown menu option "Create New Project" has been added to both the Project and Global Workspace to enhance user navigation. Selecting this option will open the new project creation page in a new tab.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWD9&feoid=00N1P00000A2Spm&refid=0EMN300000Dx77d)

﻿![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWD9&feoid=00N1P00000A2Spm&refid=0EMN300000E2Lhp)

## New Toggle Option 'See Colour Cells' added to Project Workspace for Status and Priority Color Coding

A new toggle option, 'See Colour Cells,' has been introduced in the Project Workspace to enhance the visual representation of priority and status columns. When enabled (default setting is ON), this toggle will display the cells in color, providing users with a clearer understanding of task priorities and statuses at a glance. Users can also save this setting in their preset configurations for future use, ensuring a personalized experience.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWD9&feoid=00N1P00000A2Spm&refid=0EMN300000E7R53)

## Project analytics Component UI Improvement

The Project Analytics component has undergone significant UI improvements to enhance user experience and data visualization.

## Improved Workspace Right-Click Menu Order

The Workspace right-click menu has been reorganized to improve user workflow, providing a more intuitive and efficient experience. The options are now ordered to align with logical task actions, making it easier to manage tasks and navigate actions such as adding subtasks, assigning tasks, updating status, and more.

![image.png](https://krowsoftware.file.force.com/sfc/dist/version/download/?oid=00D1a000000ZDhf&ids=068N300000Ldxk6&d=%2Fa%2FN3000002nHkv%2FhcsqUxZj2zC8tVbu5H77PlKKZrPBdafdCVI3y.4rVFA&asPdf=false)

## Enhanced % Complete Column Visibility and Readability

The % Complete column on Workspace has been improved for better readability and visual consistency.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWD9&feoid=00N1P00000A2Spm&refid=0EMN300000E7R9t)

## Updated Shortcut Legends for Right-Click Menu

The right-click shortcut legend window now includes a new "Timeline" section to help users quickly understand multi-task movement shortcuts. This section provides platform-specific guidance for moving multiple tasks together:

- For Windows: Hold Shift/Ctrl + Mouse Click & Drag
- For Mac: Hold Shift/⌘ + Mouse Click & Drag

## Standardized Font across Workspace for Consistency with Salesforce

To enhance visual consistency, Workspace will now use the same font family as Salesforce, aligning with the System UI Font. This means that regardless of whether users are on Windows (Segoe UI) or Mac (San Francisco), the font displayed in Workspace will match the Salesforce experience.

## Workspace Warning Message Update when filters applied

The Workspace has received an update to the warning message displayed when filters are applied. Users will now see an enhanced warning "Don't show again for this Salesforce session." This update aims to reduce unnecessary distractions.

## Improved Scroll Bar Behavior with Shift + Enter Command

Users can now navigate more smoothly without unintended scroll movements, improving overall usability and experience while working within the application.

## Distinguished Mouse Over Color from Selection Highlight in Workspace

To improve visual clarity and usability, the mouse-over highlight color in the workspace has been updated to be distinct from the selection yellow color. This change ensures that users can easily differentiate between the two states, reducing confusion during navigation and selection.

![image.png](https://krowsoftware.file.force.com/servlet/rtaImage?eid=ka0N3000000dWD9&feoid=00N1P00000A2Spm&refid=0EMN300000Dx72n)

## Resource Planner Menubar Enhancement

The Resource Planner Menubar has been updated to enhance functionality and user experience. This update includes improved navigation options, streamlined access to key features, and a more intuitive layout, making it easier for users to manage resources effectively.

## Updated Tooltips in Workspace Menubar

This update introduces enhancements to the tooltips on the menubar in Workspace for improved clarity and usability. The tooltip for the Calendar View has been renamed to simply "Calendar," and the Layout tooltip has been changed to "Views" to better reflect their functions. Additionally, when the toggle is set to ON, it will now display a blue color, providing a clearer visual indication of its active status.

# Operation Fix it v49.11

We are constantly improving our product, and fixing issues found by our developers or communicated to our customer success team. You will find below the list of fixes and improvements brought to you with this release.

## Enhanced Export Functionality for Resource Planner with Updated Custom Setting - C-00011553

The new Resource Planner export button has been implemented to align with the custom setting, "Allow Export." This change enables the Export button across the Project Workspace, Global Workspace, and Resource Planner. Users can now easily export data processed through a third-party web service. This update ensures that the export functionality is streamlined and more intuitive, providing users with greater flexibility in managing their resources and projects.

## Copy from Schedule/Complete tasks on My Timesheet page -C-00011913

This release introduces a new customizable setting, **Disable Completed Tasks**, to give users control over the visibility and interaction with completed tasks during time entry.

### Overview of New Behavior

With **Disable Completed Tasks** set to **TRUE**:

1. **Normal Manual Time Entry**

  1. Users are restricted from selecting completed tasks when manually adding new time entry rows.

2. **Copy From Schedule﻿**

  1. Archived projects are excluded.
  2. Completed tasks are not populated.
  3. Completed tasks appear as read-only entries, allowing users to see that the task was scheduled but has since been completed.

3. **Copy From Last Week**

  1. Archived projects are excluded.
  2. Completed tasks and non-archived projects populate as read-only rows, enabling users to see previous scheduling without modifying completed tasks.

With **Disable Completed Tasks** set to **FALSE**:

1. **Normal Manual Time Entry**

  1. Users can select completed tasks when adding new time entry rows.

2. **Copy From Schedule**

  1. Archived projects are excluded.
  2. Completed and non-archived projects and tasks populate as usual.

3. **Copy From Last Week**

  1. Archived projects are excluded.
  2. Completed and non-archived projects and tasks populate as standard editable rows, allowing full visibility and flexibility for time tracking.

**This enhancement provides more control over time entry interactions, especially with completed tasks, helping streamline the user experience based on project needs.**

## Improved Error Messages for Date Validation in Klient Project and Task Creation - C-00011974

This update addresses the grammatical inaccuracies in the error messages displayed when users enter an End Date that is less than the Start Date while creating Klient Projects and Klient Tasks. The error messages have been revised to ensure clarity and correctness. The expected messages are now:

- "End date should be greater than start date."
- "Task Due Date should not be less than start date."

## Updated 'Copy From Previous Week' Functionality to Include Global Projects in My Timesheet" - C-00011999

The functionality of the "Copy From Previous Week" button has been enhanced to ensure that it considers Global Projects on the My Timesheet view, even when the "Display Assigned Tasks Only" option is enabled. This update allows users to easily copy tasks from previous weeks without missing any relevant Global Projects, streamlining their timesheet management and improving overall efficiency in task tracking.

## Disabled Move Task Button for Parent to Child Task Movement in Workspace - C-00012020

The Move Task button in Workspace has been updated to improve usability by greying out the option when attempting to move a parent task to a child task using the right-click move task feature. This change prevents potential errors and confusion by indicating that this action is not permissible, thereby enhancing the overall user experience when managing task hierarchies.

## Improved Timeline Interaction: Accurate Bar Placement in Week, Month, and Default Views in Workspace

This update enhances the timeline functionality in Workspace by allowing users to drop a bar at the exact position instead of automatically snapping to the beginning or end of the week. This change applies to the week, month, and default views, ensuring that users have precise control over where bars are placed within the timeline. The improvement aims to streamline project management and increase accuracy when scheduling tasks.

## Removed Error Messages for Decimal Hours in Edit Schedule on Workspace, Resource Planner & Kanban

This update addresses an issue in Workspace, Resource Planner & Kanban where error messages are displayed when users enter decimal hours in the Edit Schedule feature. By eliminating these misleading alerts, users can work more efficiently without interruptions or confusion regarding their entries.

## Improved Move Menu Functionality: Inclusion of Hidden Tasks

This update enhances the Move Menu in Workspace by now displaying hidden tasks, providing users with greater visibility and access to all relevant tasks during the move process. This change aims to streamline the user experience by ensuring that all tasks, regardless of their visibility status, are available for movement, thereby facilitating better organization and project management within the Workspace.

## Template Enhancements: Text Field Copying, RTA Help Text, and Import Button Update

This update introduces several enhancements to project templates. Text fields will now copy content from the parent template project, ensuring consistency across projects. Additionally, a help text has been added next to the Rich Text Area (RTA) fields, informing users: "This is a rich text area field. If the original template includes content in this field, it will only be visible after the project is created. Manually entering content here will override template content."

Furthermore, the Import button label has been updated to "Project Import Wizard" for improved clarity. These changes aim to enhance user experience by providing clear instructions and ensuring that template content is accurately represented.

## Resolved Kanban Filter Combinations Issue

This update addresses an issue with filter combinations in the Kanban view that caused unexpected behavior. Users can now confidently use various filter combinations without encountering errors or display issues.

## Workspace Enhancement: Picklist Color Border and Margin Adjustment

This update introduces enhancements to the picklist interface in Workspace by adding customizable color borders and margins. Users can now easily differentiate between picklist options through distinct color borders, improving visual clarity and accessibility. Additionally, the margin adjustments create a more spacious and organized appearance, allowing for better readability and selection.

## Refined Prompt Behavior: Keyboard Accessibility with Focus on Enter Button

This update enhances the user experience when adding a child task that breaks a link by ensuring that the focus automatically shifts to the Enter button in the confirmation prompt. With this change, users can easily hit the Enter key on their keyboard to confirm the action without needing to use the mouse.

## Updated Ctrl + Enter Behavior: Task Creation Above Child Tasks in Workspace

This update modifies the behavior of the Ctrl + Enter function when creating a new task under a Parent task in Workspace. With this enhancement, the new task will now be created directly under the Parent task and above any existing child tasks. This change aims to improve task hierarchy clarity and streamline task management

## Improved View Transition: Horizontal Scroll Bar Stability Between Gantt and Assignment Views

With this enhancement, users can now transition seamlessly between the views in Workspace without experiencing any unexpected scroll bar movement.

## Invoice Object Update: Consistent Behavior for Additional Item's Include Flag - C-00012343

This update ensures that the "Include" flag for Additional Items on the Invoice object behaves consistently with other invoice items. When the flag is toggled, it will now properly increase or decrease the subtotal and total amounts accordingly. This enhancement provides a more accurate representation of the invoice totals, ensuring that all items contribute correctly to the overall calculations.

## Vendor Invoice UI Update: Exclusion of Non-Reimbursable Lines from Total Amount - C-00012240

This update modifies the Generate Vendor Invoice UI to exclude lines marked as Reimbursable = FALSE from the Total Amount calculation. As a result, expense lines designated as non-reimbursable will no longer be included in the Vendor Invoice totals. This enhancement ensures that the invoice reflects only the reimbursable expenses, providing greater accuracy in financial reporting and invoicing.

## Enhanced Timesheet Functionality: Billable Splits for Unassigned Tasks in Time Tab - C-00012363

This update ensures that when users enter time against a billable task using the Task Panel's Time tab, and no task assignments are present, the resulting timesheet splits will automatically be marked as Billable = TRUE. This enhancement simplifies the time entry process for users, ensuring that they can accurately record billable hours even when tasks are not assigned to specific team members. By streamlining this functionality, users can maintain accurate billing records and improve their overall time tracking efficiency.

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
