---
title: "Tailoring Klient, Part 2: Settings & Screens - eLearning"
type: "eLearning"
feature: "Tailoring Klient, Part 2: Settings & Screens"
category: "eLearning Courses"
published: "2026-12-01"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eezd0AA"
keywords: ""
---

# Tailoring Klient, Part 2: Settings & Screens - eLearning

> Admin course: control what each team sees and can change in Klient PSA with Klient User Configuration and field sets.

*eLearning · [Tailoring Klient, Part 2: Settings & Screens](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000eezd0AA)*

---

Klient PSA works out of the box, but every organization asks for small changes: contractors who should not see rates, a planner that some people may look at but not change, a timesheet column for a custom field. You make most of these changes with two tools: the **Klient User Configuration** custom setting and **field sets**. This is Part 2 of the Tailoring Klient series for administrators. Take it after *Admin Foundations - eLearning*. Part 1 (Time, Time Off & Expenses) covers approvals and the Klient Timesheet Configuration setting.

## In this course you'll learn

- How Klient settings work: organization default, then profile, then user, and why the most specific row wins in full
- How to open Klient User Configuration and add a row for a profile or a user
- Which settings control the Resource Planner views and read-only modes
- How to show or hide Task Side Panel tabs and choose the tab that opens first
- What users may edit: projects, new tasks, the project team, Swap Resource and deletes
- How to hide rates and cost on screen, and what really protects them
- How Klient shares time off, expenses and tasks with a manager
- What field sets are, which Klient screens use them, how to edit one, and why some need a manual update after an upgrade
- A worked example: one organization default, a stricter profile for contractors and one user override

Most lessons end with a link to the article that goes deeper. The **Additional Resources** screen at the end collects them all.

## How Klient Settings Work

Before you change anything, it helps to know which tool does which job. Three things shape what a user sees in Klient:

- 🔑 **Permissions** (permission set groups, field-level security, sharing) decide which records and fields a user can reach at all. *Admin Foundations* covers them.
- ⚙️ **Custom settings** decide how Klient's screens behave for a person: which planner views they get, which tabs show, whether they can edit. This course covers **Klient User Configuration**. Part 1 covers **Klient Timesheet Configuration**.
- 📋 **Field sets** decide which fields a Klient screen shows: the columns of My Timesheets, the Details tab of a task, a planner tooltip.

### Three levels, the most specific wins

Klient User Configuration is a *hierarchy* custom setting. It can hold rows at three levels, and Klient reads them in this order:

- 👤 **User row**: if the user has their own row, Klient uses it.
- 👥 **Profile row**: if not, Klient uses the row for the user's profile.
- 🏢 **Organization default**: if neither exists, Klient uses the organization default.

**The row wins in full.** A user or profile row replaces the organization default for *every* field, not only the boxes you meant to change. So when you change the organization default later, people who have their own row, or whose profile has a row, do not get the change.

There is no team, department or practice level. If a group of people needs different behaviour, give them a profile row, or a row each.

💡 Klient Timesheet Configuration (Part 1) works the same way: organization, profile or user, the most specific wins.

📌 Go deeper: [Why do two users see different hours or percentages on the Resource Planner?](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-planner-different-numbers-per-user)

*A real use case: an admin turns on a planner setting in the organization default and half the PMs report no change. They all share a profile that has its own row. The admin makes the same change in that profile row, and everyone sees it.*

## Open Klient User Configuration

Now that you know how the levels stack, here is where they live. You need access to Setup.

- Click the gear icon, then **Setup**.
- In Quick Find, type **Custom Settings** and open it.
- Click **Manage** next to **Klient User Configuration**.

![Setup Custom Settings Manage page for Klient User Configuration: the Default Organization Level Value section with Edit and Delete and every box of the organization default, and below it the New button and the list of rows with a Customer Community Profile row and a user row for Jenny Red in the Setup Owner column](https://klient.com/wp-content/uploads/2026/11/tailoring-klient-settings-screens-s2-manage-page.png)

The organization default is at the top of the Manage page. Profile and user rows are listed below it, with the profile or user in the Setup Owner column. Click any image in this course to enlarge it.

### Change everyone, or a group, or one person

- 🏢 **Everyone**: click **Edit** on the organization default, change the boxes, click **Save**.
- 👥 **A group**: click **New**, choose the **profile** the row is for, set the boxes, click **Save**.
- 👤 **One person**: click **New**, choose the **user**, set the boxes, click **Save**.

A new row does not copy your organization default. Because the row wins in full, go through every box on it, not only the one you came to change.

### What Klient sets for you at install

When Klient is installed in an org that has no organization default yet, it creates one with several boxes already ticked, among them **Disable Rates Display**, **Disable Cost Rate Display**, **Disable Spend Tab in Side Task Panel**, **Disable Planner Planned View**, **Share Task With Manager**, **Share Time-Off with Manager**, **Share Expense with Project Manager** and **Warn on Over-Scheduling**. Read your organization default before you change anything: it may already do what you want.

💡 Ignore the fields labelled **Deprecated**. Klient no longer reads them.

📌 Go deeper: [How do I control which tabs appear in the Task Side Panel?](https://krowsoftware.my.site.com/featurehub/article?urlName=task-side-panel-tab-visibility)

*A real use case: before the first workshop, the admin opens the Manage page, notes what the organization default already does, and writes down which profiles will need their own row. That list becomes the plan for the rest of this course.*

## Resource Planner: Views and Read-Only Modes

With the Manage page open, start with the screen people argue about most: the Resource Planner. These Klient User Configuration settings change what a user can see and do there.

![Resource Planner with the Settings panel open from the gear icon: the Planner View drop-down set to Planned, where the user chooses between the Planned, Scheduled, Availability and Utilization views, above the # of Column, Group By and Sort settings](https://klient.com/wp-content/uploads/2026/11/tailoring-klient-settings-screens-s3-planner-view-setting.png)

### Which views they get

- **Disable Planner Planned View**, **Disable Planner Scheduled View**, **Disable Planner Availability View**, **Disable Planner Utilization View**: each one hides that option from the **Planner View** drop-down in the planner's Settings (gear) panel. Use them to keep a screen simple for people who only need one view.

### Whether they can change anything

- 🔒 **Enable Read Only Mode Resource Planner**: assignments and schedules cannot be edited from the Resource Planner. Drag and drop is off too.
- 🔒 The **Klient User Read Only** permission set group also forces read-only mode. Use the setting when the person may edit elsewhere, the permission set group when they should be read-only everywhere.

### Whose work they see

- **Default Planners to User**: the user sees only their own assignments in the Resource Planner. Users in the Klient Admin permission set group still see every resource.
- **Display Assigned Resources on Planners**: only resources with at least one Project Assignment in the dates on screen are shown.
- **Display Billable Tasks Only On Planners**: the Scheduled view leaves out hours on tasks that are not Billable. It is the usual reason two people see different totals for the same resource.
- **Show Archived Projects on Planner**: archived projects appear too (not Canceled ones). It can slow the planner in large orgs.
- **Include PTO in Utilization**: approved time off counts in the Utilization view's total.
- **Warn on Over-Scheduling**: a warning appears when scheduling a task would overbook the resource against their work schedule.

Settings are not the only filter. The planner shows only assignments on projects the user can see. Klient Projects are private by default, so a project manager does not see a resource's hours on projects that are not shared with them, and the resource can look free when they are not. To show everything, give that person View All on Klient Project through a permission set, or add a sharing rule.

📌 Go deeper: [Resource Planner Overview](https://krowsoftware.my.site.com/featurehub/article?urlName=Resource-Planner-Overview) and [Why can't a project manager see a resource's hours on other projects?](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-planner-pm-cannot-see-hours-other-projects)

*A real use case: in the resourcing meeting, team leads must see the whole planner but only the resource manager may move hours. The admin gives the team leads' profile a row with Enable Read Only Mode Resource Planner ticked. Consultants, who only need their own schedule, get Default Planners to User.*

## Task Side Panel: Tabs and the Tab That Opens First

From the planner to the task: the Task Side Panel opens when someone clicks a task in the Project Workspace, the Kanban or the Resource Planner. Each tab can be hidden for a profile or a user.

![Task Side Panel opened from the Project Workspace on the task Business Process Review, showing the tab bar Details, Predecessor, Schedule, Repeat, Notes, Chatter, Checklist, Spend, Time and Project Agent above the task name and its first fields](https://klient.com/wp-content/uploads/2026/11/tailoring-klient-settings-screens-s4-task-side-panel-tabs.png)

### Hide a tab

Each tab has its own box in Klient User Configuration. When the box is ticked, the tab is hidden:

- **Disable Detail Tab in Side Task Panel**
- **Disable Predecessor Tab in Side Task Pan** (the label is cut short in Setup)
- **Disable Schedule Tab in Side Task Panel**
- **Disable Repeat Tab in Side Task Panel**
- **Disable Notes Tab in Side Task Panel**
- **Disable Chatter Tab in Side Task Panel**
- **Disable Checklist Tab in Side Task Panel**
- **Disable Spend Tab in Side Task Panel**
- **Disable Time Tab in Side Task Panel**
- **Disable Project Agent Tab**
- **Disable SubTask Tab in Side Task Panel**
- **Disable Files Tab in Side Task Panel**

Some tabs only exist on some screens: Predecessor shows in the Workspace, Files and Subtasks on the Kanban. If a tab is missing on one screen only, that is usually why.

### Choose the tab that opens first

- **Default Side Task Panel to Time Tab**: the panel opens on Time. Good for people who mostly log hours.
- **Default Side Task Panel to Schedule Tab**: the panel opens on Schedule. Good for resource managers.
- If both are ticked, Time wins. If neither is ticked, the panel opens on Details.

📌 Go deeper: [Task Side Panel - Admin Guide](https://krowsoftware.my.site.com/featurehub/article?urlName=task-side-panel-admin-guide)

*A real use case: consultants open tasks to log time, nothing else. The admin gives their profile a row that opens the panel on Time and hides Spend and Repeat. The panel now opens where they work, with fewer tabs to skip past.*

## What Users May Edit

Hiding a tab changes what people see. The next settings change what they can do: edit the project, add tasks, change the team, delete.

![Project Workspace of the Smile Salesforce Sales Cloud Implementation project with the + icon in the grid header and on each row, and the Create a new task line at the bottom of the grid, which Display Assigned Tasks Only hides](https://klient.com/wp-content/uploads/2026/11/tailoring-klient-settings-screens-s5-workspace-new-task-scaled.png)

- **Disable Project Edit**: hid the project's Edit control on Klient's older project pages and the old Kanban page, which are retired. No current screen reads it, so it has no visible effect today.
- **Disable New Task Creation**: no new tasks from the Kanban and the Task Planner. The field's help text still names My Work and the project detail page, which is retired.
- **Display Assigned Tasks Only**: in the Workspace, the user sees only tasks they own or are assigned to, and the + icon and the **Create a new task** line are hidden. They can still edit the tasks they see. A setting with the same name exists in Klient Timesheet Configuration and controls My Timesheets instead (Part 1).
- **Disable Project Resource Edits**: the user cannot change the project's team from the Resource Planner, and when they assign a task they can pick only resources already on the project.
- **Disable Swap Resource**: the Swap Resource tab is hidden when they edit a project assignment in the Resource Planner.
- **Enable Read Only Mode Gantt**: the Project Workspace is read-only for the user. Good for stakeholders and executives who read plans but should not change them.
- **Project Admin**: the one box that *adds* rights. The user can delete projects and tasks they do not own. Without it, only the task owner or the project owner can delete a task, and only the project owner can delete a project.

💡 Project Admin does not get past two rules: a task that is invoiced, or that has time logged on it or on its subtasks, cannot be deleted by anyone.

📌 Go deeper: [Who can delete a task](https://krowsoftware.my.site.com/featurehub/article?urlName=Who-can-delete-a-task)

*A real use case: the PMO wants one PMO analyst to clean up abandoned draft projects created by others. The admin gives only that analyst a user row with Project Admin ticked, copied from her profile row so nothing else changes for her.*

## Hiding Rates and Cost

Rates are the most common "who can see what" request. Klient has display settings for them, and it is important to know where they stop.

- **Disable Rates Display**: hides both the Bill Rate and the Cost Rate on Compare Resources. The project pages that used to show rate columns are retired.
- **Disable Cost Rate Display**: hides only the cost columns (cost rate and cost amount) on the Timesheet Approval tab. The Bill Rate stays.
- **Disable Spend Tab in Side Task Panel**: hides the task's Spend tab, where its costs and amounts show.

### Display settings tidy a screen, they do not protect data

These settings, like removing a field from a field set, only take the value off that screen. The value is still calculated, and anyone with access to the field can still see it on the record or in a report. To keep financial data from someone:

- 🔑 Assign the **Klient User No Currency** permission set group. Its users cannot see currency fields anywhere in Klient. Klient recommends it for people who should not see rates or margins.
- 🔑 Or remove read access to the fields with **field-level security**. The Project Analytics component, for example, has no switch of its own: it drops a metric when the user cannot read its field.

📌 Go deeper: [How do I show only the resource cost on tasks, and not the bill amount?](https://krowsoftware.my.site.com/featurehub/article?urlName=tasks-show-cost-hide-bill-amount) and [Klient Permission Set Groups](https://krowsoftware.my.site.com/featurehub/article?urlName=Klient-Permission-Set-Groups)

*A real use case: subcontractors log time on client projects but must never see bill rates. The admin assigns them Klient User No Currency, which protects the data everywhere, and adds Disable Rates Display to their profile row so the screens have no empty columns.*

## Sharing Time Off, Expenses and Tasks with the Manager

Rates are about hiding. The last group of settings is about showing: time off, expenses and tasks are private by default, and these boxes share them with the right manager. Approvals themselves are in Part 1.

![Klient User Configuration edit form showing the four sharing boxes ticked: Share Expense with Manager, Share Expense with Project Manager, Share Task With Manager and Share Time-Off with Manager](https://klient.com/wp-content/uploads/2026/11/tailoring-klient-settings-screens-s7-sharing-boxes.png)

"Manager" means the **Manager** field on the Salesforce user record. Fill it in for everyone, or there is no one to share with.

- **Share Time-Off with Manager**: the employee's manager gets access when the time off is **Submitted**. It does not reach time off submitted before you ticked the box, and a new manager does not get the old requests. Inactive and portal managers are skipped.
- **Share Expense with Manager**: the manager of the expense's project resource gets edit access to the expense.
- **Share Expense with Project Manager**: the project owner gets edit access to the expense.
- **Share Task With Manager**: the task owner's manager gets access to the task. This one follows changes: change the owner, or the owner's manager, and access moves to the new manager.

💡 Klient reads these boxes for the person who saves the record, usually the employee. If contractors have a profile row, tick the sharing boxes there too, or their requests will not be shared.

📌 Go deeper: [Record Sharing and Visibility](https://krowsoftware.my.site.com/featurehub/article?urlName=Record-Sharing-and-Visibility)

*A real use case: a line manager approves time off but says he cannot open his team's requests. The admin finds Share Time-Off with Manager unticked in the profile row the team uses, ticks it, and asks the team to submit new requests; the requests already submitted are shared by hand.*

## What Field Sets Are and Where Klient Uses Them

So far you have changed how screens behave. Field sets change what is on them. A field set is a named list of fields on an object. A Klient screen reads the list and shows those fields, so you add or remove a field without any code.

For grids, the field set lists the columns that are *available*. Each user then chooses which of them to show, for example by right-clicking a column header in the Workspace. Open each screen below to see which field set drives it.

![Setup Object Manager Field Sets list for Klient Task with 18 field sets, among them Grid Columns, Project Status Report - Task Columns, Subtask Details, Task Detail and Task Financials, each with its API name and description](https://klient.com/wp-content/uploads/2026/11/tailoring-klient-settings-screens-s8-klient-task-field-sets-scaled.png)

#### My Timesheets columns: Timesheet Detail Fieldset

- **Object:** Timesheet Detail
- **Shows:** custom fields as extra columns between Task and the day columns. Project Role and Billable, which sit there too, are built-in columns, not field-set columns. The same field set also adds those fields to the add and edit form on the Task Side Panel's Time tab.
- **Who uses it:** an admin who needs, say, a work-location or ticket-number field on every entry.

#### Task Side Panel Details tab: Task Detail

![Task Side Panel Details tab for the task Business Process Review, showing the fields from the Task Detail field set: Status, % Complete, Estimated Hours, Hours Logged, Task Rate, Description, Priority, Billable, Milestone? and Milestone Payment](https://klient.com/wp-content/uploads/2026/11/tailoring-klient-settings-screens-s10-details-tab.png)

- **Object:** Klient Task
- **Shows:** the fields on the Details tab, which users can view and edit there. Two neighbours work the same way: **Task Financials** drives the Spend tab and **Subtask Details** the Subtasks tab.
- **Who uses it:** an admin adding a custom field PMs fill in on every task, or adding a field a validation rule requires so users can save.

#### Project Workspace grid: Grid Columns

![Project Workspace grid with the right-click menu open on the Projects & Tasks Name column header: Hide and Wrap, the ticked visible columns, and the Other Task Columns submenu listing more task fields such as Estimated Hours, Scheduled Hours, Billable, Task Type and Sprint](https://klient.com/wp-content/uploads/2026/11/tailoring-klient-settings-screens-s11-workspace-column-menu.png)

- **Object:** Klient Task. In Setup the label is **Grid Columns**; its API name is **Gantt_New_Task_Fields**, so search by label.
- **Shows:** the columns users can add to the Workspace grid. Each user picks the visible ones and can save them in a preset.
- **Who uses it:** PMs who want a custom task field as a column.

#### Global Workspace: GWorkspace Project Columns

![Global Workspace with the right-click menu open on the Billable column header and its Other Project Columns submenu listing project fields such as Account, Project Health Indicator, Billing Type, Rate Card, Expected Revenue and Margin](https://klient.com/wp-content/uploads/2026/11/tailoring-klient-settings-screens-s12-global-workspace-column-menu.png)

- **Object:** Klient Project
- **Shows:** the project columns users can add when they right-click a column header in the Global Workspace. Task rows there use Grid Columns.
- **Who uses it:** PMO and business-unit heads looking across the portfolio.

#### Resource Planner tooltips: Resource Planner PA Tooltip Fields

![Resource Planner with Ethan Sage expanded and the information icon clicked on his Lumen Health AI - Ophthalmology assignment, showing the tooltip with Role, Project Status, Project Hours, Total Schedule Hours, Account and Project Name](https://klient.com/wp-content/uploads/2026/11/tailoring-klient-settings-screens-s13-planner-tooltip.png)

- **Object:** Project Assignment. Its twin, **Resource Planner TA Tooltip Fields** on Task Assignment, drives the tooltip of task assignment rows.
- **Shows:** the fields in the tooltip when a user clicks the information icon on an assignment row. Empty fields are left out of the tooltip.
- **Who uses it:** resource managers who want the account or project status without opening the project.

#### Project Status Report: Project Status Report - Task Columns

![Project Status Report of the Smile Salesforce Sales Cloud Implementation project with This Week's Tasks open, listing three tasks with their Status, Priority, Due Date and % Complete](https://klient.com/wp-content/uploads/2026/11/tailoring-klient-settings-screens-s14-status-report-this-week.png)

- **Object:** Klient Task
- **Shows:** the fields on the task cards in the status report, in sections such as This Week's Tasks and Next Week's Tasks.
- **Who uses it:** PMs who send the report to customers and want, say, a customer-facing status field in it.

💡 Removing a field from a field set takes it off that screen only. It is not a security control (see the Hiding Rates and Cost lesson).

📌 Go deeper: [Which fields appear on the Details tab of the Task Side Panel?](https://krowsoftware.my.site.com/featurehub/article?urlName=task-side-panel-details-tab-fields), [How do I control which columns appear in the Project Workspace grid?](https://krowsoftware.my.site.com/featurehub/article?urlName=project-workspace-column-configuration) and [How do I customize which columns appear in the Global Workspace grid?](https://krowsoftware.my.site.com/featurehub/article?urlName=global-workspace-customize-columns)

*A real use case: finance adds a custom Cost Centre field to time entries. The admin adds it to the Timesheet Detail Fieldset, and the next morning consultants see a Cost Centre column on My Timesheets and in the Time tab, with no code and no page change.*

## Edit a Field Set

Now that you know which field set drives which screen, here is how to change one. You need a **System Administrator** profile. Have three things ready: the object, the field set, and the fields to add.

![Field set editor for Klient Task Task Detail in Setup: the Save button, the palette of Klient Task fields at the top and the In the Field Set list below it starting with Status, % Complete, Estimated Hours and Hours Logged](https://klient.com/wp-content/uploads/2026/11/tailoring-klient-settings-screens-s15-task-detail-field-set-editor.png)

### Open the field set

- Click the gear icon, then **Setup**.
- Open the **Object Manager** tab, search for the object (for example **Klient Task**) and click it.
- In the left sidebar, click **Field Sets**, then the field set.

💡 Open the object from the Object Manager list, not from a typed or bookmarked link: the field set editor opens when the address carries the object's ID, and shows "Unable to Access Page" when it carries the API name (Krow__Task__c).

### Change it

- Find the field in the top section (fields are in alphabetical order) and drag it into **In the Field Set**.
- Drag fields within In the Field Set to change their order.
- Click the Remove icon on a field to take it out.
- Click **Save**.

Two habits for tooltips: keep the planner tooltip field sets short, about five to eight fields (role, hours, dates, status). And fields from a related record (shown as Project > ... in the field set) currently appear after the assignment's own fields, whatever their position. To place one exactly, use a formula field on the assignment.

💡 A field set is metadata, so you can move it from a sandbox to production with a change set. Custom setting rows are data and do not travel that way: set them again in production.

⚙️ Go deeper: [Edit a Klient Object Field Set](https://krowsoftware.my.site.com/featurehub/article?urlName=Edit-a-Klient-Object-Field-Set)

*A real use case: after go-live the PMs ask for Sprint on the status report. The admin opens Klient Task, then Project Status Report - Task Columns, drags Sprint in after Status, saves, and the next report shows the field.*

## After an Upgrade: Field Sets That Need a Manual Update

You have now edited a field set. That is exactly why upgrades need a look: once your org has its own version of a field set, a new Klient release does not always place its new fields in it for you.

Klient's release notes flag this in an **🚨 Upgrade Considerations 🚨** block. Two examples:

- **51.11** added Percent Hours Spent and Billable Hours Logged from Subtasks to **Grid Columns** and **Task Detail**. If your org had customized either field set, the note asks you to check both fields are there and add them by hand if not.
- **51.3** added new Kanban sort options. Existing customers had to drag them into **Kanban Sorting Fields** themselves.

### A routine for every upgrade

- Read the release notes for every version between yours and the new one, and list each Upgrade Considerations block that names a field set.
- Open each of those field sets and check the new fields are in **In the Field Set**, not only in the palette.
- Add the missing ones and save. For grids, remember users still choose their own visible columns.

📌 Go deeper: [Project Workspace - Missing Task Grid Columns Fix - Release Notes - 51.11](https://krowsoftware.my.site.com/featurehub/article?urlName=project-workspace-missing-task-grid-columns-release-notes-51-11)

*A real use case: after an upgrade, PMs read that a new column exists but cannot find it under Other Task Columns. The admin checks Grid Columns, finds the field still in the palette, drags it in, and the column is there for everyone to pick.*

## Choose the Right Tool

You now have three tools: permissions, Klient User Configuration and field sets. Before the worked example, practise picking one. Read each request, decide, then open it.

#### "Contractors must never see bill rates, not even in reports."

A **permission**: Klient User No Currency, or field-level security on the rate fields. A display setting alone leaves the rate in reports.

#### "Team leads may look at the planner but not move hours."

**Klient User Configuration**: Enable Read Only Mode Resource Planner in their profile row.

#### "We need our custom Ticket Number field on every time entry."

A **field set**: add it to the Timesheet Detail Fieldset.

#### "Consultants should land on the Time tab when they open a task."

**Klient User Configuration**: Default Side Task Panel to Time Tab.

#### "A PM must see everything a resource is booked on, across all projects."

A **permission**: View All on Klient Project, or a sharing rule. No setting shows projects the user cannot access.

#### "Show the project status in the planner tooltip."

A **field set**: Resource Planner PA Tooltip Fields on Project Assignment.

## Use Case: One Default, a Contractor Profile, One Override

Time to put it together. Here is one organization's set-up from start to finish, the way you would build it.

### 🏢 1. The organization default: employees

Most people are employees who plan, log time and work in projects. The admin keeps the install values and checks the sharing boxes: Share Time-Off with Manager, Share Expense with Manager, Share Expense with Project Manager and Share Task With Manager are all ticked. Every employee's manager sees what they need to approve.

### 👥 2. A stricter row for the Contractor profile

Contractors log time on assigned work and see their own schedule. The admin clicks **New**, picks the Contractor profile, and goes through every box:

- Rates and cost: **Disable Rates Display**, **Disable Cost Rate Display**, **Disable Spend Tab in Side Task Panel**
- Planner: **Default Planners to User**, **Enable Read Only Mode Resource Planner**
- Editing: **Disable Project Edit**, **Disable New Task Creation**, **Display Assigned Tasks Only**, **Disable Swap Resource**
- Side panel: **Default Side Task Panel to Time Tab**
- Sharing, copied from the default because this row replaces it: **Share Time-Off with Manager**, **Share Expense with Manager**, **Share Expense with Project Manager**, **Share Task With Manager**

Because the display boxes only tidy screens, contractors are also assigned the **Klient User No Currency** permission set group.

### 👤 3. One override: Jenny Red

Jenny Red is a contractor who leads the design team and plans her team's hours. She needs the planner editable, and nothing else different. The admin clicks **New**, picks Jenny's user, copies every box from the Contractor row, and unticks only **Default Planners to User** and **Enable Read Only Mode Resource Planner**.

### What each person gets

- 🏢 An employee: the organization default.
- 👥 Any other contractor: the Contractor row, in full.
- 👤 Jenny: her own row, in full. A later change to the Contractor row will not reach her, so note her override where your team keeps its configuration log.

*A real use case: six months later, the admin decides contractors may see the Spend tab. She unticks it in the Contractor row, then opens Jenny's row and makes the same change, because Jenny's row would otherwise keep the old value.*

## Best Practices

The orgs whose settings stay easy to live with have a few habits in common. None of them needs more than a few minutes; skipping them costs an afternoon of "why does she see it and he doesn't".

#### Start from personas, then permissions, then settings

List your personas (consultant, PM, resource manager, contractor, executive) and map each one to a Klient permission set group first: Klient Admin, Klient User, Klient User No Currency, Klient User Read Only, Klient Customer. Then decide which personas need their own Klient User Configuration row. During implementation, champions can work with admin access; set the final groups and rows once people know how the solution works.

#### Put the common case in the organization default

Make the organization default fit most people. Use a profile row for a group that needs different behaviour, and user rows only for real exceptions. Every extra row is one more place a later change has to reach.

#### Set every box when you add a row

A profile or user row replaces the organization default for every field. Go through the whole row, and copy the sharing boxes in particular, or people lose sharing you never meant to change.

#### Protect data with permissions, tidy screens with settings

Display settings and field sets take a value off a screen; the value stays in records and reports. When something must stay hidden, use Klient User No Currency or field-level security, then use the display settings so the screens look clean.

#### Keep a configuration log

Write down each profile and user row, what it changes and why. When you change a profile row, the log tells you which user rows need the same change.

#### Check field sets at every upgrade

Read the Upgrade Considerations of each release note and add the new fields to any field set your org has customized. Keep planner tooltips to about five to eight fields.

#### Set it in production too

Custom setting rows are data. A change you tested in the sandbox is not in production until you make it there. Field sets can travel in a change set.

#### Test as each profile

Before go-live, sign in as a user of each profile (or ask one) and open the Workspace, the Kanban and the Resource Planner. Check the tabs, the views and the columns each persona should get.

## FAQ

#### I changed the organization default, but some users still see the old behaviour. Why?

They have their own row, or their profile has one. A user or profile row replaces the organization default for every field. Open Setup > Custom Settings > Klient User Configuration > Manage, find the rows for those users or their profile, and make the same change there.

#### One user can't drag and drop schedules on the Resource Planner, but colleagues can. What should I check?

First check that the user has no row of their own (or profile row) with **Enable Read Only Mode Resource Planner** ticked, and is not in the Klient User Read Only permission set group. Dragging is also off in the Utilization and Availability views and at the hour scale. If none of that applies, try another browser or a private window with extensions off.

#### Two of us see different hours for the same resource in the Resource Planner. Which one is right?

Usually one of you has **Display Billable Tasks Only On Planners** ticked, so the Scheduled view leaves out non-billable tasks. The other common cause is sharing: the planner shows only projects shared with you. Compare both users' rows on the Manage page.

#### I added a field to Grid Columns, but I don't see it in the Workspace.

The field set makes the column available; each user still adds it. Right-click a column header, open **Other Task Columns** and tick it. One exception: **Include Weekends** never appears, because the Workspace uses **Calendar Type** (Full Week or Workweek) instead.

#### I turned on Share Time-Off with Manager, but managers still can't see last month's requests.

Sharing happens when a request is moved to Submitted. Requests submitted or approved before you ticked the box are not shared, and a new manager does not get the old requests. Share those by hand, or have them resubmitted.

#### I get "You do not have permission to delete this task." Who can delete it?

The task owner, the project owner, or a user with **Project Admin** ticked in Klient User Configuration. If you are one of them and it still fails, the task is invoiced or has time logged on it or its subtasks, and no one can delete it.

#### Can I give a setting to one team or department only?

Not by team. Klient settings exist at organization, profile and user level. Give the team its own profile row, or each person a user row.

#### Our automation deletes projects and fails as the Automated Process user. How do I give it Project Admin?

The Automated Process user cannot be picked in the Setup screen. Find its Id (*SELECT Id, Name FROM User WHERE Name = 'Automated Process'*), then insert a Klient User Configuration row with that Id as SetupOwnerId and Project Admin ticked, for example from the Developer Console. The row then shows on the Manage page. You only need it when the automation deletes projects or tasks.

#### I removed Bill Amount from the Task Detail field set, but people still see it in reports.

A field set only controls that screen. To hide the field from some people everywhere, remove their read access with field-level security, or use Klient User No Currency.

## Additional Resources

Questions about your own set-up? Ask your organization's Klient administrator, or KLARA on the [Feature Hub Support page](https://krowsoftware.my.site.com/featurehub/support).

🎓 eLearning📌 Knowledge article⚙️ Admin only

- 🎓 [Admin Foundations - eLearning](https://krowsoftware.my.site.com/featurehub/article?urlName=admin-foundations-elearning)
- ⚙️ [Edit a Klient Object Field Set](https://krowsoftware.my.site.com/featurehub/article?urlName=Edit-a-Klient-Object-Field-Set)
- 📌 [How do I control which tabs appear in the Task Side Panel?](https://krowsoftware.my.site.com/featurehub/article?urlName=task-side-panel-tab-visibility)
- 📌 [Task Side Panel - Admin Guide](https://krowsoftware.my.site.com/featurehub/article?urlName=task-side-panel-admin-guide)
- 📌 [Which fields appear on the Details tab of the Task Side Panel?](https://krowsoftware.my.site.com/featurehub/article?urlName=task-side-panel-details-tab-fields)
- 📌 [Resource Planner Overview](https://krowsoftware.my.site.com/featurehub/article?urlName=Resource-Planner-Overview)
- 📌 [Resource Planner - Admin Guide](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-planner-admin-guide)
- 📌 [Why can't a project manager see a resource's hours on other projects in the Resource Planner?](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-planner-pm-cannot-see-hours-other-projects)
- 📌 [Why do two users see different hours or percentages on the Resource Planner?](https://krowsoftware.my.site.com/featurehub/article?urlName=resource-planner-different-numbers-per-user)
- 📌 [What is the custom setting 'Include PTO in Utilization'?](https://krowsoftware.my.site.com/featurehub/article?urlName=What-is-the-custom-setting-Include)
- 📌 [Who can delete a task](https://krowsoftware.my.site.com/featurehub/article?urlName=Who-can-delete-a-task)
- 📌 [How do I show only the resource cost on tasks, and not the bill amount?](https://krowsoftware.my.site.com/featurehub/article?urlName=tasks-show-cost-hide-bill-amount)
- 📌 [Klient Permission Set Groups](https://krowsoftware.my.site.com/featurehub/article?urlName=Klient-Permission-Set-Groups)
- 📌 [Record Sharing and Visibility](https://krowsoftware.my.site.com/featurehub/article?urlName=Record-Sharing-and-Visibility)
- 📌 [How do I control which columns appear in the Project Workspace grid?](https://krowsoftware.my.site.com/featurehub/article?urlName=project-workspace-column-configuration)
- 📌 [How do I customize which columns appear in the Global Workspace grid?](https://krowsoftware.my.site.com/featurehub/article?urlName=global-workspace-customize-columns)
- 📌 [Can I rearrange the columns in My Timesheets?](https://krowsoftware.my.site.com/featurehub/article?urlName=rearrange-columns-my-timesheets)
- 📌 [Why does My Timesheets look different on my account compared to other users?](https://krowsoftware.my.site.com/featurehub/article?urlName=Why-does-My-Timesheets-looks-different-on-my-account-compared-to-other-users)
- 📌 [Project Workspace - Missing Task Grid Columns Fix - Release Notes - 51.11](https://krowsoftware.my.site.com/featurehub/article?urlName=project-workspace-missing-task-grid-columns-release-notes-51-11)
- ⚙️ [How do I configure custom settings for the Automated Process User?](https://krowsoftware.my.site.com/featurehub/article?urlName=How-do-I-configure-custom-settings-for-the-Automated-Process-User)

The organization default has Enable Read Only Mode Resource Planner unticked. The Contractor profile has a row with it ticked. Jenny, a contractor, has her own user row with it unticked. What does Jenny get?

- A read-only planner, because the profile row is stricter
- An editable planner, because her own row is used, in full
- A mix: Klient combines the boxes from all three rows
- The organization default, because it always applies

Klient looks for the user's row first, then the profile row, then the organization default, and uses the first row it finds for every field. Jenny's own row wins.

When you change a box in the organization default, users who have their own Klient User Configuration row get the change too.

- True
- False

A user or profile row replaces the organization default for every field. Make the same change in their rows.

Team leads must see the whole Resource Planner in the weekly meeting but never move hours. They edit tasks elsewhere. What fits best?

- Disable Planner Scheduled View in their profile row
- Enable Read Only Mode Resource Planner in their profile row
- Default Planners to User in their profile row
- Remove the planner fields from the PA Tooltip field set

Read-only mode keeps the planner visible and stops edits there. The Klient User Read Only group would also do it, but makes them read-only everywhere. Default Planners to User would hide other people's work.

A project manager sees a resource at 75% free in the Resource Planner, but the resource is fully booked on a project the PM is not on. Why?

- Warn on Over-Scheduling is unticked
- The planner shows only assignments on projects shared with the PM
- Include PTO in Utilization is ticked
- The resource has no work schedule

Klient Projects are private by default. Give the PM View All on Klient Project or add a sharing rule to show every booking.

Contractors must not see rates. Which statements are true? Select all that apply.

- Disable Rates Display hides both the Bill Rate and Cost Rate on Compare Resources
- Disable Cost Rate Display hides only the Cost Rate
- Once Disable Rates Display is ticked, rates are hidden in reports too
- Klient User No Currency stops its users from seeing currency fields anywhere in Klient

Display settings only take rates off those screens. To protect the data, use Klient User No Currency or field-level security.

You tick Share Time-Off with Manager today. A manager still can't open a request his employee submitted last week. Why?

- The manager needs the Klient Admin permission set group
- Sharing happens when a request is submitted, so earlier requests are not shared
- The setting only works for expenses
- The request must be approved first

The setting shares time off at the moment it is Submitted. It does not reach requests submitted before it was ticked.

Match each field set to the screen it controls.

- Timesheet Detail FieldsetExtra columns on My Timesheets
- Task DetailThe Details tab of the Task Side Panel
- Grid ColumnsThe columns available in the Project Workspace grid
- GWorkspace Project ColumnsThe project columns available in the Global Workspace
- Resource Planner PA Tooltip FieldsThe tooltip of a project assignment row in the Resource Planner
- Project Status Report - Task ColumnsThe task cards of the Project Status Report

Each Klient screen reads its own field set. Find the field set for the screen, then edit it in Setup > Object Manager.

Put the steps to add a field to a Klient field set in order.

- Open Setup from the gear icon
- In Object Manager, search for the object and open it
- Click Field Sets in the left sidebar, then the field set
- Drag the field into In the Field Set
- Click Save

You need a System Administrator profile. Drag within In the Field Set to change the order before you save.

A release note's Upgrade Considerations says two fields were added to the Grid Columns field set. Your org customized Grid Columns last year. What do you do after the upgrade?

- Nothing: the upgrade always updates every field set
- Open Grid Columns, check both fields are in the field set, and add them if not
- Reinstall Klient to reset the field set
- Tick a box in Klient User Configuration to show the new columns

When your org has its own version of a field set, new fields may not be placed in it for you. The release note tells you which ones to add.
