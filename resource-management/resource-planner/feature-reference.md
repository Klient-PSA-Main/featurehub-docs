---
title: "Resource Planner - Feature Reference"
type: "Feature Reference"
feature: "Resource Planner"
category: "Resource Management"
published: "2026-10-21"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008xu9KAA"
keywords: "resource planner feature reference, planned view, scheduled view, utilization, availability, filtering, assignment management, swap resource, compare resources, time-based scheduling, distribute evenly, color coding, work schedules, holiday schedules, permission sets"
---

# Resource Planner - Feature Reference

> Comprehensive reference for every Resource Planner capability across 11 categories: planner modes, views and timeline, filtering and search, assignment management, task scheduling, display and visual options, navigation,

*Feature Reference · [Resource Planner](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008xu9KAA)*

---

Feature Reference

# Resource Planner

Comprehensive documentation for all Resource Planner capabilities organized by category.

Planner Access and Modes

[1.1 Global Resource Planner](#feature-1-1) [1.2 Project Resource Planner](#feature-1-2) [1.3 My Resource Planner](#feature-1-3) [1.4 Resource Request Planner](#feature-1-4) [1.5 Draft Mode](#feature-1-5)

Views and Timeline

[2.1 Planned View](#feature-2-1) [2.2 Scheduled View](#feature-2-2) [2.3 Utilization View](#feature-2-3) [2.4 Availability View](#feature-2-4) [2.5 Timeline Controls](#feature-2-5)

Filtering and Search

[3.1 Multi-Criteria Filtering](#feature-3-1) [3.2 Project Owner](#feature-3-2) [3.3 Project Type](#feature-3-3) [3.4 Status Filter](#feature-3-4) [3.5 Visibility Toggles](#feature-3-5) [3.6 Filter Labels](#feature-3-6) [3.7 Skill Filter](#feature-3-7)

Assignment Management

[4.1 Create PA](#feature-4-1) [4.2 Edit PA](#feature-4-2) [4.3 Delete PA](#feature-4-3) [4.4 Re-assign PAS/TAS](#feature-4-4) [4.5 Swap Resource](#feature-4-5) [4.6 Right-Click Menu](#feature-4-6) [4.7 Time-Based (Planned)](#feature-4-7)

Task Assignment and Scheduling

[5.1 Create/Edit TA](#feature-5-1) [5.2 Edit TAS](#feature-5-2) [5.3 Drag and Drop](#feature-5-3) [5.4 Assignment Split](#feature-5-4) [5.5 Distribute Evenly](#feature-5-5) [5.6 Time-Based (Scheduled)](#feature-5-6)

Display and Visual

[6.1 Group By](#feature-6-1) [6.2 Group By Role](#feature-6-2) [6.3 Sort By Role](#feature-6-3) [6.4 Color Coding](#feature-6-4) [6.5 Status Colors](#feature-6-5) [6.6 Summary Row](#feature-6-6) [6.7 Hours/%](#feature-6-7) [6.8 Actual Hours](#feature-6-8) [6.9 Fields Below Task](#feature-6-9) [6.10 Fields Below Resource](#feature-6-10)

Navigation and Controls

[7.1 Calendar](#feature-7-1) [7.2 Full Screen](#feature-7-2) [7.3 Expand/Collapse](#feature-7-3) [7.4 Load More](#feature-7-4) [7.5 Export](#feature-7-5)

Resource Comparison

[8.1 Compare Resources](#feature-8-1) [8.2 Search Resources](#feature-8-2) [8.3 Available Display](#feature-8-3)

Work Schedules and Time Off

[9.1 Work Schedules](#feature-9-1) [9.2 Holiday Schedules](#feature-9-2) [9.3 Time Off](#feature-9-3) [9.4 Exclude Time Off from Totals](#feature-9-4) [9.5 Resource Schedules](#feature-9-5)

Resource Utilization

[10.1 Calculation](#feature-10-1) [10.2 Scheduler](#feature-10-2) [10.3 Records](#feature-10-3)

Configuration

[11.1 Klient Config](#feature-11-1) [11.2 User Config](#feature-11-2) [11.3 Field Sets](#feature-11-3) [11.4 Permission Sets](#feature-11-4)

---

## 1. Planner Access and Modes

### 1.1 Global Resource Planner

The main Resource Planner providing organization-wide visibility into all resources and projects.

#### What it does

Displays all active resources and their project assignments on an interactive planning grid. Shows schedule blocks, hours, and availability across configurable time periods. Supports all four views (Planned, Scheduled, Utilization, Availability) and all filtering, grouping, and scheduling features.

#### Who it’s for

Resource Managers, PMOs, and Delivery Leaders who need to see the full picture of resource allocation across the organization.

#### Why use it

Provides a single interface to plan, schedule, and monitor resource allocation without leaving Salesforce. Eliminates the need for separate spreadsheets or tools.

![Screenshot of the Global Resource Planner interface showing resource names on left and color-coded schedule blocks across weekly grid](https://klient.com/wp-content/uploads/2026/06/resource-planner-f1-global-full-grid-assignments-scaled.png)

#### How to Use It

1. Click the **App Launcher** (grid icon)
2. Search for **Resource Planner**
3. Click to open the planner
4. The grid loads with all resources visible (subject to any saved default filters)

#### Tips

- The planner loads in **Scheduled** view by default
- Use **Load More** to load additional resources beyond the default batch size
- Bookmark the Resource Planner tab for quick access

### 1.2 Project Resource Planner

A project-scoped version of the Resource Planner showing only resources assigned to a specific project.

#### What it does

Opens the Resource Planner filtered to a single Klient Project. Shows only the resources assigned to that project with their schedule blocks. Includes the ability to create new Project Assignments and Resource Requests directly.

#### Who it’s for

Project Managers who need to manage staffing for their specific project.

#### Why use it

Focuses the view on one project, removing noise from other projects. Provides quick access to add resources, create requests, and manage the project team.

#### How to Use It

1. Open a **Klient Project** record
2. Click the **Resource Plan** button (or **View Project Resource Planner** link)
3. The planner opens filtered to that project’s resources

#### Tips

- Use the **New Resource** button to create a new Project Assignment directly from this view
- Click a resource name to see other resources with the same role (Resource Request Planner)
- All views (Planned, Scheduled, Utilization, Availability) are available in project-scoped mode

### 1.3 My Resource Planner / My Schedule

A personal view of the Resource Planner showing only the logged-in user’s assignments.

#### What it does

Filters the Resource Planner to show only the current user’s project assignments and schedules. Provides a focused view of your own work plan without the clutter of other team members.

#### Who it’s for

Individual contributors, consultants, and team members who want to see their personal schedule.

#### Why use it

Quickly review your own assignments, availability, and utilization without navigating through the full organization view.

#### How to Use It

1. Open the **Resource Planner**
2. Toggle to **My Schedule** mode
3. The planner displays only your project and task assignments

#### Tips

- My Schedule remembers your preferred view between sessions
- Editing may be restricted if your admin has enabled read-only mode for your profile
- The “Default Planners to User” custom setting can make My Schedule the default view
- Where **Enable Schedule On Timesheet** is switched on, the *My Schedule* section of My Timesheets writes to Resource Schedule records — and an edit can affect more than the week on screen. See [9.5 Resource Schedules](#feature-9-5) before using it.

### 1.4 Resource Request Planner

A specialized planner for filling resource requests by searching and comparing available resources.

#### What it does

Displays resource requests alongside available resources. Helps resource managers find the right person for a role by showing availability, skills, and current load. Supports Propose (tentative) and Book (confirmed) actions.

#### Who it’s for

Resource Managers and Staffing Coordinators who need to fill resource requests.

#### Why use it

Streamlines the staffing process by combining request details, resource search, and comparison in one interface.

#### How to Use It

1. Open a **Resource Request** record
2. Click **Search Resources** or **Compare Resources**
3. Review available resources matching the requested role and dates
4. Click **Propose** for tentative assignment or **Book** for confirmed assignment

#### Tips

- Filter by skills to find resources with specific competencies
- The Compare Resources feature shows side-by-side cards for detailed evaluation

### 1.5 Draft Mode

A sandbox for the Resource Planner. Scheduling changes are applied to the grid on screen and held as pending changes; nothing is written to your records until you save.

#### What it does

Turns the planner into a local sandbox. Create, move, edit, reassign, split and delete gestures behave exactly as they do normally, but each one is staged rather than saved. Utilization, availability and over-scheduling validations recalculate against the pending changes, so the scenario can be judged in full before it is committed. Saving replays every staged change through the same validation the live planner uses; exiting discards them.

#### Who it’s for

Resource Managers and Project Managers who need to test an allocation scenario without affecting live schedules.

#### Why use it

Allows a staffing scenario to be built and compared end to end, then applied in a single action or abandoned with no trace left behind.

#### How to Use It

1. Open the **Resource Planner**
2. Click the **Draft** toggle in the toolbar. A banner appears reading **Draft mode — changes are local until you save**
3. Make scheduling changes as normal. The banner counter shows how many changes are **unsaved**
4. Click the **unsaved** counter to open the list of pending changes, where each entry has its own **Discard** button
5. Click **Undo** (or press Ctrl+Z) to reverse the most recent change
6. Click **Save** to apply every staged change, or **Exit** to leave draft mode and discard them

#### Tips

- The planner can also be opened directly in draft mode by adding `?draft=1` to the planner URL
- Filters and presets are locked while a draft is open
- Switching between the Planned, Scheduled and Availability views mid-draft recalculates the cells using each view’s own rules
- The Utilization view reports actuals, so staged changes do not alter it
- If the server rejects one of the changes while saving, the draft is cleared and the planner reloads from the server. Changes that were already applied are kept; the rejected one has to be redone

## 2. Views and Timeline

### 2.1 Planned View (PAS)

Shows hours from Project Assignment Schedules — high-level resource allocation at the project level.

#### What it does

Displays the planned hours allocated to each resource for each project per time period. Project Assignment Schedules (PAS) represent the “big picture” view of how resources are distributed across projects.

#### Who it’s for

Resource Managers and PMOs who need to see high-level allocation patterns.

#### Why use it

Provides a strategic view of resource distribution without task-level detail. Useful for capacity planning and portfolio-level decisions.

![Screenshot of the Planned View displaying project-level allocation hours per resource with colored blocks representing PAS data](https://klient.com/wp-content/uploads/2026/07/resource-planner-f2-planned-view-pas-hours-scaled.png)

#### How to Use It

1. Click **Planned** in the view toggle bar
2. The grid displays PAS hours per resource per time period
3. Hover over a block to see assignment details (configurable via PA Tooltip field set)

#### Tips

- PAS changes do NOT flow down to TAS. The sync is one-way: TAS → PAS only (controlled by Sync Schedules field on the project)
- Use Planned View for initial capacity planning before drilling into task-level scheduling

### 2.2 Scheduled View (TAS)

Shows hours from Task Assignment Schedules — task-level work assignments.

#### What it does

Displays the scheduled hours for each resource on specific tasks. Task Assignment Schedules (TAS) represent the detailed, day-by-day work plan.

#### Who it’s for

Project Managers and Team Leads who need to see and manage detailed work schedules.

#### Why use it

Provides the most granular view of resource scheduling. This is where day-to-day schedule management happens.

#### How to Use It

1. Click **Scheduled** in the view toggle bar (this is the default view)
2. The grid displays TAS hours per resource per time period
3. Click a cell to edit hours inline
4. Hover over a block to see assignment details (configurable via TA Tooltip field set)

#### Tips

- Scheduled View is the default when opening the Resource Planner
- Changes made here automatically roll up to PAS if Sync Schedules is enabled on the project
- Scheduling hours outside task dates will update task dates (see section 5.2)

### 2.3 Utilization View

Shows resource utilization as percentages with color-coded thresholds.

#### What it does

Transforms the grid into a percentage-based dashboard. Each cell shows a resource’s utilization for that period, calculated from scheduled hours divided by available hours. Color coding indicates whether the resource is on-target (green), under-utilized (yellow), or over-allocated (red).

#### Who it’s for

Resource Managers, PMOs, and executives who need to monitor team utilization.

#### Why use it

Instantly identifies over-allocated and under-utilized resources. Enables data-driven capacity decisions.

![Screenshot of the Utilization View displaying percentage values in cells with green yellow and red color coding based on thresholds](https://klient.com/wp-content/uploads/2026/07/resource-planner-f3-utilization-view-color-coded-cells-scaled.png)

#### How to Use It

1. Click **Utilization** in the view toggle bar
2. Review cells: green = on target, yellow = below range, red = above range
3. Click a cell to see the breakdown of billable and non-billable hours

#### Tips

- Color thresholds are configurable via Klient Configuration custom settings
- The Utilization Scheduler batch job must be running for utilization records to be current
- Time Off inclusion is controlled by the “Include PTO in Utilization” custom setting

### 2.4 Availability View

Shows remaining resource capacity after scheduled work.

#### What it does

Displays how many hours each resource has available per time period. Calculates availability by subtracting scheduled hours from the resource’s Work Schedule hours. Supports Plan Availability (based on PAS) and Actual Availability (based on TAS) sub-views. Turn on **Apply Target Utilization %**, which appears only in this view, to use the scheduled hours multiplied by the Work Schedule’s **Target Utilization %** as capacity instead. A blank or 0 target counts as 100%, so the numbers do not change.

#### Who it’s for

Resource Managers looking for available capacity to staff new work.

#### Why use it

Quickly answers “who is free and when?” without manual calculations.

#### How to Use It

1. Click **Availability** in the view toggle bar
2. Review available hours per resource per time period
3. Green cells indicate capacity, red cells indicate over-allocation

#### Tips

- Availability calculations depend on accurate Resource Work Schedules
- The Availability View has sub-views for Plan Availability and Actual Availability

### 2.5 Timeline Controls

Switch between Day, Week, Month, and Quarter views to adjust the time scale.

#### What it does

Controls the granularity of the planner grid columns. Day shows individual days, Week (default) groups by week, Month by month, and Quarter by quarter. Includes calendar widget for date navigation.

#### Who it’s for

All planner users.

#### Why use it

Adjust the time horizon to match your planning needs — detailed daily scheduling or high-level quarterly capacity.

#### How to Use It

1. Click **Day**, **Week**, **Month**, or **Quarter** in the toolbar
2. Use the **left/right arrows** to move forward or backward in time
3. Click **Today** to return to the current date
4. Click the **calendar icon** to jump to a specific date

## 3. Filtering and Search

### 3.1 Multi-Criteria Filtering

Filter the planner by Resource, Project, Account, Team, Queue, Role, Skill, Region, Practice, and Location.

#### What it does

Narrows the displayed resources and projects based on multiple criteria. Filters can be combined to create precise views.

#### Who it’s for

All planner users who need to focus on specific resources or projects.

#### Why use it

Reduces noise and focuses the grid on the resources and projects relevant to your current task.

![Screenshot of the filter panel showing dropdown selectors for Resource, Project, Account, Team, Queue, Role, Skill, Region, Practice, Location](https://klient.com/wp-content/uploads/2026/06/resource-planner-f4-filter-panel.png)

#### How to Use It

1. Click the **Filters** button in the toolbar
2. Select a filter category (e.g., **Role**)
3. Choose specific values from the picklist
4. Add additional filter categories as needed
5. Click **Apply**

#### Tips

- Filters are cumulative: adding multiple criteria narrows results further
- For detailed filter usage, see the Filters Quick Start Guide
- Save your preferred filter combination as a Preset for reuse

### 3.2 Filter by Project Owner

Filter resources to show only projects owned by specific users.

#### What it does

Narrows the planner to show only projects where the Project Owner matches the selected users.

#### Who it’s for

Resource Managers who want to review staffing for a specific PM’s projects.

#### Why use it

Quickly see all projects and resource allocations for a particular project manager.

#### How to Use It

1. Click **Filters** in the toolbar
2. Select **Project Owner** filter
3. Search for and select one or more project owners
4. Click **Apply**

### 3.3 Filter by Project Type

Filter to show only projects of a specific type.

#### What it does

Narrows the planner to show only projects matching the selected project type.

#### Who it’s for

Resource Managers who want to focus on specific categories of work (e.g., Fixed Price, Time & Materials).

#### How to Use It

1. Click **Filters** in the toolbar
2. Select **Project Type** filter
3. Choose project type values
4. Click **Apply**

### 3.4 Filter by Project Status / Assignment Status

Filter by the status of projects or assignments.

#### What it does

Shows only projects or assignments matching selected statuses (e.g., In Progress, Pipeline, Booked).

#### Who it’s for

All planner users who need to focus on active work or pipeline.

#### How to Use It

1. Click **Filters** in the toolbar
2. Select **Project Status** or **Assignment Status** filter
3. Choose status values
4. Click **Apply**

### 3.5 Visibility Toggles

Control what appears on the planner grid using toolbar toggles.

#### What it does

Quick on/off toggles that control visibility of specific data types on the grid. Available Toggles: **Hide Empty Rows** — Hide resources or projects with no data in the visible date range; **Billable Only** — Show only billable projects and tasks; **Show Placeholders** — Show or hide placeholder resources (unfilled positions); **Show Archived** — Include archived projects in the grid; **Hide Blank Project** — Hide projects without any assignments; **Hide Holiday/PTO** — Remove Time Off and Holiday rows from the grid; **Exclude Time Off from Totals** — Keep Time Off and Holiday hours out of allocation totals while the rows stay visible (see 9.4).

#### Who it’s for

All planner users.

#### Why use it

Quickly clean up the grid by hiding irrelevant data without creating complex filters.

![Screenshot of the Resource Planner toolbar highlighting toggle buttons for Hide Empty Rows, Billable Only, Show Placeholders, Show Archived](https://klient.com/wp-content/uploads/2026/06/resource-planner-f5-toolbar-visibility-toggles.png)

#### Tips

- The Hide Empty Rows toggle may hide resources that have data in a different view mode. For example, a resource with Scheduled hours but no Planned hours will be hidden when viewing Planned with Hide Empty Rows enabled.

### 3.6 Filter Labels Display

Shows active filter names above the planner grid.

#### What it does

When filters are applied, the active filter criteria display as labels above the grid so you can see at a glance what filters are active.

#### Who it’s for

All planner users.

#### Why use it

Prevents confusion about why certain resources or projects are not visible. Makes it easy to identify and remove active filters.

### 3.7 Skill Filter — Filter Logic and Proficiency

Combine skills with your own AND/OR logic — including parentheses — and filter each skill by a proficiency percentage in the Global Resource Planner.

#### What it does

In the **Skill(s)** section of the Filter panel, each selected skill appears as its own numbered row. As soon as you add a second skill, a **Filter Logic** field appears where you write how the skills combine, referring to each one by its number — for example **{1} AND ({2} OR {3})**. Parentheses are honored exactly as written, so you control the grouping rather than inferring it from the order of the skills. Leave the field empty and **all** selected skills are required (AND). A line below the field restates the logic in plain language so you can see how the condition will be evaluated before you apply it. Each skill row also carries a **Proficiency** operator — **Any**, **Greater than %**, **Less than %**, or **Between % – %** — so you can match on skill level, not just whether the resource has the skill.

#### Who it’s for

Resource managers and staffing leads using the Resource Planner — the Global Resource Planner (Resource and Role views), the project-scoped Resource Planner, or My Resource Planner.

#### Why use it

Pinpoint exactly the right people — for example "someone who knows Apex, plus either French or PMP", or "a Salesforce expert rated above 80%" — and express that precisely, instead of returning everyone who has any one of the selected skills.

#### How to Use It

1. Open the **Resource Planner** and click the **Filter** (funnel) button.
2. In the **Skill(s)** section, search for and select the skills you need. Each one is numbered in the order you add it.
3. Optionally set a **Proficiency** rule on any skill — Greater than, Less than, or Between a percentage.
4. From the second skill onward, use the **Filter Logic** field to write how the skills combine, referring to each by its number — `AND`, `OR` and parentheses are supported, for example `{1} AND ({2} OR {3})`. Leave it empty to require every skill.
5. Check the line below the field — it restates your logic using the skill names, so you can confirm it before applying.
6. Click **Apply**. Save the view as a Preset to reuse the same filter later — the skills, their order, your filter logic and any proficiency rules are stored with your saved Resource Planner views and restored when you reopen them.

#### Tips

- An empty Filter Logic field means **every** selected skill must match (AND). To match any of them instead, write it out — for example `{1} OR {2} OR {3}`.
- Parentheses decide the grouping. Without them, `AND` is evaluated before `OR`, so `{1} OR {2} AND {3}` means `{1} OR ({2} AND {3})` — write the parentheses when you want it read differently.
- Every skill you add must appear in the logic. If the logic references a skill that isn’t there, is missing an operator, or has unbalanced parentheses, an inline message explains the problem and **Apply** is blocked until it’s corrected.
- Use the **Remove** link beside **Filter Logic** to clear the field and go back to requiring all skills.
- Removing a skill renumbers the remaining ones. If that leaves your logic pointing at a number that no longer exists, the field flags it rather than quietly changing what you asked for.
- Proficiency comes from each resource’s skill rating. When a resource has more than one rating for the same skill, the **highest** rating is used. A skill with no rating counts as 0%.
- This applies throughout the Resource Planner — the Global Resource Planner (Resource and Role views), the project-scoped Resource Planner, and My Resource Planner. The Resource Request Planner and Compare Resources match any selected skill.
- Saved views created before this change keep the logic they were saved with, shown as the equivalent expression in the Filter Logic field, so their results do not change.

## 4. Assignment Management

### 4.1 Create Project Assignment

Assign a resource to a project directly from the planner grid.

#### What it does

Creates a new Project Assignment (PA) linking a resource to a project. Supports dialog-based creation or drag-and-drop on the grid. Includes options for hours, dates, role, and Time-Based Scheduling.

#### Who it’s for

Resource Managers and Project Managers.

#### Why use it

Staff projects without leaving the planner interface.

![Screenshot of the assignment creation dialog showing project selector, role dropdown, hours field, date pickers, Distribute Evenly checkbox](https://klient.com/wp-content/uploads/2026/07/resource-planner-f6-create-assignment-dialog-role-hours.png)

#### How to Use It

1. Click on an empty cell at the intersection of a resource row and date column
2. In the dialog, select the **Project** and **Project Role**
3. Set **Start Date** and **End Date**
4. Enter total **Hours**
5. Check **Distribute Evenly** to spread the hours equally across the days the resource can work in that range, taking any Resource Schedule into account. If unchecked, hours are assigned as a single block.
6. Click **Save**

### 4.2 Edit Project Assignment

Modify an existing Project Assignment from the planner.

#### What it does

Opens an edit dialog for an existing assignment with tabs for Edit Resource, Swap Resource, and Add Task Assignment. Allows changing role, dates, hours, and assignment status.

#### Who it’s for

Resource Managers and Project Managers.

#### How to Use It

1. Click on an existing assignment block on the grid
2. The edit dialog opens with available tabs:

  - **Edit Resource** — Change role, dates, hours, status
  - **Swap Resource** — Replace with a different resource
  - **Add Task Assignment** — Create task-level assignments under this PA

3. Make changes and click **Save**

### 4.3 Delete Project Assignment

Remove a Project Assignment from the planner.

#### What it does

Deletes the selected Project Assignment and its associated schedule blocks from the grid.

#### Who it’s for

Resource Managers and Project Managers.

#### How to Use It

1. Click on an assignment block
2. Click **Delete** in the edit dialog
3. Confirm the deletion

### 4.4 Re-assign PAS/TAS

Reassign project or task assignment schedules from one resource to another.

#### What it does

Transfers existing assignment schedules to a different resource while preserving the schedule details (dates and hours). Available for both Project Assignment Schedules (PAS) and Task Assignment Schedules (TAS).

#### Who it’s for

Resource Managers who need to move work between team members.

#### Why use it

Quickly redistribute work when a resource becomes unavailable without recreating schedules from scratch.

![Screenshot of the reassignment dialog displaying current resource schedule and a selector for choosing the target resource](https://klient.com/wp-content/uploads/2026/07/resource-planner-f7-reassign-dialog-target-resource-scaled.png)

#### How to Use It

1. Right-click on an assignment block
2. Select **Reassign** from the context menu
3. Search for and select the target resource
4. Review the schedule that will be transferred
5. Click **Confirm**

### 4.5 Swap Resource

Replace one resource with another on an existing assignment while preserving the schedule.

#### What it does

Swaps the assigned resource on a Project Assignment. The replacement resource inherits the existing schedule (dates, hours, and assignment details).

#### Who it’s for

Resource Managers and Project Managers.

#### Why use it

When a team member leaves a project or becomes unavailable, swap in a replacement without losing the schedule.

#### How to Use It

1. Click on an existing assignment block
2. Select the **Swap Resource** tab in the edit dialog
3. Search for the replacement resource
4. Review the schedule transfer
5. Click **Save**

#### Tips

- Compare candidates first using the **Compare Resources** feature before swapping
- The original resource’s schedule is fully transferred to the replacement

### 4.6 Right-Click Context Menu

Access quick actions by right-clicking assignment blocks on the grid.

#### What it does

Provides a context menu with options for Move, Reassign, Delete, and Bulk operations on assignment blocks.

#### Who it’s for

All planner users who need quick access to common actions.

#### Why use it

Faster than opening the edit dialog for common operations.

![Screenshot of the right-click context menu displaying options for Move to Date, Reassign, Delete, and Bulk Delete Move](https://klient.com/wp-content/uploads/2026/07/resource-planner-f8-context-menu-move-reassign-delete-scaled.png)

### 4.7 Time-Based Scheduling — Planned View (PAS)

Spread a target number of hours across a date range on a **Project Assignment**, with the daily split calculated from the resource’s Work Schedule.

#### What it does

On the planner’s **Planned** view, the **Time Based Scheduling** tab of the **New Schedule** modal takes a single Hours figure and a frequency, then calculates the per-day hours from the resource’s Work Schedule and writes them as Project Assignment Schedules.

#### Who it’s for

Resource Managers staffing at the project level — booking capacity on a project before the work is broken down into tasks.

#### Why use it

Book “20 hours a week on this project” in one step instead of typing each day, and without needing any tasks to exist yet.

![New Schedule modal on the Time Based Scheduling tab in the Resource Planner Planned view, showing the Project field, Start and End Date, Resource Work Schedule, Hours, Status, and the Per Day, Per Week, Per Month and Per Quarter frequency options](https://klient.com/wp-content/uploads/2026/09/resource-planner-time-based-scheduling-planned-pas.png)

#### How to Use It

1. Open the **Resource Planner** and set the view to **Planned**
2. Expand a resource to show its project rows
3. Drag across the timeline on a **project** row — the **New Schedule** modal opens
4. Select the **Time Based Scheduling** tab
5. Confirm **Start Date** and **End Date**
6. Enter **Hours** and choose a **Schedule Frequency** — **Per Day**, **Per Week**, **Per Month** or **Per Quarter**
7. Set **Status**, and leave **Consider Timeoff/Holidays** checked to skip PTO and holidays
8. Review the calculated per-day values under **Edit Schedule**, then click **Save**

#### Tips

- This writes **Project Assignment Schedules**. For the task-level equivalent, see [5.6 Time-Based Scheduling — Scheduled View (TAS)](#feature-5-6)
- **Start Time and End Time are not available in Planned view.** The time pickers appear only in **Scheduled** view, where schedules are created against task assignments
- The **Status** picklist here is the Project Assignment status (for example **Booked**); Scheduled view shows the Task Assignment Schedule status instead
- Requires a populated Resource Work Schedule. If the resource has no hours for any day of the week, Save is blocked with “Work schedule cannot be empty or zero for the entire week”
- If the per-day values under **Edit Schedule** add up to more than the **Hours** you entered, the larger total is saved

## 5. Task Assignment and Scheduling

### 5.1 Create and Edit Task Assignments

Create task-level assignments under an existing Project Assignment.

#### What it does

Links a resource to a specific task within a project by creating a Task Assignment. Includes setting the scheduling mode, hours, and date range.

#### Who it’s for

Project Managers and Team Leads.

#### How to Use It

1. Click an existing Project Assignment block
2. Select the **Add Task Assignment** tab
3. Choose the **Task** from the project’s task list
4. Set the **Scheduling Mode**, **Hours**, **Start Date**, and **End Date**
5. Click **Save**

#### Tips

- Tasks marked **Close Time Entry** are excluded from the task picklist
- The resource must have an active Project Assignment before Task Assignments can be created

### 5.2 Edit Task Assignment Schedule

Edit scheduled hours directly on the planner grid.

#### What it does

Allows inline editing of daily or weekly scheduled hours by clicking on grid cells. Supports drag-and-drop of individual schedule blocks to reschedule to different dates.

#### Who it’s for

Project Managers and Team Leads managing detailed schedules.

![Screenshot of the planner grid with a cell in edit mode showing an hours input field for entering or modifying daily scheduled hours](https://klient.com/wp-content/uploads/2026/07/resource-planner-f9-inline-schedule-editing-hours-scaled.png)

#### How to Use It

1. In **Scheduled** view, click on a cell to edit hours for that day/week
2. Enter the new value and press **Enter** or click away to save
3. To move a block: click and drag it to a new date position on the same row

### 5.3 Drag and Drop PAS/TAS Groups

Move entire assignment blocks or multi-select groups to new dates.

#### What it does

Allows bulk movement of assignment blocks by selecting multiple blocks and dragging them as a group to a new date range.

#### Who it’s for

Resource Managers handling schedule shifts affecting multiple assignments.

#### How to Use It

1. Click an assignment block to select it
2. Hold **Ctrl/Cmd** and click additional blocks to multi-select
3. Drag the selected group to the target date range
4. Release to drop — schedules update to the new dates

**⚠️ Not available in Hour view:** Drag-and-drop is disabled when the timeline is set to Hour (Day) granularity. Use Day, Week, or Month view instead.

#### Tips

- Same date-range warning applies: moving outside task dates updates task dates
- Use this for team-wide schedule shifts (e.g., project delay affecting all resources)

### 5.4 Assignment Split

Split a single assignment across multiple resources.

#### What it does

Divides a Task Assignment’s hours between two or more resources. Each resource receives a portion of the total scheduled hours.

#### Who it’s for

Project Managers who need shared responsibility on a task.

#### How to Use It

1. Click on a Task Assignment block
2. Select **Assignment Split** from the menu
3. Add the additional resource(s) and specify the hour split
4. Click **Save**

### 5.5 Distribute Evenly

Auto-distribute hours across a schedule date range, using the schedule that governs each day.

#### What it does

When creating or editing an assignment, Distribute Evenly first works out which days in the range the resource can actually work: a day counts when the schedule governing it shows hours above zero — the Resource Schedule covering that date, or, where none covers it, the assignment’s own booked day pattern on project rows and the Work Schedule on task rows. Holidays and Time Off days are excluded. The total is then divided **equally** across the days that remain, so a 3-hour day and an 8-hour day receive the same amount. If unchecked, hours are assigned as a single block.

#### Who it’s for

Resource Managers and Project Managers.

#### Why use it

Creates realistic schedules that respect the resource’s working hours instead of lumping all hours into one day.

#### How to Use It

1. When creating or editing an assignment, enter the total **Hours**
2. Check the **Distribute Evenly** checkbox
3. Hours are automatically spread across the working days of whichever schedule governs each date — the Resource Schedule covering it, or the Work Schedule where none does
4. Click **Save**

#### Worked example

20 hours across Monday 7 to Friday 11 September, with a Resource Schedule giving Monday to Thursday 6 hours and Friday blank: four workable days, so 5 hours each on Monday to Thursday and nothing on Friday.

A Resource Schedule changes **which days** receive hours, not **how much** each day receives. If it gives Monday 3 hours and Tuesday 8, both days still receive the same amount when hours are distributed evenly, and a day it sets to zero receives nothing at all.

With **Distribute evenly** turned off in the week-total edit modal, hours instead fill each day up to that day’s own effective hours, in date order, until the total is used up; anything left over is added to the last day that received hours.

#### Tips

- Requires a complete Resource Work Schedule with daily hours defined
- If unchecked, the full hours amount appears in a single block
- Date-ranged Resource Schedules are honoured when deciding which days count as workable — see [9.5 Resource Schedules](#feature-9-5)

### 5.6 Time-Based Scheduling — Scheduled View (TAS)

Spread a target number of hours across a date range on a **Task Assignment**, with optional start and end times applied to every day covered.

#### What it does

On the planner’s **Scheduled** view, the **Time Based Scheduling** tab of the **New Schedule** modal takes a single Hours figure and a frequency, calculates the per-day hours from the resource’s Work Schedule, and writes them as Task Assignment Schedules. Start and end times can be applied across the whole range.

#### Who it’s for

Resource Managers and Project Managers scheduling named work — allocating a weekly or monthly load to a specific task.

#### Why use it

Load a task with “20 hours a week” and, when the working day matters, stamp the same start and end time on every day in one go.

![New Schedule modal on the Time Based Scheduling tab in the Resource Planner Scheduled view, showing the Task field, Start and End Date, Resource Work Schedule, Start Time and End Time pickers, Hours, Status, and the Per Day, Per Week, Per Month and Per Quarter frequency options](https://klient.com/wp-content/uploads/2026/09/resource-planner-time-based-scheduling-scheduled-tas.png)

#### How to Use It

1. Open the **Resource Planner** and set the view to **Scheduled**
2. Expand a resource, then a project, to show its task rows
3. Drag across the timeline on a **task** row — the **New Schedule** modal opens
4. Select the **Time Based Scheduling** tab
5. Confirm **Start Date** and **End Date**, and adjust **Start Time** and **End Time** if the working day matters
6. Enter **Hours** and choose a **Schedule Frequency** — **Per Day**, **Per Week**, **Per Month** or **Per Quarter**
7. Set **Status**, and leave **Consider Timeoff/Holidays** checked to skip PTO and holidays
8. Review the calculated per-day values under **Edit Schedule**, then click **Save**

#### Tips

- This writes **Task Assignment Schedules**. For the project-level equivalent, see [4.7 Time-Based Scheduling — Planned View (PAS)](#feature-4-7)
- **Start Time** and **End Time** are available here only — they do not appear in Planned view. They default to **9:00 AM – 5:00 PM** and step in 5-minute increments *(added in 51.11)*
- Dragging a range on the planner pre-fills the tab with the times from your selection, so you only adjust them when you need something different
- The chosen times are written to **every day the schedule covers** — across all four frequencies, and when **Distribute Evenly** is used
- The **Status** picklist here is the Task Assignment Schedule status; Planned view shows the Project Assignment status instead
- The same **Time Based Scheduling** tab also appears when you edit a task assignment’s schedule from the **Task Side Panel**; on that surface it always writes Task Assignment Schedules
- Requires a populated Resource Work Schedule. If the resource has no hours for any day of the week, Save is blocked with “Work schedule cannot be empty or zero for the entire week”

## 6. Display and Visual

### 6.1 Group By Options

Organize the planner grid by Resource, Project, or Project Role.

#### What it does

Changes the primary grouping of the grid rows. Resource View shows resources as primary rows with projects as children. Project View shows projects as primary rows with resources as children.

#### Who it’s for

All planner users.

#### How to Use It

1. Click the **Group By** selector in the toolbar
2. Choose **Resource View** or **Project View**
3. The grid reorganizes accordingly

### 6.2 Group By Project Role

Group resources by their project role for role-based capacity planning.

#### What it does

Organizes resources into groups based on their Project Role (e.g., Developer, Consultant, Project Manager). Helps identify capacity gaps or surpluses by role.

#### Who it’s for

Resource Managers doing role-based capacity planning.

#### How to Use It

1. Click the **Group By** selector in the toolbar
2. Choose **Project Role**
3. Resources are grouped under role headings

### 6.3 Sort By Role

Sort resources within each group by their project role.

#### What it does

Applies a secondary sort by Project Role within the current grouping. Useful when combined with Resource View or Project View to further organize the display.

#### Who it’s for

All planner users who want role-based ordering.

#### How to Use It

1. Click the **Sort By** selector in the toolbar
2. Choose **Role**
3. Resources reorder by role within each group

### 6.4 Color Coding

Configurable color thresholds for utilization and availability cells.

#### What it does

Applies color coding to grid cells based on whether values are above, below, or equal to target ranges. Default colors: red (above range/over-allocated), yellow (below range/under-utilized), green (equal/on target).

#### Who it’s for

All planner users in Utilization and Availability views.

#### Why use it

Instantly identifies resource allocation issues through visual cues.

![Screenshot of the color coding panel displaying configurable colors for above range, below range, and equal range with hex color values](https://klient.com/wp-content/uploads/2026/06/resource-planner-f11-color-coding-configuration.png)

#### Tips

- Colors are configured in **Klient Configuration** custom settings (org-wide)
- The **Color Coding** button in the toolbar opens a panel to preview and adjust colors

### 6.5 Status Colors

Customizable colors for Project Status (the band beside each project name) and for Project Assignment Schedule and Task Assignment Schedule status (the assignment blocks).

#### What it does

Three separate color sets are available. **Project Status** colors fill only the band beside each project name; they do not color assignment blocks. Each assignment block takes the color of its schedule’s status: the Project Assignment Schedule (Krow__Project_Assignment_Schedule__c) status in the **Planned** view, and the Task Assignment Schedule (Krow__Task_Assignment_Schedule__c) status in the **Scheduled** view. When a schedule has no status, the status of its Project Assignment or Task Assignment is used. A Task Assignment with **Hold** (Krow__Hold__c) checked always shows yellow, whatever its status.

#### Who it’s for

All planner users.

#### How to Configure

1. Open the **App Launcher** and search for **Color Mapping**
2. Modify colors for each status value
3. Colors apply to assignment blocks and project bands. Summary rows and availability cells use separate range colors, so they do not change with these settings.

#### Tips

- The system matches colors using the API name (not label) of custom Project Status values
- If your custom status colors don’t match, verify the API name in the **Color Mapping** configuration

### 6.6 Summary Row

Aggregated total and net available hours displayed per column.

#### What it does

Shows a summary row at the bottom of the grid (or per group) with Total Available Hours and Net Available Hours for each time period column.

#### Who it’s for

Resource Managers who need quick capacity totals.

![Screenshot of the planner grid bottom showing Summary Row with total and net available hours aggregated per column with hour labels](https://klient.com/wp-content/uploads/2026/07/resource-planner-f12-summary-row-total-net-available-scaled.png)

### 6.7 Hours / Percentage Toggle

Switch between displaying absolute hours and percentage values.

#### What it does

Toggles the grid cell display between raw hours (e.g., “40h”) and percentages (e.g., “100%”). Applies across all views.

#### Who it’s for

All planner users.

#### How to Use It

1. Click the **Hours/%** toggle in the toolbar
2. The grid updates to show the selected format

### 6.8 Display Actual Hours

Toggle to overlay actual logged hours on the schedule grid.

#### What it does

When enabled, shows the actual hours logged (from timesheets) alongside or overlaid on the scheduled hours. Helps identify variance between planned and actual work.

#### Who it’s for

Project Managers monitoring schedule adherence.

#### How to Use It

1. Click the **Display Actual Hours** toggle in the toolbar
2. Actual hours appear on the grid, allowing comparison with scheduled hours

### 6.9 Fields Below Task Name

A configurable line of Klient Task fields shown beneath each task name on the planner grid.

#### What it does

Shows the fields in the **Resource Planner - Fields Below Task Name** field set on Klient Task as one comma-separated line under each task name. Hovering over a value shows which field it comes from. Empty values are skipped, so a task with no values shows its name only.

#### Who it’s for

Resource Managers and planners who need task details such as dates, status, priority or hours while they plan.

#### Why use it

Read a task’s key details straight from the planning grid instead of opening the task or hovering over its information icon.

![Global Resource Planner in the Scheduled view, with resource Bailey Noir expanded over the project Acme - SaaS Implementation and three task rows highlighted and labelled NEW IN 51.12: each task name - BUILD, DELIVER and TRAIN - carries a compact comma-separated line beneath it showing the configured Klient Task fields, for example 2026-02-12, 2026-09-23, In Progress, High, 40, 144 for start date, due date, status, priority, estimated hours and scheduled hours, with the timeline bars alongside staying aligned as the rows grow.](https://klient.com/wp-content/uploads/2026/09/resource-planner-fields-below-task-name-51-12-scaled.png)

#### How to Use It

1. Go to **Setup → Object Manager → Klient Task → Field Sets**
2. Edit **Resource Planner - Fields Below Task Name**
3. Add, remove or reorder fields, then save
4. Open the Resource Planner and expand a project: the line appears under each task name

#### Tips

- By default the field set shows **Start Date**, **Due Date**, **Status**, **Priority**, **Estimated Hours** and **Scheduled Hours**
- Works in the **Day**, **Week**, **Month** and **Quarter** views, grouped by **Role**, **Resource** or **Project**
- Fields a user is not allowed to read are left out for that user
- Task rows grow to fit the line; emptying the field set returns them to name only at their original height
- Around five fields keeps each row easy to read

### 6.10 Fields Below Resource Name

A configurable line of Project Resource fields shown beneath each resource name on the planner grid.

#### What it does

Shows the fields in the **Resource Planner - Fields Below Resource Name** field set on Project Resource as one comma-separated line under each resource name. Hovering over a value shows which field it comes from. When the line is too long for the column it is shortened, and the information icon (ⓘ) on the resource row shows every field in full.

#### Who it’s for

Resource Managers and planners who need resource attributes such as role, region, practice or location while they plan.

#### Why use it

See the attributes that matter for a staffing decision straight from the planning grid, without opening the resource record.

![Resource Planner grid where the resource Blake Gurpreet shows the configured Project Resource fields on a line beneath the name, highlighted and labelled NEW IN 51.11, with that same resource's information icon tooltip open alongside listing Project Role Integrator, Region Asia Pacific, Practice Managed Services, Location Remote and Organization Klient PSA as Label colon Value pairs](https://klient.com/wp-content/uploads/2026/08/resource-planner-fields-below-resource-name-tooltip-51-11.png)

#### How to Use It

1. Go to **Setup → Object Manager → Project Resource → Field Sets**
2. Edit **Resource Planner - Fields Below Resource Name**
3. Add, remove or reorder fields, then save
4. Open the Resource Planner grouped by **Resource** or **Role**: the line appears under each resource name

#### Tips

- By default the field set shows **Project Role**, **Region**, **Practice**, **Location** and **Organization**
- This line replaces the role line that used to appear under the resource name; Project Role is in the default field set, so the role stays visible
- Empty values are skipped, and fields a user is not allowed to read are left out for that user
- Emptying the field set restores the original role-only line
- For the same kind of line under task names, see [6.9 Fields Below Task Name](#feature-6-9)

## 7. Navigation and Controls

### 7.1 Calendar Widget and Date Picker

Navigate to specific dates using the calendar widget.

#### What it does

Provides a mini-calendar for jumping to any date range. Includes Today button and arrow navigation.

#### How to Use It

1. Click the **calendar icon** in the toolbar
2. Select a date to center the grid on that period
3. Use **left/right arrows** for incremental navigation
4. Click **Today** to return to the current period

### 7.2 Full Screen

Expand the planner to fill the entire browser window.

#### What it does

Removes Salesforce navigation and sidebar, giving the planner maximum screen space.

#### How to Use It

1. Click the **Full Screen** button in the toolbar
2. Click again (or press **Esc**) to exit full screen

### 7.3 Expand / Collapse All

Expand or collapse all grouped rows at once.

#### What it does

When using Group By (Resource or Project), expands all groups to show their children or collapses all to show only group headers.

#### How to Use It

1. Click the **Expand All** button to show all nested rows
2. Click the **Collapse All** button to hide nested rows

### 7.4 Load More / Refresh

Load additional resources or refresh the current data.

#### What it does

Load More adds the next batch of resources beyond the initial load limit. Refresh reloads the current grid data from the server.

#### How to Use It

1. Click **Load More** to load additional resources (batch size controlled by “Resource Planner Data Load Batch Size” setting)
2. Click **Refresh** to reload current data

### 7.5 Export to PDF / PNG

Export the current planner view as a PDF or PNG file.

#### What it does

Generates a downloadable PDF or PNG image of the current planner grid with all visible data, colors, and formatting.

#### Who it’s for

Managers who need to share resource plans offline or in presentations.

![Screenshot of the Export dropdown menu showing options to download the Resource Planner view as PDF or PNG file format](https://klient.com/wp-content/uploads/2026/06/resource-planner-f13-export-options-pdf-png.png)

#### How to Use It

1. Click the **Export** button in the toolbar
2. Choose **PDF** or **PNG**
3. The file downloads to your computer

#### Tips

- Requires the **Allow Gantt Export** (Krow__Allow_Gantt_Export__c) Klient Configuration setting to be enabled
- The export captures the current view including filters and timeline

## 8. Resource Comparison

### 8.1 Compare Resources

Side-by-side resource comparison with skills, availability, and work schedules.

#### What it does

Displays resource cards side by side showing skills, proficiency ratings, current availability hours, work schedule, and existing project load. Supports Propose (tentative) and Book (confirmed) actions directly from the comparison.

#### Who it’s for

Resource Managers and Staffing Coordinators.

#### Why use it

Make informed staffing decisions by comparing candidates before committing to an assignment.

![Screenshot of the Compare Resources feature displaying two resource cards with listed skills, availability hours, and action buttons](https://klient.com/wp-content/uploads/2026/07/resource-planner-f14-compare-resources-cards.png)

#### How to Use It

1. From the **Resource Request Planner**, click **Compare Resources**
2. Review the side-by-side resource cards
3. Click **Propose** for tentative assignment or **Book** for confirmed assignment

#### Tips

- Also available from the Swap Resource flow for comparing replacement candidates
- Skills and proficiency come from Resource Skills records

### 8.2 Search Resources

Search for available resources by skills and criteria.

#### What it does

Searches for resources matching specific skills, roles, and availability criteria. Used within the Resource Request Planner and the resourceLookupComponent.

#### Who it’s for

Resource Managers filling resource requests.

#### How to Use It

1. From the Resource Request Planner or Task Assignment panel, click **Search for Resources**
2. Enter search criteria (skills, role, availability)
3. Review matching resources
4. Click **Add/Remove Skills** to refine the search

### 8.3 Available Resource Display

Shows resources with available hours matching the assignment criteria.

#### What it does

Displays a list of resources with their available hours for the selected date range. Shows columns for Resource, Role, Scheduled Hours, and Available Hours with summary totals.

#### Who it’s for

Resource Managers looking for capacity.

## 9. Work Schedules and Time Off

### 9.1 Resource Work Schedules

Custom working hours per resource per week.

#### What it does

Defines the standard working hours for each day of the week (Monday through Sunday) for each resource. The Resource Planner uses this data to calculate availability, distribute hours evenly, and support Time-Based Scheduling.

#### Who it’s for

Administrators and Resource Managers.

#### Why use it

Ensures accurate availability calculations that reflect each resource’s actual working hours (full-time, part-time, custom schedules).

![Screenshot of the Resource Work Schedule record showing fields for Monday through Sunday with configurable daily hours per resource](https://klient.com/wp-content/uploads/2026/07/resource-planner-f15-resource-work-schedule-scaled.png)

#### Tips

- The Work Schedule is the resource’s always-on baseline. To vary hours for a limited period, add a date-ranged **Resource Schedule** (see 9.5) rather than editing the Work Schedule.
- A complete Work Schedule (all working days populated) is required for Time-Based Scheduling
- The Work Schedule governs every date no Resource Schedule covers, and remains the source of **Target Utilization** and **Holiday Schedule**.

### 9.2 Holiday Schedules

Org-wide holiday configuration for non-working days.

#### What it does

Defines organizational holidays that the Resource Planner treats as non-working days. Holidays reduce available hours and are displayed on the planner grid.

#### Who it’s for

Administrators.

#### Why use it

Ensures holiday days are excluded from availability and utilization calculations.

#### Tips

- Holiday Schedules have date ranges and **expire at year-end**. They must be renewed annually.
- Part-time employees may need separate Holiday Schedules with adjusted daily hours since the system does not auto-calculate based on Work Schedules
- If holidays suddenly stop showing on the planner, expired date ranges are the most common cause

### 9.3 Time Off Display

Time Off records displayed on the Resource Planner grid.

#### What it does

Shows approved Time Off as blocks on the planner grid, reducing the resource’s available hours for those dates.

#### Who it’s for

All planner users.

#### Tips

- Time Off inclusion in Utilization View is controlled by the **Include PTO in Utilization** custom setting
- Time Off and Holiday hours are rolled into the resource’s Schedule Hours totals by default. Use **Exclude Time Off from Totals** (see 9.4) to keep them out of the totals while the Time Off blocks stay visible, or **Hide Holiday/PTO** to remove the rows from the grid entirely

### 9.4 Exclude Time Off from Totals

Keep Time Off and Holiday hours out of a resource’s allocation totals while leaving the Time Off blocks on the grid.

#### What it does

The **Exclude Time Off from Totals** toggle stops Time Off and Holiday hours from being rolled into a resource’s Schedule Hours totals. The Time Off and Holiday rows and blocks stay visible on the grid. Find it in the planner settings menu, or as the **Excl. Time Off** pill when the toolbar is in Comfy mode.

#### Who it’s for

Resource managers who need allocation totals that reflect project work only.

#### Why use it

Time Off folded into totals makes a resource look allocated when they are actually away. Excluding it gives an accurate picture of committed project hours without losing sight of the leave itself.

![Screenshot of the Resource Planner settings menu with the Exclude Time Off from Totals toggle switched on, shown beside the Planned view grid with resource schedule hour totals](https://klient.com/wp-content/uploads/2026/07/resource-planner-f19-exclude-time-off-from-totals-scaled.png)

#### Scope

- Applies to the **Planned** and **Scheduled** views.
- **Utilization** and **Availability** are not affected. Time Off in Utilization View remains governed by the **Include PTO in Utilization** custom setting.

#### Tips

- The toggle is off by default and applies to your own session — it does not change what anyone else sees.
- Independent of **Hide Holiday/PTO**. Hide Holiday/PTO removes the Time Off rows from the grid entirely, and therefore from totals in every view. Exclude Time Off from Totals keeps the rows visible and changes only the totals. When Hide Holiday/PTO is on, it takes precedence.
- If totals look unchanged after turning the toggle on, check that the planner is in the Planned or Scheduled view — the toggle has no effect in Utilization or Availability.

### 9.5 Resource Schedules (Date-Ranged Overrides)

Date-ranged working hours that override a resource’s Work Schedule for a specific period.

#### What it does

A Resource Schedule defines hours for each day of the week across a **Start Date** to **End Date** range on a Project Resource. For any date inside that range the Resource Schedule replaces the resource’s Work Schedule; for dates outside every range, the Work Schedule governs. The planner, task scheduling, utilization, availability, timesheets, and time off all resolve the effective hours one calendar date at a time, so a temporary schedule is reflected consistently everywhere.

#### Who it’s for

Administrators and Resource Managers create and maintain Resource Schedules. Everyone else simply sees the correct hours — with one exception, the *My Schedule* section of My Timesheets, described at the end of this section.

#### Why use it

Captures real changes in working pattern — a four-day week for a quarter, reduced hours for a season, a phased return from leave — without editing the standard Work Schedule or correcting figures by hand afterwards.

![Resource Schedules related list on a Project Resource showing three date-ranged schedules with Start Date, End Date and daily hours, and the New button](https://klient.com/wp-content/uploads/2026/08/resource-planner-rs1-project-resource-related-list.png)

#### How to Use It

1. Open the Project Resource record and find the **Resource Schedules** related list, sorted by Start Date, newest first.
2. Click **New**.
3. Set **Start Date** and **End Date**. Both are required and both are inclusive. Any calendar dates are valid — the range does not have to begin on a Monday, end on a Sunday, or span a whole number of weeks.
4. Enter the hours for each day, Mon through Sun. Leave a day blank to make it a non-working day. At least one day must have hours above zero.
5. Click **Save**. The record is named automatically (S-0000, S-0001, and so on).
6. If the range covers dates that already have generated assignment schedules, ask an administrator to run **Recalculate Resource Schedule (Project & Task Assignment Schedules)** on the Utilities page — see *Recalculation is manual* below.

The range must not overlap another Resource Schedule for the same resource. Boundary days count, so two schedules cannot share a start or end date; back-to-back ranges (one ending 13 September, the next starting 14 September) are fine. The three save rules and their exact messages are listed in the [Resource Schedule object reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B6ZxKAK).

![New Resource Schedule modal with required Project Resource, Start Date and End Date fields and Monday to Sunday hour fields](https://klient.com/wp-content/uploads/2026/08/resource-planner-rs2-new-resource-schedule-form.png)

#### Why a dated override rather than editing the Work Schedule

Working patterns change for a while, and then change back. Someone moves to a four-day week for a quarter, drops to reduced hours through a seasonal slowdown, ramps back up gradually after a leave, or joins a project three days a week for its first two months.

A Work Schedule cannot express that. It carries no dates, so editing it applies to every date it is read for — including dates in the past — and there is no way to say *these hours, but only until March*. Leaving the Work Schedule alone and creating Time Off records for the days not worked gets capacity roughly right, but it records the person as *absent* rather than as *working a different pattern*, and it means creating and maintaining an entry for every affected day.

A Resource Schedule records the change once, as what it actually is: a different working pattern, over a defined period, which ends by itself. Capacity, availability, utilization, scheduling, timesheets and time off then read the right hours for each date, without anyone correcting figures by hand afterwards.

#### Two layers, not two Work Schedules

Every Project Resource has exactly one Work Schedule. It holds the hours the resource normally works on each day of the week, it carries no dates, and it applies indefinitely. A Resource Schedule is a second layer on top of it, with a Start Date, an End Date and hours for Monday to Sunday. For every calendar date between those two dates — both included — the Resource Schedule replaces the Work Schedule. A resource may have any number of Resource Schedules, provided their date ranges do not overlap.

|  | Mon | Tue | Wed | Thu | Fri | Sat | Sun | Week |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Work Schedule**<br>the standard week, no dates | 8 | 8 | 8 | 8 | 8 | – | – | 40h |
| **Resource Schedule**<br>7–13 Sep only | 6 | 6 | 6 | 6 | 6 | – | – | 30h |

This resource carries 40 hours in every week of the year, except the week of 7 September, where they carry 30. In the Availability view the same resource shows 40 hours in a week no Resource Schedule covers, 32 hours while a four-day week applies, and 30 hours while a reduced-hours schedule applies:

![Resource Planner Availability view showing weekly capacity changing from 40 hours to 32 hours to 30 hours as different Resource Schedules apply](https://klient.com/wp-content/uploads/2026/08/resource-planner-rs6-availability-effective-hours.png)

#### A Resource Schedule governs its dates completely

Inside its date range a Resource Schedule governs the day **entirely**. Klient never blends the two layers, and never falls back to the Work Schedule to fill in a day the Resource Schedule left blank. A day left blank inside the range is a non-working day — zero hours, not "unspecified, so use the Work Schedule". That is how a four-day week is recorded: leave Friday blank, and every Friday inside the range becomes a non-working day even though the Work Schedule still shows 8 hours.

#### Which control to use

Klient has four ways to say a resource is not working their usual hours. Picking the wrong one is the most common mistake with this feature.

| Situation | Use | Why |
| --- | --- | --- |
| The working pattern itself is different for a period — a four-day week for a quarter, reduced hours for a season, a phased return from leave | **Resource Schedule** | The hours the resource works are genuinely different on those dates, and the change has an end. |
| The resource is away on specific days, but their normal pattern has not changed — holiday, sickness, an appointment | **Time Off** | They are absent from a normal week, not working a different one. |
| Nobody works that day — public holidays, a company shutdown | **Holiday Schedule** | It applies to everyone attached to the schedule, not to one resource. |
| The change is permanent from here on, with no end date | **Edit the Work Schedule** | No date range is needed. Note this also changes how past dates are calculated. |

They combine without conflicting. A Time Off day falling inside a Resource Schedule’s range is deducted against that day’s Resource Schedule hours, not against the Work Schedule, so a half-day off during a 6-hour day behaves correctly.

#### Worked examples

All three use the same base Work Schedule: Monday to Friday 8 hours, Saturday and Sunday empty, 40 hours a week.

**1. A whole week at reduced hours.** One Resource Schedule, 7–13 September, Monday to Friday 6 hours.

| Week | Governed by | Capacity |
| --- | --- | --- |
| 31 Aug – 6 Sep | Work Schedule | 40h |
| 7 – 13 Sep | Resource Schedule | 30h |
| 14 – 20 Sep | Work Schedule | 40h |

**2. A few days in the middle of a week.** A Resource Schedule does not have to line up with a week. This one covers Tuesday 8 to Thursday 10 September only, at 3 hours a day. Capacity is resolved one calendar date at a time, so Monday and Friday keep their Work Schedule hours while Tuesday to Thursday take 3 hours each.

|  | Mon | Tue | Wed | Thu | Fri | Sat | Sun | Week |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Effective hours**<br>week of 7 Sep | 8<br>Work Sch. | 3<br>Res. Sch. | 3<br>Res. Sch. | 3<br>Res. Sch. | 8<br>Work Sch. | – | – | 25h |

#### Two common misreadings

That week is **25 hours** — not 9 hours (the Resource Schedule is not the whole week) and not 40 hours (the Resource Schedule is not ignored just because it fails to start on a Monday).

**3. A range spanning several weeks.** One Resource Schedule from 7 to 20 September, Monday to Thursday 8 hours, Friday blank. It covers two full weeks, and the override applies to both.

| Week | Governed by | Capacity |
| --- | --- | --- |
| 7 – 13 Sep | Resource Schedule | 32h |
| 14 – 20 Sep | Resource Schedule | 32h |
| Across the whole range |  | 64h |

The read-only **Total Hours** field sums the seven day values, so it describes a single week rather than the range: on this example it reads 32 while the range carries 64 hours, and on example 2 it reads 9 for a week that is really 25 hours. It is deliberately kept off the page layout and the related list for that reason. Never multiply it by a number of weeks to get range capacity — capacity is always resolved day by day.

#### Seeing which schedule applies while you schedule

When you create a schedule from the Resource Planner, the New Schedule modal shows a read-only **Existing Resource Schedule for this period** panel. It lists every Resource Schedule that overlaps the Start Date to End Date you have chosen, each with its date range and its Monday to Sunday hours, so you can see the hours that actually apply before committing any. It appears on both the Standard Scheduling and Time Based Scheduling tabs, refreshes when you change the resource or the dates, and appears in the Edit Task Assignment Schedule popup as well. When no Resource Schedule covers the chosen range the panel is hidden entirely, which is itself the signal that the Work Schedule governs those dates. The panel only ever displays; it never writes anything.

On the Time Based Scheduling tab the panel sits directly beneath the Resource Work Schedule row, so you can compare the resource’s standard week against the override that actually applies before you commit any hours.

![Time Based Scheduling tab showing the Resource Work Schedule baseline above the Existing Resource Schedule for this period panel](https://klient.com/wp-content/uploads/2026/08/resource-planner-rs5-existing-rs-panel-timebased.png)

#### Working with a schedule over time

- **Check it took effect.** Open the Resource Planner, switch to the Availability view, and look at the weeks the range covers. Capacity should show the Resource Schedule’s hours, and the weeks either side should be unchanged. If a week still shows the Work Schedule figure, check the dates on the record and check field-level security — a user without read access to Resource Schedule silently sees Work Schedule numbers.
- **Change the hours.** Edit the record and save. Capacity, availability and utilization pick the change up immediately. Setting a day to zero makes it a non-working day, so taking Friday from 6 hours to 0 on a Monday-to-Friday 6-hour schedule takes that week from 30 hours to 24.
- **Change only part of a range — split it.** Order matters. First shorten the existing record by moving its End Date back, then create the second record starting the day after the first one now ends. Creating the second record first is rejected, because for a moment the two ranges would overlap.
- **End it.** Nothing to do — once the End Date passes, the Work Schedule governs again automatically. To finish early, edit the End Date; to extend, push the End Date out, so long as it does not run into another schedule.
- **Remove it.** Delete the record. Those dates revert to the Work Schedule immediately, and no rule blocks the delete.

#### Recalculation is manual

Creating, editing, splitting or deleting a Resource Schedule does not rebuild assignment schedules that have already been generated, and changing a Work Schedule does not regenerate Resource Schedules. Nothing runs automatically.

Capacity, availability and utilization percentages pick the change up immediately, because they are calculated on the fly. Project Assignment Schedules and Task Assignment Schedules keep their stored hours until they are rebuilt. To rebuild them, an administrator opens the Utilities page, runs **Recalculate Resource Schedule (Project & Task Assignment Schedules)**, selects the resource, enters a Start and End date (both required, Start on or before End) and clicks **Run now**. The job re-seeds Project Assignment Schedules and redistributes schedule-driven Task Assignment Schedules for that resource and range, in the background, one assignment at a time. Because past dates are only touched when asked, historical schedules are never rewritten unexpectedly.

Resource Utilization records are not in this job’s scope. They stay accurate through the existing Resource Utilization batch, whose capacity denominator resolves Resource Schedules — see [10.1 Resource Utilization Calculation](#feature-10-1).

![Utilities page showing the Recalculate Resource Schedule job with resource lookup, start date, end date and Run now button](https://klient.com/wp-content/uploads/2026/08/resource-planner-rs7-recalculate-resource-schedule.png)

#### Where effective hours apply

Resource Schedules are resolved centrally, so every part of Klient that reads a resource’s daily capacity honours them — this is wider than the Resource Planner.

| Area | What reads the Resource Schedule |
| --- | --- |
| Resource Planner (Global, Project, My) | Capacity, availability, utilization percentages and the color bands built on them, in Day, Week, Month and Quarter views — on resource rows, project rows and task rows alike. Inline cell edits and the week-total edit modal distribute against Resource Schedule hours. |
| Compare Resources | Available Hours for the compared period. |
| Resource Request Planner | Capacity and availability when matching resources to a request. |
| Task assignment scheduling | Hour distribution and the hours-to-percentage conversion, in every scheduling mode except Manual (Normal, Fixed Effort, Fixed Duration, % Actual Workday). Manual is unaffected because you enter the hours yourself. |
| Project Workspace and Gantt | Assignment scheduling and available-hours calculations. |
| Kanban / Project Board | The same scheduling engine, so the same hours. |
| Project clone and project import | Schedules generated for the new project follow the resource’s Resource Schedules. |
| Time Off | Each day of a Time Off request absorbs at most that day’s effective hours. |
| My Timesheets | Daily capacity, the utilization percentage, and the My Schedule section. |
| Missing timesheet reminders | The hours a week is expected to contain. |
| Resource Utilization | The capacity denominator behind stored Resource Utilization and Project Assignment Utilization records, and the dashboards built on them. |
| Time Off & Holiday warning on multi-day assignments | The working days it checks. |

#### Time Off, timesheets and utilization

- **Time Off.** When a request’s hours are spread across its days, each day absorbs at most that day’s effective hours — the Resource Schedule value where one applies, otherwise the Work Schedule value, less any holiday hours on that date. A day with zero effective hours takes none, and any hours remaining after the last day are added to the last day that received some. A three-day, 24-hour request over a 6-hour-a-day Resource Schedule therefore fills 6, 6 and 6, with the remaining 6 hours landing on the final day.
- **Missing timesheet reminders.** The hours a week is expected to contain are summed day by day from the Resource Schedule, falling back to the Work Schedule for any day it does not cover. Where there is no Resource Schedule, Klient uses the Project Resource’s Total Weekly Expected Hours when set, and otherwise the Work Schedule’s Total Hours. A resource on a 30-hour Resource Schedule week is flagged as incomplete below 30 hours, not below 40.
- **Utilization and Target Utilization.** Capacity denominators across availability and utilization resolve the Resource Schedule per day, so a reduced-hours period shows the higher utilization percentage it should. Target Utilization % remains a Work Schedule field — a Resource Schedule has none of its own — and that single percentage is applied to whatever hours govern each day. A 30-hour Resource Schedule week at 80% target gives 24 hours of target capacity. Holiday Schedule likewise stays entirely on the Work Schedule.

#### Project Assignments: two different things

- **The Project Assignment’s own day pattern** — the Mon–Sun values stored on the assignment record, filled in when the assignment is created. These are copied from the resource’s Work Schedule only. A Resource Schedule never rewrites them, so the assignment keeps a stable baseline you can see and edit.
- **The Project Assignment Schedules** — the weekly hour rows generated from that assignment, which the planner draws and which roll up into scheduled hours. These do follow Resource Schedules: for each date, hours are laid out from the Resource Schedule covering it, falling back to the assignment’s pattern only for dates no Resource Schedule covers.

In short: the assignment’s pattern shows the resource’s standard week; the generated schedules show what they will actually work.

#### My Schedule on My Timesheets

Where the Klient Timesheet Configuration setting **Enable Schedule On Timesheet** is switched on, My Timesheets shows a *My Schedule* section with a **Save Schedule** button. That section reads and writes Resource Schedule records — the same object Resource Managers use, not a separate per-week setting. It displays one row of seven days for the week on screen, each showing the hours actually governing that date. On save, each day’s value is written back to whichever record governs that date: a Resource Schedule covering the date has its weekday field updated in place, without its Start Date or End Date changing; dates no Resource Schedule covers get a new record spanning only those dates; and a week straddled by two Resource Schedules updates both.

#### A one-week edit can change other weeks

A weekday field exists once per record. If a Resource Schedule spans more than one week, editing that weekday from My Timesheets changes it for every week the record covers — including weeks the person never opened.

Example. A Resource Manager creates one Resource Schedule from Wednesday 12 August to Friday 21 August, Monday to Friday 8 hours; both weeks read 40 hours. The resource opens the week of 17–23 August, changes Wednesday to 4 hours and clicks Save Schedule:

| Date | Before | After |
| --- | --- | --- |
| Wed 12 Aug — a week they did not open | 8h | 4h |
| Wed 19 Aug — the week they edited | 8h | 4h |
| Week of 10 Aug, total | 40h | 36h |
| Week of 17 Aug, total | 40h | 36h |

The dates 22–23 August fall outside the manager’s range, so a second Resource Schedule is also created covering just those two days.

If your Resource Managers create Resource Schedules that span more than one week, either leave **Enable Schedule On Timesheet** switched off, or remove edit access to Resource Schedule from the people filling in timesheets. If you keep both, make it clear that My Schedule edits a dated range, not a single week.

#### Tips

- Ranges for the same resource may not overlap. The model is a single date-ranged override layer over one base Work Schedule, which is what keeps the effective hours for any date unambiguous and prevents double-counting.
- Overlapping Resource Schedules are not supported by design. To change an override for part of its range, split it into two adjacent, non-overlapping records.
- Resource Schedules are records you create; Klient never derives them from a Work Schedule change.
- A resource with no Resource Schedule behaves exactly as if the feature were not there, and nothing needs migrating on upgrade.
- Task Assignment distribution honours Resource Schedules in every scheduling mode except Manual. Distribute Evenly honours them when deciding which days count as workable, then splits the total equally across those days — see [5.5 Distribute Evenly](#feature-5-5).
- Users without field access to Resource Schedules fall back to the Work Schedule when the planner reads capacity, but cannot save a Resource Schedule at all. Two users can therefore see different capacity for the same resource.
- The mobile timesheet is not Resource Schedule aware and continues to read the Work Schedule, so it can show different capacity from the desktop for the same dates.
- Field definitions, the exact save-rule messages and the data model are in the [Resource Schedule object reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B6ZxKAK); setup, field-level security and troubleshooting are in the [Resource Planner Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008xvlKAA).

## 10. Resource Utilization

### 10.1 Resource Utilization Calculation

Calculates billable, non-billable, planned, and scheduled utilization metrics.

#### What it does

Computes comprehensive utilization metrics per resource including: Billable Hours, Non-Billable Hours, Billable Utilization %, Planned Hours, Scheduled Hours, Holiday Hours, Planned Availability, Schedule Availability, and Forecast Utilization.

#### Who it’s for

Resource Managers, PMOs, and Finance teams.

![Screenshot of Resource Utilization records displaying calculated metrics including billable hours, utilization percentage, and forecast values](https://klient.com/wp-content/uploads/2026/07/resource-planner-f16-resource-utilization-metrics.png)

### 10.2 Utilization Scheduler

Scheduled batch job that runs utilization calculations on a recurring basis.

#### What it does

A schedulable Apex job (ResourceUtilizationScheduler) that calculates and stores utilization metrics in Resource Utilization records. Runs on a configurable schedule.

#### Who it’s for

Administrators who need to ensure utilization data stays current.

#### Tips

- Must be scheduled by an admin via Setup → Apex Jobs
- A full-run version (ResourceUtilizationSchedulerFull) recalculates all historical data

### 10.3 Utilization Records

Stored utilization metrics in the Krow__Resource_Utilization__c object.

#### What it does

Stores calculated utilization values per resource per time period. These records are what the Utilization View on the Resource Planner reads from.

#### Who it’s for

Administrators and reporting teams.

## 11. Configuration and Administration

### 11.1 Klient Configuration Settings (Org-Wide)

Organization-wide settings that control Resource Planner behavior.

#### What it does

Custom settings on the Klient Configuration (Krow__Krow_Configuration__c) object that affect all users.

![Screenshot of the Klient Configuration custom settings page showing Resource Planner fields for batch size, colors, and feature toggles](https://klient.com/wp-content/uploads/2026/07/resource-planner-f17-klient-configuration-settings.png)

### 11.2 Klient User Configuration Settings (Per-User)

Per-user settings that control individual Resource Planner preferences.

#### What it does

Custom settings on the Klient User Configuration (Krow__Krow_User_Configuration__c) object that affect individual users.

### 11.3 Field Sets

Configurable field sets for tooltip content on the planner.

#### What it does

Controls which fields display in tooltips when hovering over assignment blocks on the grid.

#### How to Use It

1. Navigate to **Setup → Object Manager**
2. Find the relevant object (Project Assignment or Task Assignment)
3. Click **Field Sets**
4. Edit the tooltip field set to add or remove fields
5. Save — changes apply immediately on the planner

### 11.4 Permission Sets

Permission sets that control access to the Resource Planner.

#### What it does

All out-of-the-box Klient Permission Set Groups include Resource Planner access. No additional configuration is typically needed.

![Screenshot of a permission set configuration showing Visualforce Page and Apex Class access entries related to Resource Planner](https://klient.com/wp-content/uploads/2026/07/resource-planner-f18-permission-set-resource-planner-access.png)

#### Tips

- After upgrading Klient PSA, custom permission sets may need manual field-level security updates
- Critical FLS fields that may need adding: **Krow__Project_Resources__c.Krow__Placeholder__c** (Read) and **Krow__Time_Off__c.Krow__Project_Resource__c** (Read)

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Global Resource Planner | Planner Access and Modes | Organization-wide resource visibility |
| 1.2 | Project Resource Planner | Planner Access and Modes | Project-scoped staffing management |
| 1.3 | My Resource Planner | Planner Access and Modes | Personal schedule view |
| 1.4 | Resource Request Planner | Planner Access and Modes | Fill staffing requests |
| 1.5 | Draft Mode | Planner Access and Modes | Stage scheduling changes without saving them |
| 2.1 | Planned View | Views and Timeline | High-level PAS allocation |
| 2.2 | Scheduled View | Views and Timeline | Task-level TAS scheduling |
| 2.3 | Utilization View | Views and Timeline | Percentage utilization metrics |
| 2.4 | Availability View | Views and Timeline | Remaining capacity |
| 2.5 | Timeline Controls | Views and Timeline | Day/Week/Month/Quarter navigation |
| 3.1 | Multi-Criteria Filtering | Filtering and Search | Filter by resource/project attributes |
| 3.2 | Filter by Project Owner | Filtering and Search | Focus on specific PM’s projects |
| 3.3 | Filter by Project Type | Filtering and Search | Focus on project categories |
| 3.4 | Filter by Project Status | Filtering and Search | Focus on active/pipeline work |
| 3.5 | Visibility Toggles | Filtering and Search | Quick show/hide controls |
| 3.6 | Filter Labels Display | Filtering and Search | See active filter criteria |
| 3.7 | Skill Filter — Grouped Logic and Proficiency | Filtering and Search | Match skills by AND/OR and proficiency % |
| 4.1 | Create Project Assignment | Assignment Management | Staff a resource to a project |
| 4.2 | Edit Project Assignment | Assignment Management | Modify existing assignments |
| 4.3 | Delete Project Assignment | Assignment Management | Remove assignments |
| 4.4 | Re-assign PAS/TAS | Assignment Management | Transfer schedules between resources |
| 4.5 | Swap Resource | Assignment Management | Replace a resource on an assignment |
| 4.6 | Right-Click Context Menu | Assignment Management | Quick actions on assignments |
| 4.7 | Time-Based Scheduling — Planned (PAS) | Assignment Management | Hours per day/week/month/quarter on a project assignment |
| 5.1 | Create and Edit Task Assignments | Task Assignment and Scheduling | Task-level assignment management |
| 5.2 | Edit Task Assignment Schedule | Task Assignment and Scheduling | Direct grid editing and rescheduling |
| 5.3 | Drag and Drop PAS/TAS Groups | Task Assignment and Scheduling | Bulk schedule movement |
| 5.4 | Assignment Split | Task Assignment and Scheduling | Share work across resources |
| 5.5 | Distribute Evenly | Task Assignment and Scheduling | Auto-spread hours across dates |
| 5.6 | Time-Based Scheduling — Scheduled (TAS) | Task Assignment and Scheduling | Hours per day/week/month/quarter on a task assignment, with start/end times |
| 6.1 | Group By Options | Display and Visual | Resource/Project grouping |
| 6.2 | Group By Project Role | Display and Visual | Role-based capacity view |
| 6.3 | Sort By Role | Display and Visual | Role-based ordering |
| 6.4 | Color Coding | Display and Visual | Threshold color indicators |
| 6.5 | Status Colors | Display and Visual | Assignment status visual cues |
| 6.6 | Summary Row | Display and Visual | Aggregated capacity totals |
| 6.7 | Hours/Percentage Toggle | Display and Visual | Format switching |
| 6.8 | Display Actual Hours | Display and Visual | Plan vs. actual comparison |
| 6.9 | Fields Below Task Name | Display and Visual | Task details under each task name |
| 6.10 | Fields Below Resource Name | Display and Visual | Resource attributes under each resource name |
| 7.1 | Calendar Widget and Date Picker | Navigation and Controls | Date navigation |
| 7.2 | Full Screen | Navigation and Controls | Maximize grid space |
| 7.3 | Expand / Collapse All | Navigation and Controls | Group visibility control |
| 7.4 | Load More / Refresh | Navigation and Controls | Data loading and refresh |
| 7.5 | Export to PDF / PNG | Navigation and Controls | Offline sharing |
| 8.1 | Compare Resources | Resource Comparison | Side-by-side evaluation |
| 8.2 | Search Resources | Resource Comparison | Skill-based resource search |
| 8.3 | Available Resource Display | Resource Comparison | Capacity listing |
| 9.1 | Resource Work Schedules | Work Schedules and Time Off | Working hours definition |
| 9.2 | Holiday Schedules | Work Schedules and Time Off | Non-working day configuration |
| 9.3 | Time Off Display | Work Schedules and Time Off | PTO visibility |
| 9.4 | Exclude Time Off from Totals | Work Schedules and Time Off | Capacity totals without PTO |
| 9.5 | Resource Schedules | Work Schedules and Time Off | Date-ranged working-hour overrides |
| 10.1 | Resource Utilization Calculation | Resource Utilization | Metrics computation |
| 10.2 | Utilization Scheduler | Resource Utilization | Batch calculation job |
| 10.3 | Utilization Records | Resource Utilization | Stored metrics data |
| 11.1 | Klient Configuration Settings | Configuration and Administration | Org-wide settings |
| 11.2 | Klient User Configuration Settings | Configuration and Administration | Per-user preferences |
| 11.3 | Field Sets | Configuration and Administration | Tooltip customization |
| 11.4 | Permission Sets | Configuration and Administration | Access control |

**Total Features: 53**
