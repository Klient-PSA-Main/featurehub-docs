---
title: "Klient Project"
type: "Help Article"
feature: ""
category: ""
published: "2026-11-02"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008vNhKAI"
keywords: "project, project record, create a project, project template clone, billable and non-billable project, project budget and schedule, project management, gantt, project workspace, bottom-up planning, global project, archive a project, project fields reference, kickoff a project, project type, billing type, blank billing type, not using project type"
---

# Klient Project

> The Klient Project object is at the core of all your project management activities in Klient PSA. This article provides a complete reference of all fields, components, validation rules, and related objects.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008vNhKAI)*

---

##### Table Of Contents

- [Description](#desc)

  - [Good to Know](#gtk)

- [Object Details](#od)

  - [Data Model](#dm)
  - [Field Dictionary](#fd)
  - [Fields added by Klient Jira Sync](#jira-sync-fields)
  - [How Calculated Fields Work](#calc)
  - [Field Sets](#fs)
  - [Buttons & Components](#bc)

    - [Workspace](#ws)
    - [Resource Plan](#rp)
    - [Baseline](#bl)
    - [Project Import Wizard](#itt)
    - [Kanban](#kb)
    - [Project Timeline](#tl)
    - [Send Survey](#ss)
    - [Transpose Project](#tp)
    - [Link Timesheet Split to TA/TAS](#ltts)
    - [Assignment Split](#as)
    - [Create Prepayment](#cpay)
    - [Align Schedule with Logged Hours](#aslh)
    - [Project Status Report](#psr)
    - [Close Project](#cp)
    - [Project Analytics](#pa)
    - [Project Agent](#pag)
    - [Advisory Bar](#ab)
    - [Other buttons](#ob)

  - [Validation Rules](#vr)

    - [End date should greater then start date](#vr_end_date_should_grea)
    - [Percentage must be within range 0 to 100](#vr_percentage_must_be_w)
    - [Project Start Date Is Mandatory](#vr_project_start_date_i)

- [Related Articles](#related-articles)

---

# Klient Project - Object

The Klient Project (`Krow__Project__c`) object is the foundation of all project management activities in Klient PSA. This article provides a comprehensive reference of all fields, components, validation rules, and related objects.

---

# Description

The **Klient Project** (`Krow__Project__c`) object is at the core of all your project management activities in Klient. A project record contains all the essential information about a project including its schedule, budget, resources, tasks, time entries, expenses, invoices, and more. Projects can be billable or non-billable, and support multiple billing types through the associated Billing Type record. The project object integrates with resource planning, revenue recognition, and various accounting systems.

## Good to Know

- **Project Templates:** A project can be marked as a template by checking the **Project Template** (`Krow__Project_Template__c`) checkbox. Templates can be cloned to quickly create new projects with pre-configured tasks and assignments.
- **Task Templates:** A project can also serve as a task template by checking the **Task Template** (`Krow__Task_Template__c`) checkbox. Task templates allow you to insert a set of pre-defined tasks into an active project.
- **Sync Dates:** When **Sync Dates** (`Krow__Sync_Dates__c`) is checked (default), the project start and end dates are automatically calculated from the earliest task Start Date and the latest task Due Date, and dates typed on the project are replaced.
- **Bottom-Up Planning:** When **Bottom-Up Planning** (`Krow__Bottom_Up_Planning__c`) is enabled, the project Expected Revenue and Budgeted Cost are calculated from the tasks’ assigned hours and rates. **Rollup Task Budgets** (`Krow__Rollup_Task_Budgets__c`) instead adds up the values entered on the tasks — see [How Calculated Fields Work](#calc-plan).
- **Global Project:** A **Global Project** (`Krow__Global_Project__c`) is available to all project resources on My Projects and My Timesheet, regardless of project assignment.
- **Close Time Entry:** Checking **Close Time Entry** (`Krow__Close_Time_Entry__c`) prevents the project from appearing in time entry selection screens (Task Time, My Timesheet, Mobile).
- **Archived:** Checking **Archived** (`Krow__Archived__c`) hides the project from default views in My Projects and Resource Planner. It is ticked automatically when the project is completed (unless Disable Auto Archive is ticked in Klient Configuration) and is never unticked automatically.
- **Completion % Method:** The **Completion % Method** (`Krow__Completion_Method__c`) picklist determines how the project % Complete is calculated. The options are Task Completion (the default), Milestone, Hours Incurred (Planned), Hours Incurred (EAC) and Custom — see [How Calculated Fields Work](#calc-complete).
- **Status Indicators:** The project includes visual health indicators for **Project Health**, **Budget Status**, **Schedule Status**, and **Scope Status** — each driven by a corresponding picklist field.
- **Integrations:** The project object supports integrations with JIRA, Sage Intacct, Sage Financials, Accounting Seed, QuickBooks, HubSpot, PipeDrive, Zendesk Sell, and Expensify through dedicated integration fields.

### Project Status Report

The **Project Status Report** action opens the project status report page, showing the fields in the Project Status Report (Krow__Project_Status_Report) field set, including the Project Health, Budget, Schedule and Scope status indicators. The report is also embedded on the project record page, and the classic Email Project Status Report button emails it.

### Close Project

The **Close Project** action opens a full page that guides you through closing the project. It shows what is still open on the project (open project and task assignments, hours scheduled after the close date, open financial items) and lets you choose the Close Project Date, the status to close the project as, and what to do with open assignments and schedules: close them, align the schedules to logged hours, or delete open assignments and schedules. Closing also archives the project, locks time entry so no further hours can be logged, and stamps the Close Project Date as the project’s Completion Date.

### Project Analytics

The **Project Analytics** component on the project record page summarises the project: % Complete, an Actual vs Budgeted comparison, and a Task Summary with total, open and completed tasks that you can click to view the task lists.

### Project Agent

The **Project Agent** panel on the project record page is an AI assistant that drafts requirements, creates projects and tasks, and retrieves project and task information on request. It is available only when the Project Agent is set up in the org.

### Advisory Bar

The **Advisory Bar** on the project record page gives quick access to Klient Help Articles, Release Notes, K-University and Klient Advisory content related to projects.

### Other buttons

These buttons are also available for page layouts: View in Klient, Manage Tasks, Recalculate Hours, Recalculate Expense Cost, Recalculate Sharing, Run Project Forecast, Run Project Utilization, Sync Predecessors On Tasks, Sync Schedules, Sync Task Date, Project Activity and Email Project Status Report; list view buttons New Project and Global Workspace.

---

# Object Details

## Data Model

The following table lists the child and related objects that have a relationship to the Klient Project (`Krow__Project__c`) object.

​

| **Object API Name** | **Object Label** | **Relationship Name** | **Relationship Type** |
| --- | --- | --- | --- |
| `Krow__Task__c` | Klient Task | Tasks | Lookup |
| `Krow__Project_Assignment__c` | Project Assignment | ProjectAssignments | Master-Detail |
| `Krow__Project_Baseline__c` | Project Baseline | Project_Baseline | Master-Detail |
| `Krow__Project_Billing__c` | Project Billing | Project_Billings | Master-Detail |
| `Krow__Project_Forecast__c` | Project Forecast | Project_Forecasts | Master-Detail |
| `Krow__Task_Assignment__c` | Task Assignment | Task_Assignments | Lookup |
| `Krow__Task_Section__c` | Klient Task Section | Krow_Task_Sections | Lookup |
| `Krow__Contract_Line__c` | Contract Line | Contract_Lines | Lookup |
| `Krow__Daily_Snap__c` | Daily Snap | Daily_Snaps | Lookup |
| `Krow__Expense_Krow__c` | Expense | Expenses | Lookup |
| `Krow__Invoice__c` | Invoice | Invoices | Lookup |
| `Krow__Issue_Krow__c` | Issue | Issues | Lookup |
| `Krow__Project_Activity__c` | Project Timeline | Project_Activities | Lookup |
| `Krow__Project_Notes__c` | Project Notes | Project_Notes | Lookup |
| `Krow__Proposal__c` | Proposal | Proposals | Lookup |
| `Krow__Purchase_Order__c` | Purchase Order | Purchase_Orders | Lookup |
| `Krow__Request__c` | Request | Requests | Lookup |
| `Krow__Resource_Request__c` | Resource Request | Resource_Requests | Lookup |
| `Krow__Revenue_Recognition_Detail__c` | Revenue Recognition Detail | Revenue_Recognition_Detail | Lookup |
| `Krow__Risk__c` | Project Risk | Risks | Lookup |
| `Krow__Snap__c` | Snap | Snaps | Lookup |
| `Krow__Timesheet_Detail__c` | Timesheet Detail | Timesheet_Details | Lookup |
| `Krow__Timesheet_Split__c` | Timesheet Split | Timesheet_Splits | Lookup |
| `Krow__Timesheet__c` | Timesheet | Timesheets | Lookup |
| `Krow__Expense_Line__c` | Expense Line | Expense_Lines | Lookup |
| `Krow__Expense_Rate__c` | Expense Rate | Expense_Rates | Lookup |
| `Krow__Prepayment__c` | Prepayment | Prepayments | Lookup |
| `Krow__Project_Assignment_Utilization__c` | Project Assignment Utilization | Project_Assignment_Utilizations | Lookup |
| `Krow__Project_Billing_Line__c` | Project Billing Line | Project_Billing_Lines | Lookup |
| `Krow__Resource_Utilization__c` | Resource Utilization | Resource_Utilization | Lookup |
| `Krow__Scheduled_Klient_Survey__c` | Klient Survey Schedule Dates | Scheduled_Klient_Surveys | Lookup |
| `Krow__Survey_Configuration__c` | Klient Survey Configuration | Survey_Configurations | Lookup |
| `Krow__Survey_Response__c` | Klient Survey Response | Survey_Responses | Lookup |
| `Krow__Change_Log_For_Snap__c` | Change Log For Snap | Change_Logs_For_Snap | Lookup |
| `Krow__Change_Log_For_Snap__c` | Change Log For Snap | Change_Logs_Old_Project | Lookup |
| `Krow__Project__c` | Klient Project | Krow_Projects | Lookup |
| `Krow__Project__c` | Klient Project | Template_Projects | Lookup |

​

## Field Dictionary

The following table lists all active fields on the Klient Project (`Krow__Project__c`) object. Deprecated fields have been excluded. Fields that Klient PSA fills in or calculates, formula fields and settings that change how the project behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

​

| **OBJECT API NAME** | **OBJECT LABEL** | **OBJECT PREFIX** | **No. Fields** |
| --- | --- | --- | --- |
| Krow__Project__c | Klient Project | a0z | 164 |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Standard System Fields** |  |  |  |
| `CreatedById` | Created By | Lookup(User) | The user who created the project, set by Salesforce. If the creator is not the owner, Klient PSA gives them their own access, so they still see the project after ownership moves. |
| `CreatedDate` | Created Date | DateTime | When the project was created. Set by Salesforce; cannot be changed. |
| `Id` | Record ID | Id | The project’s unique Salesforce identifier. Set automatically; never changes. |
| `IsDeleted` | Deleted | Checkbox | Ticked when the project is in the Recycle Bin. Deleting a project also deletes its tasks, task sections, time entry lines, resource requests and snapshots. Only the owner or a Project Admin (Klient User Configuration) can delete it. |
| `LastActivityDate` | Last Activity Date | Date | Set by Salesforce: the latest due date of a closed task or latest past event logged on the project (standard Activities). Klient Tasks do not update it. |
| `LastModifiedById` | Last Modified By | Lookup(User) | The user who last saved the project, set by Salesforce. Klient PSA automation, such as recalculated totals, also counts as a save. |
| `LastModifiedDate` | Last Modified Date | DateTime | When the project was last saved, including saves by Klient PSA automation. Set by Salesforce. |
| `Name` | Project Name | Text | The project name (required). On create, Klient PSA adds a first task section with the same name; renaming the project renames that section too while it still has the old name. |
| `OwnerId` | Owner | Lookup(User) | The user or queue that owns the project; defaults to the creator. Changing it updates Project Owner on its tasks and timesheets, moves the owner flag to that user’s project assignment (or creates one) and updates task sharing. |
| `SystemModstamp` | System Modstamp | DateTime | When the record was last changed by a user or the system. Set by Salesforce; mainly used by integrations and data tools. |
| **Core Information** |  |  |  |
| `Krow__Account__c` | Account | Lookup(Account) | The customer the project is for. Klient PSA fills Billing Contact from this Account’s contacts, copies the Account to every task on the project (updating them when it changes) and uses it to group billable work on account-level invoices.<br>⚙ **Setting: Drives Billing Contact, Task Account and account-level invoicing** |
| `Krow__Contact__c` | Billing Contact | Lookup(Contact) | The contact invoices go to; default recipient when emailing an invoice or from a task. A contact picked by hand is replaced on the next save; cleared if there is no Account or it has no contacts.<br>⚙ **Filled from the Account on every save unless Disable Contact Auto Populated is ticked** — [How it works](#calc-create) |
| `Krow__Billing_Type__c` | Billing Type | Lookup(Billing Type) | How the project is billed, from the Billing Type’s Billing Method; blank means Time & Expense. On create with an Installment, Recurring, Immediate or Retainer method (and Create Contract unticked), Klient PSA creates a Project Billing for the Expected Revenue. Changing an existing project to an Immediate type also creates one.<br>⚙ **Setting: Drives invoicing; creates a Project Billing on create, or on change to Immediate** |
| `Krow__Department__c` | Department | Lookup(Department) | The internal department the project belongs to, for reporting. Sent to Sage Intacct when that integration syncs projects; a change triggers a re-sync. |
| `Krow__Description__c` | Description | Long Text Area | A general description of the project. Can be shown on the Project Status Report and is sent to Sage Intacct when that integration syncs projects. |
| `Krow__Location__c` | Location | Lookup(Location) | The project’s location, for reporting. Sent to Sage Intacct when that integration syncs projects; a change triggers a re-sync. |
| `Krow__Next_Step__c` | Next Step | Text | A short note on the project’s next action (up to 255 characters). No automation uses it. |
| `Krow__Note__c` | Note | Rich Text Area | A formatted project note. It can be shown to customers on the Project Status Report. |
| `Krow__Organization__c` | Organization | Lookup(Organization) | Your company or legal entity running the project. If blank on create, set to the Default Company Organization; a blank Currency and Invoice Language are copied from it. Invoices use it, the status report shows its logo, and the lookup hides Vendors. |
| `Krow__Parent_Project__c` | Parent Project | Lookup(Klient Project) | Links the project to a parent project for grouping in reports. Nothing rolls up to the parent. |
| `Krow__PO_Number__c` | PO Number | Text | The customer’s purchase order number for the project. Copied into project baselines. |
| `Krow__Practice__c` | Practice | Lookup(Practice) | The services practice the project belongs to. Filters the Revenue Recognition page, is copied to the recognition records it creates, and is sent to Sage Intacct when that integration syncs projects. |
| `Krow__Primary_Contact__c` | Primary Contact | Lookup(Contact) | The main customer contact for the project. No automation uses it; not the same as Billing Contact, which Klient PSA fills in and uses for invoice emails. |
| `Krow__Priority__c` | Priority | Picklist | Low, Normal, High or Urgent; defaults to Normal. For information and filtering only; it changes no calculation. |
| `Krow__Project_Number__c` | Project Number | Text | The unique reference given to each new project. A value typed on create is replaced; it can be edited afterwards.<br>⚙ **Set on create: Project Number Prefix + next sequence number** — [How it works](#calc-create) |
| `Krow__Project_Status__c` | Project Status | Picklist | The project’s stage: Not Started (default), Pipeline, In Progress, At Risk, Complete or Canceled. Complete also sets % Complete to 100, Completion Date to today and ticks Archived (unless Disable Auto Archive is ticked in Klient Configuration). Canceled projects are left out of resource availability and utilization.<br>⚙ **Setting: Complete sets 100%, Completion Date and Archived; set automatically at 100%** — [How it works](#calc-complete) |
| `Krow__Project_Type__c` | Project Type | Picklist | Internal or Customer. Filters projects on the Resource Planner and project boards, and is sent to Sage Intacct. It also picks the Project Status Report layout: a Project Status Configuration with the same Project Type is used automatically, and several give the user a choice. A blank Project Type, or no matching configuration, uses the default report settings. It does not change billing or billable settings.<br>⚙ **Setting: Picks the Project Status Report configuration** |
| `Krow__Region__c` | Region | Lookup(Region) | The project’s region. Filters the Resource Planner and the Revenue Recognition page, and is copied to the recognition records it creates. |
| `Krow__Resource_Manager__c` | Resource Manager | Lookup(Project Resource) | The Project Resource who manages staffing for the project. Fills Resource Owner with that resource’s user; new Resource Requests for the project are owned by that person and have their Resource Manager set to them.<br>⚙ **Setting: Sets Resource Owner and the owner of new Resource Requests** |
| `Krow__Resource_Owner__c` | Resource Owner | Lookup(User) | The user behind Resource Manager; cleared when Resource Manager is cleared. New Resource Requests for the project are owned by this user.<br>⚙ **Copied from the User on Resource Manager** — [How it works](#calc-create) |
| `Krow__Shipping_Contact__c` | Shipping Contact | Lookup(Contact) | A customer contact for deliveries or shipping. No automation uses it. |
| `Krow__Sub_Status__c` | Sub Status | Picklist | Extra status detail: New, Hold or Billing Pending. Shown on the Resource Planner; triggers no automation. |
| **Status & Progress** |  |  |  |
| `Krow__Project_Complete__c` | % Complete | Percent | How far along the project is, 0-100%. You can type a value, but the next recalculation replaces it. Nothing is undone if it later drops below 100.<br>⚙ **Calculated using the Completion % Method; at 100% the project is completed and archived** — [How it works](#calc-complete) |
| `Krow__Archived__c` | Archived | Checkbox | Tick to archive the project. Archived projects are hidden by default from My Projects, most Resource Planner views and assigned-work task and timesheet lists, and skipped by the scheduled utilization recalculation. Never unticked automatically, even if the project is reopened.<br>⚙ **Setting: Ticked on completion unless Disable Auto Archive; hides the project from default views** — [How it works](#calc-complete) |
| `Krow__Budget_Status__c` | Budget Status | Picklist | Red/amber/green rating of the budget position (Green, Amber or Red), set by the project manager. Klient PSA never sets it; Budget Status Indicator shows it as a light. |
| `Krow__Budget_Status_Indicator__c` | Budget Status Indicator | Formula(Text) | Shows Budget Status as a coloured light; empty when Budget Status is blank. Change Budget Status to change it.<br>⚙ **Formula: coloured light for Budget Status** |
| `Krow__Completed_Tasks__c` | Completed Tasks | Number | How many of the project’s tasks are Completed, including sub-tasks and phases.<br>⚙ **Calculated: count of tasks with Status = Completed** — [How it works](#calc-tasks) |
| `Krow__Completion_Method__c` | Completion % Method | Picklist | Chooses how % Complete is calculated.<br>- Task Completion: average of top-level tasks’ % Complete.<br>- Milestone: average Milestone Completion % of Milestone? tasks.<br>- Hours Incurred (Planned): Billable Hours ÷ Planned Hours.<br>- Hours Incurred (EAC): Billable Hours ÷ Estimated Hours at Completion.<br>- Custom: copies the field named in % Complete API Name (Klient Configuration).<br>Changing it recalculates at once. Reaching 100% completes and archives the project unless auto-archive is off.<br>⚙ **Setting: controls how % Complete is calculated; default Task Completion** — [How it works](#calc-complete) |
| `Krow__Completion_Date__c` | Completion Date | Date | When the project was completed; an earlier date is overwritten. You can edit it by hand. Never cleared automatically, even if the project is reopened.<br>⚙ **Stamped with today’s date when the project is completed** — [How it works](#calc-complete) |
| `Krow__Hours_Completion_Percent__c` | Hours Completion % | Picklist | Sets what the hours-progress figure on the Project Board and Project Status Report (Total Hours (Logged) as a %) is measured against:<br>- Task Estimated: Estimated Hours.<br>- Task Scheduled: Task Scheduled Hours.<br>- Project Estimated: Estimated Project Hours.<br>It does not change % Complete.<br>⚙ **Setting: controls the base for the hours-progress figure; blank = Task Estimated** |
| `Krow__Open_Tasks__c` | Open Tasks | Number | How many of the project’s tasks are still open, including sub-tasks and phases. Tasks with no Status are not counted.<br>⚙ **Calculated: count of tasks not Completed or Canceled** — [How it works](#calc-tasks) |
| `Krow__Over_Budget__c` | Over Budget | Formula(Checkbox) | Ticked when approved billing passes the planned revenue. Blanks count as zero, so with no Expected Revenue it ticks as soon as anything is billable.<br>⚙ **Formula: Billable Amount > Expected Revenue** |
| `Krow__Overage__c` | Overage | Formula(Checkbox) | Ticked when logged time passes the hours budget. Blanks count as zero, so with no Estimated Project Hours it ticks as soon as time is logged.<br>⚙ **Formula: Total Hours (Logged) > Estimated Project Hours** |
| `Krow__Project_End_Date__c` | Project End Date | Date | The planned or actual end date. Enter it, or tick Sync Dates to calculate it. It must not be earlier than Project Start Date.<br>⚙ **Calculated when Sync Dates is ticked: latest task Due Date** — [How it works](#calc-dates) |
| `Krow__Project_Health__c` | Project Health | Picklist | Overall red/amber/green rating (Green, Amber or Red), set by the project manager. Klient PSA never sets it; Project Health Indicator shows it as a light. |
| `Krow__Project_Health_Indicator__c` | Project Health Indicator | Formula(Text) | Shows Project Health as a coloured light; empty when Project Health is blank. Change Project Health to change it.<br>⚙ **Formula: coloured light for Project Health** |
| `Krow__Project_Start_Date__c` | Project Start Date | Date | The planned or actual start date (required). Enter it, or tick Sync Dates to calculate it from tasks.<br>⚙ **Calculated when Sync Dates is ticked: earliest task Start Date; defaults to today** — [How it works](#calc-dates) |
| `Krow__Schedule_Status__c` | Schedule Status | Picklist | Red/amber/green rating of progress against the schedule (Green, Amber or Red), set by the project manager. Klient PSA never sets it; Schedule Status Indicator shows it as a light. |
| `Krow__Schedule_Status_Indicator__c` | Schedule Status Indicator | Formula(Text) | Shows Schedule Status as a coloured light; empty when Schedule Status is blank. Change Schedule Status to change it.<br>⚙ **Formula: coloured light for Schedule Status** |
| `Krow__Scope_Status__c` | Scope Status | Picklist | Red/amber/green rating of how well the project holds to its agreed scope (Green, Amber or Red), set by the project manager. Klient PSA never sets it; Scope Status Indicator shows it as a light. |
| `Krow__Scope_Status_Indicator__c` | Scope Status Indicator | Formula(Text) | Shows Scope Status as a coloured light; empty when Scope Status is blank. Change Scope Status to change it.<br>⚙ **Formula: coloured light for Scope Status** |
| **Hours & Time Tracking** |  |  |  |
| `Krow__Total_Hours__c` | Actual Hours | Formula(Number) | Total approved hours. Submitted, rejected and recalled time is left out; see Total Hours (Logged) for all saved time. Blanks count as zero.<br>⚙ **Formula: Billable Hours + Non-Billable Hours (approved time only)** |
| `Krow__Billable_Hours__c` | Billable Hours | Number | Approved billable hours on the project; submitted, rejected and recalled time is left out. Typed values are overwritten.<br>⚙ **Calculated from approved billable time entries** — [How it works](#calc-time) |
| `Krow__Billable_Hour_Logged__c` | Billable Hours(Logged) | Number | Billable hours logged on the project, whatever their approval status. Rejected time keeps counting until the entry is changed or deleted.<br>⚙ **Calculated from all billable time entries (any approval status)** — [How it works](#calc-time) |
| `Krow__Close_Time_Entry__c` | Close Time Entry | Checkbox | Tick to stop new time being logged on the project. When ticked:<br>- it leaves the project picker on My Timesheet, Time Entry, task time, the mobile timesheet and the Jira integration;<br>- its task assignments are not offered when pre-filling a timesheet;<br>- its rows are skipped when copying last week’s timesheet.<br>Logged time still counts. Close Project ticks it, with Archived. It does not tick the Close Time Entry boxes on tasks or project assignments. Default: unticked.<br>⚙ **Setting: controls whether the project can be selected for time entry** |
| `Krow__EAC_Forecasted__c` | EAC Hours (%Complete) | Formula(Number) | Total hours forecast from % Complete; in effect logged hours ÷ % Complete. At 0% it is the higher of Estimated Hours and Total Hours (Logged).<br>⚙ **Formula: Hours Remaining (Forecasted) + Total Hours (Logged)** |
| `Krow__EAC_Hours_Tasks_Complete__c` | EAC Hours Tasks (%Complete) | Number | Total of each task’s own hours forecast, at every level. Compare EAC Hours (%Complete), which forecasts from the project’s overall % Complete.<br>⚙ **Calculated: sum of task EAC Hours (%Complete)** — [How it works](#calc-tasks) |
| `Krow__Est_vs_Sch_Hours__c` | Est vs Sch Hours | Number | Estimated minus scheduled hours across the tasks. Positive means more is estimated than scheduled to resources; negative means over-scheduled.<br>⚙ **Calculated from task Est vs Sch Hours; scope set by Roll-Up Estimated Hours** — [How it works](#calc-tasks) |
| `Krow__Estimated_Hours__c` | Estimated Hours | Number | Total estimated hours from the project’s tasks; typed values are overwritten. Not the same as Estimated Project Hours, which you enter yourself.<br>⚙ **Calculated from task Estimated Hours; scope set by Roll-Up Estimated Hours** — [How it works](#calc-tasks) |
| `Krow__Estimated_Hours_at_Completion__c` | Estimated Hours at Completion | Formula(Number) | Hours left on tasks, plus approved hours, plus scheduled hours not yet logged. Blanks count as zero. Mixes approved hours with all logged hours.<br>⚙ **Formula: Estimated Hours To Complete + Actual Hours + Hours Remaining (Scheduled)** |
| `Krow__Estimated_Hours_To_Complete__c` | Estimated Hours To Complete | Number | Total hours still left on the project’s tasks, sub-tasks included. Typed values are overwritten; not affected by Roll-Up Estimated Hours.<br>⚙ **Calculated: sum of task Estimated Hours to Complete** — [How it works](#calc-tasks) |
| `Krow__Estimated_Project_Hours__c` | Estimated Project Hours | Number | Hours budget you enter (Estimated Hours is the task total). With Validate Against Project Hours (Klient Timesheet Configuration), timesheets taking submitted and approved time past it are blocked. With Activate Timeline, Actual Hours reaching it adds a timeline entry. |
| `Krow__Hours_Remaining_Estimated__c` | Hours Remaining (Estimated) | Formula(Number) | Hours budget left, counting all logged time. Goes negative when logged time exceeds the budget; a blank budget counts as zero.<br>⚙ **Formula: Estimated Project Hours − Total Hours (Logged)** |
| `Krow__Hours_Remaining_Forecasted__c` | Hours Remaining (Forecasted) | Formula(Number) | Forecast hours still needed. At 0% complete it uses Estimated Hours (the task total) minus logged hours, never below 0. Uses all logged time.<br>⚙ **Formula: (Total Hours (Logged) ÷ % Complete) − Total Hours (Logged); falls back to Estimated Hours at 0%** |
| `Krow__Hours_Remaining_Logged__c` | Hours Remaining (Scheduled) | Formula(Number) | Scheduled task hours not yet logged, counting all logged time. Negative when more is logged than scheduled; blanks count as zero.<br>⚙ **Formula: Task Scheduled Hours − Total Hours (Logged)** |
| `Krow__Last_Sync_Time__c` | Last Sync Time | Date/Time | When the time totals were last recalculated, by any route. If older than your latest time entries, the totals may be out of date. The Nightly Time Rollup Reconciliation job uses it.<br>⚙ **Set automatically when time totals are recalculated** — [How it works](#calc-time) |
| `Krow__Non_Billable_Hours__c` | Non-Billable Hours | Number | Approved non-billable hours on the project; unapproved time is left out. Typed values are overwritten.<br>⚙ **Calculated from approved non-billable time entries** — [How it works](#calc-time) |
| `Krow__Scheduled_Hours__c` | Planned Hours | Roll-Up Summary (SUM Project Assignment) | Resource-plan hours for the project, from all Project Assignments (no status filter). Compare Task Scheduled Hours, which comes from task assignments.<br>⚙ **Roll-up: SUM of Project Assignment Total Schedule Hours** — [How it works](#calc-dates) |
| `Krow__Sync_Time_Rollup__c` | Sync Time Rollup | Checkbox | Flag meaning the time totals need recalculating; cleared when the job runs. Long ticked means the job isn’t running (e.g. the 15-minute job isn’t scheduled). Tick it by hand to queue the project.<br>⚙ **Set/cleared automatically by the time-rollup process** — [How it works](#calc-time) |
| `Krow__Task_Scheduled_Hours__c` | Task Scheduled Hours | Number | Hours scheduled on task assignments across all tasks, sub-tasks included. Planned Hours comes from project assignments instead. Used by Hours Remaining (Scheduled).<br>⚙ **Calculated: sum of task Scheduled Hours** — [How it works](#calc-tasks) |
| `Krow__Total_Hours_Logged__c` | Total Hours (Logged) | Number | All hours saved on the project, billable and non-billable, whatever their approval status; rejected time counts until changed or deleted. Compare Actual Hours (approved only).<br>⚙ **Calculated from all time entries (any approval status)** — [How it works](#calc-time) |
| **Financial & Billing** |  |  |  |
| `Krow__Act_VS_Est_Budget__c` | Act vs Est Budget | Currency | Total of the tasks’ approved billable value minus Budgeted Cost. It compares billable value, not actual cost, against planned cost.<br>⚙ **Calculated: sum of all tasks’ Act vs Est Budget** — [How it works](#calc-tasks) |
| `Krow__Act_VS_Est_Hours__c` | Act vs Est Hours | Number | Approved minus estimated hours, totalled from tasks. Positive means more hours were approved than estimated.<br>⚙ **Sum of tasks’ Act vs Est Hours; top-level only when Roll-Up Estimated Hours is on** — [How it works](#calc-tasks) |
| `Krow__Billable__c` | Billable | Checkbox | Tick if the work is billed to the customer (default: unticked). It: (1) makes new tasks from the project board or task list Billable; (2) defaults new timesheet and expense lines to billable; (3) lets time-based invoicing pick up billable time (Billing Type blank or Time & Expense); (4) when switched on, marks ALL existing timesheet lines, time splits and task time billable, unless Disable Mark Billable To Project Childs is ticked. Unticking changes no existing time.<br>⚙ **Setting: controls billable defaults for tasks, time and expenses, and time-based invoicing** |
| `Krow__Total_Billable_Amount__c` | Billable Amount | Currency | Bill value of approved billable time. Unapproved time is left out (see Billable Amount(Logged)); typed values are overwritten.<br>⚙ **Calculated from approved billable time** — [How it works](#calc-time) |
| `Krow__Billable_Amount_Logged__c` | Billable Amount(Logged) | Currency | Bill value of all billable time saved, whatever its approval status. Use Billable Amount for approved time only.<br>⚙ **Calculated from all billable time logged (any approval status)** — [How it works](#calc-time) |
| `Krow__Billable_Cost_Amount_Logged__c` | Billable Cost Amount(Logged) | Currency | Cost of all billable time saved, whatever its approval status. The cost of non-billable time is held separately.<br>⚙ **Calculated from the cost of all billable time logged (any approval status)** — [How it works](#calc-time) |
| `Krow__Bottom_Up_Planning__c` | Bottom-Up Planning | Checkbox | Tick to build the budget from the plan (default: unticked). Each task’s Expected Revenue and Budgeted Cost come from its assigned hours and rates; the project totals the tasks plus contract lines marked Add to Budget. Typed values on the project and its tasks are overwritten. Takes priority over Rollup Task Budgets. Unticked, task values stay as entered.<br>⚙ **Setting: Calculates Expected Revenue and Budgeted Cost from task assignments and rates** — [How it works](#calc-plan) |
| `Krow__Project_Budget__c` | Budgeted Cost | Currency | The planned cost of the project. With neither box ticked you enter it; Add to Budget contract lines add their Budgeted Cost when saved. Projects from a proposal start with its Budgeted Cost.<br>⚙ **Calculated when Bottom-Up Planning or Rollup Task Budgets is ticked; entered otherwise** — [How it works](#calc-plan) |
| `Krow__Currency__c` | Currency | Picklist | The project’s currency. If blank on create, taken from the Organization’s Currency (if that value is in this picklist). With multi-currency, it also sets the record currency and Klient PSA moves the project’s tasks, timesheets, time entries and project assignments to it. Invoices use it when the Organization’s Use Project Currency for Billing is ticked (or it has no currency), otherwise the Organization’s currency. Values must match Currency Management.<br>⚙ **Setting: Defaults from the Organization; drives the record currency and invoice currency** |
| `Krow__Deferred_Revenue__c` | Deferred Revenue | Formula(Currency) | Revenue invoiced but not yet recognised. Blanks count as 0; negative means more has been recognised than invoiced.<br>⚙ **Formula: Invoiced Amount - Recognized To Date** |
| `Krow__Expected_Revenue__c` | Expected Revenue | Currency | The planned revenue of the project. With neither box ticked you enter it; Add to Budget contract lines add their amount when saved. Milestone % Payment tasks bill a share of it; it drives revenue recognition and forecasts.<br>⚙ **Calculated when Bottom-Up Planning or Rollup Task Budgets is ticked; entered otherwise** — [How it works](#calc-plan) |
| `Krow__Expense_Budget__c` | Expense Budget | Currency | The planned expense budget. Creating, editing or deleting an Expense contract line with Add to Budget adds or subtracts its Budgeted Cost (never below 0), so your edits and these adjustments combine.<br>⚙ **Entered; adjusted by Expense contract lines marked Add to Budget** — [How it works](#calc-plan) |
| `Krow__Expense_Cost__c` | Expense Cost | Currency | Approved expenses on the project, before tax. Editing a line on an already-approved report doesn’t update it; use Recalculate Expense Cost.<br>⚙ **Calculated from approved expense lines (pre-tax)** — [How it works](#calc-expense) |
| `Krow__Milestone_Cost_Amount__c` | Fixed Cost Amount | Currency | Total Fixed Cost Amount of all the project’s tasks. Also included in Total Cost Amount, so it flows into Margin.<br>⚙ **Calculated: sum of tasks’ Fixed Cost Amount** — [How it works](#calc-tasks) |
| `Krow__Include_in_Rev_Rec__c` | Include in Rev Rec | Checkbox | Tick to include the project in Revenue Recognition (default: unticked). Only ticked projects that are not archived and not templates appear on the Revenue Recognition screen. Projects from a proposal copy its setting.<br>⚙ **Setting: controls whether the project is processed by Revenue Recognition** |
| `Krow__Include_in_Utilization__c` | Include in Utilization | Checkbox | Tick to count the project in resource utilization (default: ticked). Unticked, its scheduled hours and logged time are left out of utilization (by week, month and project) and it is hidden from the Resource Planner’s Utilization view. Templates are always excluded.<br>⚙ **Setting: controls whether the project counts in utilization calculations** |
| `Krow__Invoiced_Amount__c` | Invoiced Amount | Currency | Total invoiced for the project, after discount and before tax, including this project’s time items on account-level invoices. Do not edit it.<br>⚙ **Calculated from included invoice items (after discount, before tax)** — [How it works](#calc-invoice) |
| `Krow__Invoiced__c` | Invoiced? | Checkbox | Only used for Immediate billing projects. Informational: nothing else in Klient PSA reads it.<br>⚙ **Set automatically for Immediate billing projects** — [How it works](#calc-invoice) |
| `Krow__Logged_Cost__c` | Logged Cost | Currency | Cost of all time logged on the project’s tasks, any approval status. Time not linked to a task assignment is not counted.<br>⚙ **Calculated: sum of tasks’ Logged Cost (hours logged x assignment cost rate)** — [How it works](#calc-tasks) |
| `Krow__Logged_Revenue__c` | Logged Revenue | Currency | Bill value of time logged on billable tasks, any approval status. Time not linked to a task assignment is not counted.<br>⚙ **Calculated: sum of billable tasks’ Logged Revenue (billable hours x assignment bill rate)** — [How it works](#calc-tasks) |
| `Krow__Margin__c` | Margin | Formula(Currency) | Project margin to date: invoiced revenue less approved time cost, task fixed costs and pre-tax approved expenses. Blanks count as 0.<br>⚙ **Formula: Invoiced Amount - (Total Cost Amount + Expense Cost)** |
| `Krow__Margin_Percent__c` | Margin % | Formula(Percent) | Margin as a share of Invoiced Amount. Stays at 0% until something has been invoiced.<br>⚙ **Formula: Margin / Invoiced Amount (0% when nothing invoiced)** |
| `Krow__Margin_Percent_Logged__c` | Margin % (Logged) | Formula(Percent) | Logged margin as a share of billable revenue, unapproved time included; can go negative. Excludes billable expenses, task Fixed Cost Amounts and milestone payments.<br>⚙ **Formula: Margin(Logged) ÷ Billable Amount(Logged); 0% when that is blank or 0** |
| `Krow__Margin_Logged__c` | Margin(Logged) | Formula(Currency) | Margin on all saved time, approved or not; blanks count as zero. Excludes billable expenses, task Fixed Cost Amounts and milestone payments.<br>⚙ **Formula: Billable Amount(Logged) - (Total Cost Amount (Logged) + Non-Billable Expense Cost (Logged))** |
| `Krow__Milestone_Amounts__c` | Milestone Amounts | Currency | Total Milestone Payment on the project’s tasks. Every task with one counts, whether or not Milestone? or Billable is ticked and whatever its status.<br>⚙ **Calculated: sum of Milestone Payment on all project tasks** — [How it works](#calc-tasks) |
| `Krow__Total_Non_Billable_Amount__c` | Non-Billable Amount | Currency | What approved non-billable time would have been worth at bill rate. Not a cost: see Non-Billable Cost Amount (Logged).<br>⚙ **Calculated from approved non-billable time entries (hours x bill rate)** — [How it works](#calc-time) |
| `Krow__Non_Billable_Cost_Amount_Logged__c` | Non-Billable Cost Amount (Logged) | Currency | Cost of all non-billable time saved, approved or not. With Billable Cost Amount(Logged) it makes up Total Cost Amount (Logged).<br>⚙ **Calculated from all saved non-billable time (hours x cost rate), any approval status** — [How it works](#calc-time) |
| `Krow__Non_Billable_Expense_Cost_Logged__c` | Non-Billable Expense Cost (Logged) | Currency | Pre-tax total of non-billable expense lines, any approval status, in project currency; never below zero. Used in Margin(Logged) and Margin % (Logged).<br>⚙ **Calculated: sum of Pre-Tax Amount of non-billable expense lines** — [How it works](#calc-expense) |
| `Krow__Rate_Card__c` | Rate Card | Lookup(Project Rate Card) | The Project Rate Card for role-based bill rates. When a resource is added or their Role changes, their project Bill Rate comes from the card’s line for that Role (in project currency), otherwise their own Bill Rate. Switching to another card re-rates resource assignments, task assignments and unapproved timesheet time in the background. Clearing it does not reset rates. The lookup suggests active cards; projects from a template copy its card.<br>⚙ **Setting: controls the bill rates applied to project resources, task assignments and unapproved time** |
| `Krow__Recognized_To_Date__c` | Recognized To Date | Currency | Revenue recognized for the project so far. Do not edit; if it drifts, rebuild it with Recalculate Recognized To Date on project & contract line (Utilities page). Feeds Revenue Backlog.<br>⚙ **Calculated: sum of Recognized This Period on the project’s revenue recognition details** — [How it works](#calc-invoice) |
| `Krow__Remaining_Scheduled_Cost__c` | Remaining Scheduled Cost | Currency | Cost still expected for scheduled work not yet logged on open tasks. Logged hours include unapproved time; goes negative when more is logged than scheduled.<br>⚙ **Calculated: sum over open tasks of (scheduled hours - logged hours) x cost rate** — [How it works](#calc-tasks) |
| `Krow__Remaining_Scheduled_Revenue__c` | Remaining Scheduled Revenue | Currency | Revenue still expected for scheduled billable work not yet logged. Goes negative when more billable hours are logged than scheduled.<br>⚙ **Open billable tasks: (scheduled hours - billable logged hours) x bill rate** — [How it works](#calc-tasks) |
| `Krow__Revenue_Backlog__c` | Revenue Backlog | Formula(Currency) | Approved billable value not yet recognised; blanks count as zero. Excludes milestone payments and fixed fees, so on those projects it can mislead or go negative.<br>⚙ **Formula: Billable Amount - Recognized To Date** |
| `Krow__Revenue_Template__c` | Revenue Template | Lookup(Revenue Template) | The default Revenue Template (Template Type: % Complete, Equal Split or Billing Event; Revenue Source: Contract Line Amount, Invoiced Amount or Project Expected Revenue). It is copied onto contract lines Klient PSA creates: with Create Contract on create, when tasks add lines, and from a proposal. Changing it doesn’t update existing lines. Only Include in Rev Rec projects, and lines with a template, appear on the Revenue Recognition page.<br>⚙ **Setting: Default revenue method copied to new contract lines; recognition runs per contract line** |
| `Krow__Rollup_Task_Budgets__c` | Rollup Task Budgets | Checkbox | Tick to calculate the budget from tasks (default: unticked). Each recalculation overwrites Expected Revenue (billable tasks’ Expected Revenue), Task Budgeted Cost and Budgeted Cost (all tasks’ Budgeted Cost); typed values are replaced. Unticked, Expected Revenue and Budgeted Cost stay as entered. Ticking doesn’t recalculate: totals update at the next task change or with Recalculate Estimated vs Actuals from Tasks to Project (Utilities page).<br>⚙ **Setting: Rolls budget figures up from tasks; no effect when Bottom-Up Planning is ticked** — [How it works](#calc-plan) |
| `Krow__Estimated_Cost_at_Completion__c` | Scheduled Cost | Currency | Cost of the work currently assigned, across all tasks. Despite its API name, it is not a forecast; see Scheduled Cost at Completion.<br>⚙ **Calculated: sum over all tasks of assigned hours x cost rate** — [How it works](#calc-tasks) |
| `Krow__Scheduled_Cost_at_Completion__c` | Scheduled Cost at Completion | Currency | Forecast cost of the scheduled work, all tasks included. It uses assignment cost rates, so logging more hours than scheduled does not raise it.<br>⚙ **Calculated: sum over all tasks of (logged cost + remaining scheduled cost)** — [How it works](#calc-tasks) |
| `Krow__Scheduled_Cost_Variance__c` | Scheduled Cost Variance | Currency | Estimated minus scheduled cost. Positive means under-scheduled; negative means more is scheduled than estimated. All tasks count, whatever their status.<br>⚙ **All task assignments: (Estimated Hours - Total Schedule Hours) x Cost Rate** — [How it works](#calc-tasks) |
| `Krow__Estimated_Revenue_At_Completion__c` | Scheduled Revenue | Currency | Revenue of the work currently assigned on billable tasks. Despite its API name, it is not a forecast; see Scheduled Revenue at Completion.<br>⚙ **Calculated: sum over billable tasks of assigned hours x bill rate** — [How it works](#calc-tasks) |
| `Krow__Scheduled_Revenue_at_Completion__c` | Scheduled Revenue at Completion | Currency | Forecast revenue of the scheduled billable work. Logging more billable hours than scheduled does not raise it.<br>⚙ **All tasks: logged + remaining scheduled revenue, billable assignments only** — [How it works](#calc-tasks) |
| `Krow__Scheduled_Revenue_Variance__c` | Scheduled Revenue Variance | Currency | Estimated minus scheduled revenue. Positive means less is scheduled than estimated; negative means more. Non-billable assignments are left out.<br>⚙ **Billable task assignments: (Estimated Hours - Total Schedule Hours) x Bill Rate** — [How it works](#calc-tasks) |
| `Krow__Task_Budgeted_Cost__c` | Task Budgeted Cost | Currency | Total Budgeted Cost of the project’s tasks. With neither box ticked it isn’t updated and keeps its last value.<br>⚙ **Calculated when Bottom-Up Planning or Rollup Task Budgets is ticked** — [How it works](#calc-plan) |
| `Krow__Total_Cost_Amount__c` | Total Cost Amount | Currency | Actual cost booked: approved time plus task Fixed Cost Amounts. Unapproved time and expenses are left out; see Total Cost Amount (Logged).<br>⚙ **Calculated: approved time cost + task Fixed Cost Amounts** — [How it works](#calc-time) |
| `Krow__Total_Cost_Amount_Logged__c` | Total Cost Amount (Logged) | Formula(Currency) | Cost of all saved time, approved or not, at each entry’s cost rate; blanks count as zero. Excludes task fixed costs and expenses.<br>⚙ **Formula: Billable Cost Amount(Logged) + Non-Billable Cost Amount (Logged)** |
| `Krow__Invoice_Language__c` | Invoice Language | Picklist | Invoice language. New invoices with blank Language take it; printing uses the invoice’s, then this, then the Organization’s Default Language, then English. If blank on a new project with no Currency, set from the Organization. |
| **Scheduling & Gantt** |  |  |  |
| `Krow__Color__c` | Color | Text(7) | The project’s hex colour, used on the Gantt, Task Planner and Resource Planner. A blank is filled with #2a94d6 on save. A status colour on the Gantt takes precedence. Copied to projects from a template and to baselines. |
| `Krow__Default_Duration_Scale__c` | Default Duration Scale | Picklist | The Duration Scale (Day, Hour or Minute) for new tasks whose own scale is blank; delivered default Day. Existing tasks aren’t changed, and tasks from a template keep their template scale.<br>⚙ **Setting: Sets the Duration Scale of new tasks when it is left blank** |
| `Krow__Default_Scheduling_Mode__c` | Default Scheduling Mode | Picklist | The mode for new tasks: Normal, Fixed Effort, Fixed Duration, % Actual Workday or Manual; a blank is set to Normal on save. While on Manual, every task is forced to Manual; otherwise tasks can’t be Manual. Switching to or from Manual updates all existing tasks; other switches affect new tasks only.<br>⚙ **Setting: Sets the Scheduling Mode of new tasks; Manual locks all tasks to Manual** — [How it works](#calc-create) |
| `Krow__Exclude_from_Planner__c` | Exclude from Planner | Checkbox | Tick to hide the project from the Resource Planner: its row, search, filters and project list, and its task assignments on resource rows. The project, tasks and time are unaffected. Default: unticked.<br>⚙ **Setting: Hides the project from the Resource Planner** |
| `Krow__Include_Weekend__c` | Include Weekend | Checkbox | Tick if work can be scheduled on weekends. Unticked, Klient PSA skips weekends when calculating task dates (dependent tasks, shifting project dates, creating from a template) and the Gantt project bar counts working days. Ticked, new tasks start with Include Weekends ticked. Default: unticked.<br>⚙ **Setting: controls whether weekends count as working days for task date calculations** |
| `Krow__Load_in_gantt__c` | Load in gantt | Checkbox | Legacy field. No longer used. |
| `Krow__Schedule_Resource__c` | Schedule Resource | Checkbox | Tick to build a week-by-week hour schedule automatically for people added to the team: generated when a project assignment is created, rebuilt when its dates, weekday hours, Project Hours or Effort change. The Resource Planner’s ’create schedule’ option starts out matching it; on New Project it starts from the user’s Klient User Configuration. Default: unticked.<br>⚙ **Setting: controls automatic creation of project assignment schedules** |
| `Krow__Sync_Dates__c` | Sync Dates | Checkbox | Keeps Project Start and End Date in line with task dates, updating on every task change and project assignment schedule change; typed project dates are overwritten. Unticked, dates are entered by hand. Ticked by default on new projects; ticking it later recalculates straight away.<br>⚙ **Setting: When ticked, Project Start/End Date are calculated from task dates** — [How it works](#calc-dates) |
| `Krow__Sync_Project_Task_Schedules__c` | Sync Project/Task Schedules | Checkbox | When ticked, each person’s project schedule is rebuilt from their task schedules (hours totalled per resource, role and week) whenever task assignment schedules change. Weeks with no task schedule behind them are removed by default (Remove Outside Schedules On Sync, Klient Configuration). Project-schedule hours show read-only on the timesheet. Unticked, the two are kept separately. Ticked by default on new projects.<br>⚙ **Setting: Project assignment schedules are calculated from task assignment schedules** — [How it works](#calc-dates) |
| **Template & Cloning** |  |  |  |
| `Krow__Create_Contract__c` | Create Contract | Checkbox | Tick on create to get a Service Contract with one Contract Line taking the project’s Billing Type, dates, Revenue Template, Expected Revenue (as amount) and Budgeted Cost; no Project Billing is created. Milestone tasks with a Milestone Payment later add or update their own lines. Ticking it later does nothing; always cleared on projects cloned from a template or proposal.<br>⚙ **Setting: On creation, creates a Service Contract instead of the Billing Type’s Project Billing** |
| `Krow__Project_Template__c` | Project Template | Checkbox | Tick to make the project a template for new projects. Only the owner sees it unless Public Project Template is ticked. Templates are left out of the Resource Planner, timesheets, utilization, forecasts, the Survey Scheduler and normal project lists. Default: unticked.<br>⚙ **Setting: Makes the project a template and removes it from live-work features** |
| `Krow__Public_Project_Template__c` | Public Project Template | Checkbox | Tick with Project Template to show the template to all users, not just its owner; if it has an Organization, only users whose resource has that Organization see it. On its own it doesn’t list the project as a template, but still removes it from the Resource Planner, timesheets, utilization, forecasts and the Survey Scheduler. Default: unticked.<br>⚙ **Setting: Shares a project template with all users (subject to Organization)** |
| `Krow__Task_Template__c` | Task Template | Checkbox | Tick to offer this project’s tasks for insertion into live projects. Listed for every user who can see the project, filterable by Template Category. Like other templates, it is left out of utilization, timesheets, forecasts, the Survey Scheduler and normal project lists. Default: unticked.<br>⚙ **Setting: Makes the project’s tasks available for insertion into other projects** |
| `Krow__Template_Category__c` | Template Category | Picklist | Internal, Customer or Onboarding; new projects get Internal. Filters the project-template, task-template and clone-from-project pickers and shows in the template details. |
| `Krow__Template_Details__c` | Template Details | Rich Text Area(131072) | Notes on how to use the template, shown in the template preview in the new-project / clone window. |
| `Krow__Template_Project__c` | Template Project | Lookup(Klient Project) | The template the project was created from. Blank for some routes, e.g. classic cloning or import from a proposal. Cleared if the template is deleted; Template Project Id and Name keep their values.<br>⚙ **Set automatically when the project is created from a template** — [How it works](#calc-create) |
| `Krow__Template_Project_Id__c` | Template Project Id | Text(20) | The template’s record Id, as text. Kept even if the template is later deleted.<br>⚙ **Set automatically when the project is created from a template** — [How it works](#calc-create) |
| `Krow__Template_Project_Name__c` | Template Project Name | Text(100) | The template’s name at creation. Unchanged if the template is later renamed or deleted.<br>⚙ **Set automatically when the project is created from a template** — [How it works](#calc-create) |
| **Reporting & Communication** |  |  |  |
| `Krow__Primary_Snap__c` | Primary Snap | Lookup(Snap) | The snapshot kept current, set by Create Daily Snaps with Set as Sync Delta (Primary); daily runs apply the day’s changes to it. Blank: changes aren’t tracked. Clear with the Remove Primary Snapshot from project(s) utility.<br>⚙ **Set automatically when a snapshot is generated as the project’s primary** |
| `Krow__Public_Project_Preset__c` | Public Project Preset | Lookup(Klient Preset) | The saved Workspace view (Klient Preset) used by this project’s Public Project Workspace link. It sets the public Gantt’s columns, minus any the site guest can’t read; blank uses the standard columns. No effect for signed-in users. |
| `Krow__Public_Project_Workspace__c` | Public Project Workspace | Formula(Text) | Link to a read-only Gantt of the project on your public Site. Blank until Site Url is set; the guest user needs the Klient Guest User permission set.<br>⚙ **Formula: link to Site Url + public workspace page for this project and its Public Project Preset** |
| `Krow__Exclude_From_Survey_Scheduler__c` | Exclude From Survey Scheduler | Checkbox | Tick to stop scheduled surveys for this project. Unticked, any matching survey schedule can pick it. Templates and archived Canceled projects are always skipped; other archived projects can be picked. Default: unticked.<br>⚙ **Setting: Excludes the project from scheduled surveys** |
| `Krow__Project_Status_Report__c` | Project Status Report | Formula(Text) | Link to the project’s status report on your public Site, for customers. Incomplete and won’t open while Site Url (Project Settings) is empty.<br>⚙ **Formula: link to Site Url + status report page for this project** |
| **AI Agent** |  |  |  |
| `Krow__Agent_Instructions__c` | Agent Instructions | Long Text Area(32768) | Plain-English rules a Klient AI agent follows for this project’s tasks, wrapped in an agent block, e.g. TOUCHY1: { ... }; other agents’ blocks are ignored. The agent uses the first level with rules (task, then project, then its Project Resource), never a mix. |
| **Integration Fields** |  |  |  |
| `Krow__Accounting_seed_Id__c` | Accounting seed Id | Text | The matching Accounting Seed project’s ID, set on first send; links tasks and invoice lines. Do not edit: changing or clearing it duplicates or mis-updates.<br>⚙ **Set by the Accounting Seed integration** |
| `Krow__Create_Project_in_JIRA__c` | Create Project in JIRA | Checkbox | Used only with the Klient Jira Sync add-on: ticking it, when the project is created or later, creates the project in Jira. Saving it ticked needs Enable Jira Integration on. Not used by Klient PSA on its own. |
| `Krow__Enable_Time_Entry_in_Jira__c` | Enable Time Entry in Jira | Checkbox | Makes the project available in the Klient Jira Time Tracker app in sync mode (Enable Sync for Jira Time Tracker App, Klient Configuration).<br>- Ticked: users can log time in Jira to its tasks that also have it ticked; the project must not be Archived, a Project Template or have Close Time Entry ticked.<br>- Ticking it ticks every task; new tasks inherit it.<br>- Unticking does NOT untick the tasks.<br>- Ignored in assignment mode; users see their assigned work.<br>⚙ **Setting: Shows the project in the Jira Time Tracker app (sync mode); cascades to tasks when ticked** |
| `Krow__Expensify_Tag__c` | Expensify Tag | Text | Legacy field from the retired Expensify integration. No longer used. |
| `Krow__External_Project_ID__c` | External Project ID | Text | Your reference for the project in another system (old PSA, ERP, migration); Klient PSA never fills it. Expense CSV import links rows to the project with this exact value, ignoring the name, so keep it unique. |
| `Krow__HubSpotDealId__c` | HubSpotDealId | Text | Legacy field from the retired HubSpot deal sync. No longer used. |
| `Krow__Intacct_Project_Id__c` | Intacct Project Id | Text | The matching Sage Intacct project’s ID, set on first sync; blank means it will be created in Intacct. Do not edit: a wrong value misroutes data; clearing it duplicates.<br>⚙ **Set by the Sage Intacct integration on first successful sync** |
| `Krow__Intacct_Record_Number__c` | Intacct Record Number | Text | Sage Intacct’s internal record number (RECORDNO), used to find the project on updates. Do not edit: a wrong value makes updates fail or hit the wrong project.<br>⚙ **Set by the Sage Intacct integration on first successful sync** |
| `Krow__JIRA_Project_Id__c` | JIRA Project Id | Text | The matching Jira project’s ID. The Klient Jira Sync add-on fills it when the project is imported, linked or created in Jira, then sends name and description changes to Jira; otherwise you enter it. In sync mode the Jira Time Tracker app offers Klient projects whose value matches. Enter it exactly as Jira shows it (max 10 characters). |
| `Krow__Intacct_Parent_Project_Id__c` | Parent Intacct Project Id | Text | Not used by Klient PSA. |
| `Krow__PipeDriveDealId__c` | PipeDriveDealId | Text | Legacy field from the retired Pipedrive deal sync. No longer used. |
| `Krow__QB_Project_Id__c` | QB Project ID | Text | The matching QuickBooks Online project ID, entered by you. When set, invoices sent to QuickBooks are tagged with it and imported purchases and bills carrying it link here; when blank, invoices sync untagged and costs aren’t matched. |
| `Krow__Sage_Message__c` | Sage Message | Text | Result of the last attempt to create the project’s tag in Sage Financials: success, or ’Project dimension not found for creating project tag’. Do not edit.<br>⚙ **Set by the Sage Financials integration when Send to Sage Live is ticked** |
| `Krow__Sage_Project_Tag_Id__c` | Sage Project Tag Id | Text | ID of the project’s Project dimension tag in Sage Financials, set when the project is sent. Do not edit.<br>⚙ **Set by the Sage Financials integration when Send to Sage Live is ticked** |
| `Krow__Send_to_AccountingSeed__c` | Send to AccountingSeed | Checkbox | Tick to create or update the project in Accounting Seed (needs Enable AccountingSeed Integration).<br>- Sent once: on create with the box ticked, or on the change to ticked; later edits aren’t sent. To resend, untick, save, tick and save.<br>- Runs in the background; the ID lands in Accounting seed Id, errors in Sync Message.<br>- Only ticked projects have their tasks sent.<br>- Bulk saves by batch jobs don’t trigger it.<br>⚙ **Setting: Sends the project to Accounting Seed when ticked (once, on the change to ticked)** |
| `Krow__Send_to_Intacct__c` | Send to Intacct | Checkbox | Tick to sync the project to Sage Intacct (needs Sync Projects in the Intacct Integration settings).<br>- Created in Intacct when saved ticked while Intacct Project Id is blank; the IDs fill Intacct Project Id and Intacct Record Number.<br>- Then changes to synced fields (Project Name, Description, Currency, Project Status, Archived, Project Start Date, Project End Date, Billable Amount, Account, Department, Practice, Location, Project Type, Billable, Expected Revenue, Estimated Hours, % Complete) tick Update Accounting System Data for the scheduled sync.<br>- Only ticked projects send tasks and expense reports, and invoices unless they go to Intacct Order Entry.<br>- Unticking stops future syncs; nothing is removed from Intacct.<br>- Copied from the template on create from template or clone.<br>⚙ **Setting: Includes the project, its tasks, expenses and invoices in the Sage Intacct sync** |
| `Krow__Send_to_Sage_Live__c` | Send to Sage Live | Checkbox | Tick to create a Project dimension tag in Sage Financials (Sage Business Cloud Accounting on Salesforce); needs the Sage package and Enable Sage Live Integration.<br>- Created when the project is saved singly (not bulk or import) with the box newly ticked.<br>- Named after the project; ID in Sage Project Tag Id, outcome in Sage Message.<br>- Later edits and renames aren’t synced; unticking and re-ticking creates a second tag.<br>- Copied on create from a template, clone or proposal.<br>⚙ **Setting: Creates the project’s tag in Sage Financials when ticked** |
| `Krow__Sync_Message__c` | Sync Message | Text Area | Errors from the Accounting Seed send and from jobs setting default roles. Not cleared on success. Do not edit; share any error with Klient Support.<br>⚙ **Written by the Accounting Seed sync and some maintenance jobs when they fail** |
| `Krow__Sync_Result__c` | Sync Result | Long Text Area | Last Sage Intacct sync result, plus errors from time roll-up or revenue recognition jobs. Resetting time roll-ups clears it. Do not edit; share errors with Klient Support.<br>⚙ **Written by the Intacct project sync, and by time roll-up / revenue recognition errors** |
| `Krow__Update_Accounting_System_Data__c` | Update Accounting System Data | Checkbox | Sage Intacct to-send flag, ticked when a synced field changes on a project already in Intacct; stays ticked and retries on failure. Tick to force a resend; never untick by hand.<br>⚙ **Ticked on change of a synced field; cleared by the Intacct sync on success** |
| `Krow__Zendesksell_Deal_Id__c` | Zendesksell Deal Id | Text | Legacy field from the retired Zendesk Sell deal sync. No longer used. |
| **Baseline** |  |  |  |
| `Krow__Baseline_Cost__c` | Baseline Cost | Roll-Up Summary (SUM Project Baseline) | Budgeted Cost as captured in the current baseline. Later budget changes don’t affect it until a new baseline is set; blank or zero if none.<br>⚙ **Roll-up: Budgeted Cost of the Project Baseline with Set As Baseline ticked** |
| `Krow__Baseline_Revenue__c` | Baseline Revenue | Roll-Up Summary (SUM Project Baseline) | Expected Revenue as captured in the current baseline. Later revenue changes don’t affect it until a new baseline is set; blank or zero if none.<br>⚙ **Roll-up: Expected Revenue of the Project Baseline with Set As Baseline ticked** |
| **Other Fields** |  |  |  |
| `Krow__Global_Project__c` | Global Project | Checkbox | Tick to let every project resource log time on the project, assigned or not (e.g. internal time or training). Unless archived, it appears on My Projects, My Timesheet, time entry and mobile timesheets for everyone, with all tasks listed even if Display Assigned Tasks Only is ticked in Klient Timesheet Configuration. Default: unticked.<br>⚙ **Setting: Opens the project to time entry by all resources** |

​

## Fields added by Klient Jira Sync

These fields come with the Klient Jira Sync add-on package and exist only in orgs where it is installed. Jira Sync fills and uses them; see the [Jira Sync Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008q33KAA) for how the sync works.

​

| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| --- | --- | --- | --- |
| `Klient_JiraSync__JIRA_Project_Key__c` | JIRA Project Key | Text(255) | Key of the Jira project this project is linked to, e.g. PROJ. Filled when the project is imported, linked or created in Jira. Blank when the project is linked to a single work item. |
| `Klient_JiraSync__Jira_Project_URL__c` | Jira Project URL | URL | Opens the linked Jira project. |
| `Klient_JiraSync__JIRA_Issue_ID__c` | JIRA Issue ID | Text(255) | ID of the Jira work item (typically an Epic) this project is linked to instead of a whole Jira project. Task sync then imports only the items under it, never the item itself. |
| `Klient_JiraSync__JIRA_Issue_Key__c` | JIRA Issue Key | Text(255) | Key of the linked Jira work item, e.g. HAD-12. The part before the dash is the Jira project key. |
| `Klient_JiraSync__JIRA_Issue_Type__c` | JIRA Issue Type | Text(255) | Work type of the linked Jira work item, e.g. Epic. |
| `Klient_JiraSync__JIRA_Issue_URL__c` | JIRA Issue URL | URL | Opens the linked Jira work item. |
| `Klient_JiraSync__Jira_Auto_Sync_Enabled__c` | Jira Auto Sync Enabled | Checkbox | Ticked: the scheduled Jira auto-sync, once an administrator has scheduled it, imports this project’s new Jira work items as tasks and updates tasks that have Jira Auto Sync Enabled ticked. Shown as the Project Auto-Sync toggle in the Task Summary; while unticked, the task Auto-Sync toggles there are disabled. Default: unticked.<br>⚙ **Setting: Includes the project in the Jira auto-sync** |
| `Klient_JiraSync__Jira_Last_Auto_Sync__c` | Jira Last Auto Sync | Date/Time | When the last scheduled Jira auto-sync finished for this project. Filled by Jira Sync.<br>⚙ **Filled in automatically** |
| `Klient_JiraSync__Jira_Task_Sync_Heartbeat__c` | Jira Task Sync Heartbeat | Date/Time | Set while a Jira task sync runs for this project and cleared when it ends. While it is set and under 15 minutes old, another task sync for the project is refused, so tasks are not created twice.<br>⚙ **Filled in automatically** |
| `Klient_JiraSync__Jira_Sync_Scope__c` | Jira Sync Scope | Picklist | Which Jira work items the project syncs. Blank or All work items: every work item of the linked Jira space or work item. Selected work items: only the work items picked by hand, from any space; the project then has no Jira space or work item link. Set by the Jira Sync buttons.<br>⚙ **Filled in automatically** |

​

## How Calculated Fields Work

Fields with a **⚙** line in the Field Dictionary are filled in by Klient PSA. Three rules apply throughout:

- **"(Logged)" means every saved entry; the others mean approved.** A field with "(Logged)" in its label counts every time entry saved, whatever its approval status — including submitted, rejected and recalled time. Billable Hours, Non-Billable Hours, Billable Amount, Non-Billable Amount and Total Cost Amount count **approved** time only.
- **Typed values are replaced.** If you type into a calculated field, the next recalculation overwrites it.
- **When time totals refresh** depends on settings in Klient Configuration. With **Enable Batch Actuals Update** (the default), a background recalculation runs a few moments after time is saved, approved, rejected, edited or deleted. With **Enable Batch Actuals Update With Sch Job**, totals wait for the **Time rollup on project** job (Klient Utilities, every 15 minutes once scheduled). With both unticked, totals update in the same save. **Disable Time Rollup** stops automatic updates; the **Recalculate Hours** button recalculates on demand. Totals from tasks, expenses and invoices also update in the background — refresh the page if a figure has not moved yet.

### 1. Hours and cost from time entries

These totals add up the project’s time entries (Timesheet Split) with more than 0 hours.

| **Field** | **Adds up** | **Entries** |
| --- | --- | --- |
| Total Hours (Logged) | All hours | Every saved entry |
| Billable Hours(Logged), Billable Amount(Logged) | Hours / bill amount of billable entries | Every saved entry |
| Billable Cost Amount(Logged), Non-Billable Cost Amount (Logged) | Cost of billable / non-billable entries | Every saved entry |
| Billable Hours, Non-Billable Hours | Hours of billable / non-billable entries | Approved |
| Billable Amount | Bill amount of billable entries | Approved |
| Non-Billable Amount | Non-billable hours at the bill rate (their value, not a cost) | Approved |
| Total Cost Amount | Cost of all entries **plus** the tasks’ Fixed Cost Amount | Approved |

**Example.** Entries: 10 h billable Approved, 5 h billable Submitted, 2 h billable Rejected, 3 h non-billable Approved. Total Hours (Logged) = **20** and Billable Hours(Logged) = **17** — the rejected entry counts until it is changed or deleted. Billable Hours = **10**, Non-Billable Hours = **3**, Actual Hours = **13**.

**Example.** Approved time: 20 h at a cost of 50 and 5 h at 60 = 1,300; the tasks carry 2,000 of Fixed Cost Amount. Total Cost Amount = **3,300**. Another 10 h still Submitted adds nothing until approved.

### 2. Expected Revenue and Budgeted Cost

Two project checkboxes decide how these are filled in. If both are ticked, Bottom-Up Planning wins.

| **Setting** | **Expected Revenue** | **Budgeted Cost** |
| --- | --- | --- |
| Bottom-Up Planning | Each **billable** task: assigned hours × bill rate, plus its Milestone Payment. The project adds up the tasks. | Each task: assigned hours × cost rate. The project adds up the tasks. |
| Rollup Task Budgets (Bottom-Up Planning not ticked) | Total of the Expected Revenue entered on **billable** tasks, at every level | Total of the tasks’ Budgeted Cost, at every level |
| Neither | Not calculated — your values are kept |  |

- **Bill rate** (Bottom-Up Planning): the task assignment’s Bill Rate, else the task’s Task Rate, else the Bill Rate on the resource’s Project Assignment. **Cost rate**: the task assignment’s Cost Rate, else the Project Assignment’s.
- **Hours**: each assignment’s hours, or the task’s Scheduled Hours shared equally when Split Across Team is ticked. Only tasks with a Start Date and Due Date count, and task values are overwritten.
- **Contract lines** marked Add to Budget (Unit not Expense) add their amount and Budgeted Cost. Under Rollup Task Budgets they are replaced at the next recalculation.
- **Ticking Rollup Task Budgets does not recalculate straight away**: totals update at the next task change, or with **Recalculate Estimated vs Actuals from Tasks to Project** on the Klient Utilities page. **Task Budgeted Cost** holds the tasks’ total under either setting.

**Example (Bottom-Up Planning).** Task A: 20 h × 150 = 3,000. Task B: 10 h × 200 = 2,000. Billable milestone task C pays 5,000. Expected Revenue = **10,000**.

**Example (Rollup Task Budgets).** Billable task A has an Expected Revenue of 1,000; non-billable task B has 500. Expected Revenue = **1,000**.

### 3. Totals from the project’s tasks

These add up task and task assignment values (rejected assignments excluded). They refresh in the background after a task change, or with **Recalculate Estimated vs Actuals from Tasks to Project**.

| **Field** | **Meaning** |
| --- | --- |
| Estimated Hours, Est vs Sch Hours | Total of the tasks — see Roll-Up Estimated Hours below |
| Estimated Hours To Complete, Task Scheduled Hours, EAC Hours Tasks (%Complete), Act vs Est Budget, Act vs Est Hours | Total of all tasks at every level |
| Scheduled Cost / Scheduled Revenue | Assigned hours × cost / bill rate — all tasks for cost, billable tasks for revenue. What the assignments add up to, not a forecast. |
| Remaining Scheduled Cost / Revenue | (Scheduled − logged hours) × rate, for tasks not Completed or Canceled. Negative when more is logged than scheduled. |
| Scheduled Cost / Revenue at Completion | Logged + remaining, all tasks. Both use the same rate, so this equals scheduled hours × rate — extra logged hours do not raise it. |
| Scheduled Cost / Revenue Variance | (Estimated − scheduled hours) × rate. Positive = less scheduled than estimated. |
| Logged Cost / Logged Revenue | Hours logged per task assignment × its **current** rate; revenue for billable tasks only |
| Fixed Cost Amount, Milestone Amounts | Total of the tasks’ Fixed Cost Amount / Milestone Payment (any task with a payment, Milestone? ticked or not) |
| Open Tasks / Completed Tasks | Tasks (sub-tasks and phases included) not Completed or Canceled / Completed |

**Roll-Up Estimated Hours** (Klient Configuration, off by default): off, every task at every level counts, so a parent’s own estimate and its sub-tasks’ are both included; on, each parent’s Estimated Hours becomes its sub-tasks’ total and the project counts top-level tasks only.

**Example.** Parent P has 10 h entered; its sub-tasks have 4 h and 6 h. Off: Estimated Hours = **20**. On: P becomes 10, Estimated Hours = **10**.

**Example.** Open task, one assignment: 40 h scheduled, 25 h logged, cost rate 50. Remaining Scheduled Cost = 15 × 50 = **750**; Scheduled Cost at Completion = 750 + 1,250 = **2,000**. With 50 h logged: −500 and still 2,000.

### 4. Costs from expenses

**Expense Cost** adds up the expense lines on **approved** expense reports, billable and non-billable, at their pre-tax amount in the project currency. It changes when a report is approved, un-approved or deleted; after editing a line on an approved report, use **Recalculate Expense Cost**. **Non-Billable Expense Cost (Logged)** adds up non-billable lines at any approval status.

**Example.** Approved report: hotel 400 + 40 tax, taxi 60. A submitted report of 300. Expense Cost = **460**.

### 5. Invoicing, revenue recognition and margin

- **Invoiced Amount**: invoice items with Include ticked (time, fixed-fee, expense and additional items), after the invoice’s Discount %, before tax, in the project currency.
- **Invoiced?** (Immediate billing method only): ticked when a fixed-fee item is included on an invoice, unticked when it is excluded or deleted.
- **Recognized To Date** grows as revenue recognition posts amounts and drops when an entry is reduced or deleted; **Recalculate Recognized To Date on project & contract line** (Klient Utilities) rebuilds it.
- Formulas: Deferred Revenue = Invoiced Amount − Recognized To Date; Revenue Backlog = Billable Amount − Recognized To Date; Margin = Invoiced Amount − (Total Cost Amount + Expense Cost); Margin % = Margin ÷ Invoiced Amount.

**Example.** An invoice with 5,000 of time and 500 of expenses, 10% discount and 8% tax adds **4,950** (tax ignored); a second adds 4,000, so Invoiced Amount = **8,950**. With 6,000 recognized, Deferred Revenue = **2,950**. With Total Cost Amount 5,000 and Expense Cost 460, Margin = **3,490** and Margin % ≈ **39%**.

### 6. % Complete, status and completion

**% Complete** follows the **Completion % Method** and stays between 0 and 100.

| **Method** | **% Complete is…** | **Recalculated when…** |
| --- | --- | --- |
| Task Completion (default) | Average % Complete of the top-level tasks, each counting equally; blank = 0 | A task is added or deleted, or its % Complete, Status, Complete, Milestone?, Milestone Completion % or parent changes |
| Milestone | Average Milestone Completion % of tasks with Milestone? ticked. Enter it on each milestone task — it is not filled in on completion. | Same as Task Completion |
| Hours Incurred (Planned) | Billable Hours ÷ Planned Hours × 100 | Either value changes |
| Hours Incurred (EAC) | Billable Hours ÷ Estimated Hours at Completion × 100 | Either value changes |
| Custom | Copied from the field named in **% Complete API Name** (Klient Configuration). Use a Percent field: a Number holding 0.45 gives 0.45%. | That field changes |

A typed % Complete lasts until the next recalculation. If a method has nothing to work with (no tasks, blank or zero hours), the value is left as it is.

**When a project completes** — % Complete reaches 100 or Project Status is set to Complete — Klient PSA sets % Complete to 100 and Project Status to Complete, puts today in Completion Date and ticks Archived (unless **Disable Auto Archive** is ticked in Klient Configuration). Under the Hours Incurred methods this happens once billable hours reach the planned or estimated hours. **Nothing is reversed** if % Complete later drops.

**Examples.** Top-level tasks at 100%, 50% and blank: **50%**. Milestones at 100 and 40: **70%**. 30 billable hours of 120 Planned Hours: **25%**.

### 7. Project dates and schedules

- **Sync Dates** (ticked by default): Project Start Date = earliest task Start Date, Project End Date = latest task Due Date, across all tasks including milestones and completed tasks. Updates in the background after task or schedule changes and when ticked; typed dates are replaced. No task Start Date: dates are left alone. Unticking keeps the current dates.
- **Project Start Date** is set to today on a new project saved without one.
- **Sync Project/Task Schedules** (ticked by default) rebuilds project assignment schedules from task assignment schedules, per resource, role and week. **Planned Hours** adds up the assignments’ scheduled hours.

**Example.** Tasks run 3–7 March, 20 March (milestone) and 10–28 March: the project runs **3–28 March**. Move the last Due Date to 4 April and Project End Date follows.

### 8. Filled in automatically

- **Project Number**: on creation, Project Number Prefix + the next counter number (Klient Configuration); typed values are replaced. Prefix "PID-" with the counter at 41 gives **PID-42**.
- **Organization**: on creation, if blank, the one with Default Company ticked; a blank Currency and Invoice Language are copied from it.
- **Billing Contact**: refilled from the Account **on every save** (primary contact, else first contact) unless **Disable Contact Auto Populated** is ticked in Klient Configuration.
- **Owner**: the creator; changing it updates Project Owner on tasks and timesheets. **Resource Owner**: the user set as Resource Manager.
- When blank: **Color** #2a94d6, **Default Scheduling Mode** Normal, **Priority** Normal, **Template Category** Internal. **Template Project**, **Template Project Id** and **Template Project Name** record the source template.

## Field Sets

The following field sets are defined on the Klient Project (`Krow__Project__c`) object. Field sets control which fields appear in specific contexts such as project creation, cloning, and status reports.

### Baseline (`Krow__Baseline`)

This fieldset is used to copy custom fields from project to baseline. Only api name matching fields will be copied, others will be discarded.

**Fields (26):** `Project_Start_Date__c`, `Project_Complete__c`, `Estimated_Project_Hours__c`, `Estimated_Hours__c`, `Project_Budget__c`, `Project_Type__c`, `Billable_Hours__c`, `Billable_Hour_Logged__c`, `Total_Billable_Amount__c`, `Billable_Amount_Logged__c`, `Billable_Cost_Amount_Logged__c`, `Total_Hours__c`, `Act_VS_Est_Budget__c`, `Act_VS_Est_Hours__c`, `Estimated_Revenue_At_Completion__c`, `Est_vs_Sch_Hours__c`, `Expense_Cost__c`, `Milestone_Cost_Amount__c`, `Hours_Remaining_Estimated__c`, `Hours_Remaining_Logged__c`, `Total_Non_Billable_Amount__c`, `Non_Billable_Hours__c`, `Project_Status__c`, `Rate_Card__c`, `Total_Cost_Amount__c`, `Total_Hours_Logged__c`

### GWorkspace Project Columns (`Krow__GWorkspace_Project_Columns`)

Global Workspace

**Fields (12):** `Name`, `Project_Complete__c`, `Billable__c`, `Billing_Type__c`, `Rate_Card__c`, `Project_Status__c`, `Total_Hours_Logged__c`, `Estimated_Hours__c`, `Invoiced_Amount__c`, `Expected_Revenue__c`, `Next_Step__c`, `OwnerId`

### Project Clone (`Krow__Project_Clone`)

It will support custom fields to be added to the fieldset and will be copied over to the new project when creating a project from a template.

**Fields (1):** `Project_Type__c`

### Project Details (`Krow__Project_Details`)

Used in new project creation as well as in edit.

**Fields (19):** `Name`, `OwnerId`, `Account__c`, `Project_Type__c`, `Billing_Type__c`, `Billable__c`, `Rate_Card__c`, `Currency__c`, `Project_Start_Date__c`, `Project_End_Date__c`, `Project_Status__c`, `Description__c`, `Estimated_Project_Hours__c`, `Expected_Revenue__c`, `Project_Budget__c`, `Default_Scheduling_Mode__c`, `Global_Project__c`, `Completion_Method__c`, `Bottom_Up_Planning__c`

### Project Status Report (`Krow__Project_Status_Report`)

Use in Project Status Report Page

**Fields (17):** `Project_Complete__c`, `Project_Status__c`, `Project_Start_Date__c`, `Project_End_Date__c`, `Name`, `OwnerId`, `Account__c`, `Description__c`, `Billable_Amount_Logged__c`, `Baseline_Revenue__c`, `Billable_Hours__c`, `Estimated_Hours__c`, `Project_Health_Indicator__c`, `Budget_Status_Indicator__c`, `Schedule_Status_Indicator__c`, `Scope_Status_Indicator__c`, `Note__c`

​

## Buttons & Components

### Workspace

The **Workspace** is the primary interface for managing Project Tasks (`Krow__Task__c`). It provides an intuitive, customizable view where project managers can create and organize the Work Breakdown Structure (WBS), configure task dependencies, adjust schedules, and track progress. The Workspace includes a **Gantt Chart** view for visual timeline management, **field selection** to customize visible columns, and **saved presets** to quickly switch between different views. Users can also manage task assignments, update statuses, and view rollup data directly within the Workspace.

### Resource Plan

The **Resource Plan** provides a visual representation of all scheduled work hours for resources assigned to the project. It shows per-resource and per-task breakdowns, making it easy to identify over-allocations, gaps in scheduling, and capacity issues. Project managers use the Resource Plan to balance workloads across team members and ensure appropriate staffing levels throughout the project lifecycle.

### Baseline

The **Baseline** feature creates a snapshot of the project plan at a specific point in time. This allows project managers to monitor project progression by comparing current values against the original plan. Baselines appear as related records on the project and can be visualized in the Workspace Chart View. The fields captured in the baseline are controlled by the **Baseline** (`Krow__Baseline`) field set.

### Project Import Wizard

The **Project Import Wizard** button accelerates project configuration by letting you create many tasks at once from saved task templates. A task template is a project with the Task Template (`Krow__Task_Template__c`) checkbox enabled. You can select one or more templates; their tasks are copied into the current project, keeping the task hierarchy, task sections, dependencies, checklists and task assignments.

### Kanban

The **Kanban** (Board View) groups Project Tasks into columns based on a selected field such as **Status** or **Priority**. Users can drag and drop tasks between columns to update field values. The Kanban view supports sorting, filtering, searching, and saved presets for personalized workflows.

### Project Timeline

The **Project Timeline** button shows a chronological feed of the key events on the project, newest first: project status and health changes, task status changes, project assignments, risks, issues and project notes added, and alerts when logged hours exceed estimated hours on a task or on the project. Each entry is a Project Timeline record related to the project. This button is on the classic page layout; it is not on the Lightning action bar by default.

### Send Survey

The **Send Survey** button opens a page where you choose a Klient survey and an email template, pick the recipients from the contacts of the project’s account (the account’s primary contact, or the project’s Contact, is suggested), preview the email and send the survey invitation. The button is not on the default project page layout; an administrator can add it.

### Transpose Project

The **Transpose Project** action moves the dates of this project’s existing tasks; it does not create a new project. Choose Transpose Entire Project or Transpose Specific Tasks (Parent, Children & Dependent Tasks), then choose Transpose to a Specific Date (a new start date) or Transpose by Number of Days (a number of days, weeks or months, earlier or later). Task dates are shifted while respecting each task’s weekend setting, dependent tasks are rescheduled, and the project start and end dates are updated.

### Link Timesheet Split to TA/TAS

The **Link Timesheet Split to TA/TAS** button relinks the project’s timesheet split entries to their matching task assignment and task assignment schedule records. It repairs broken references between logged time and assignments that can occur after data corrections.

### Assignment Split

The **Assignment Split** action hands part of a resource’s work on the project to another resource. Select the Assigned Resource, the New Resource, a Split Start Date and a Split End Date: the assigned resource’s task assignments and scheduled hours that fall in that date range move to the new resource (a project assignment is created for them if needed), while hours outside the range stay with the original resource.

### Create Prepayment

The **Create Prepayment** action creates a prepayment for the project. The project’s Expected Revenue is shown; enter either the Prepayment % or the Prepayment $ (each is calculated from the other) and the % Applied to each invoice. Klient creates a Prepayment record linked to the project (Initial Project) and its account, plus a Project Billing with a prepayment billing line for the prepayment amount so it can be invoiced. Expected Revenue must be greater than 0 and the percentage cannot exceed 100.

### Align Schedule with Logged Hours

The **Align Schedule with Logged Hours** action aligns scheduled hours with the hours actually logged within a date range you choose (Clear From / Clear Until; the end date defaults to the end of the previous week). Scheduled hours that were not worked in that range are removed, so the schedule reflects actual work and forecasts are based on reality. Turn on Align per Task to limit it to selected tasks. The action cannot be undone. It is also available from the Klient Projects list view to align several projects at once.

## Validation Rules

The following active validation rules are defined on the Klient Project (`Krow__Project__c`) object.

### End date should greater then start date

End date should be greater than start date.

### Percentage must be within range 0 to 100

Percentage complete must be within range 0 to 100. The error is shown on the **% Complete** (`Krow__Project_Complete__c`) field.

### Project Start Date Is Mandatory

Project start date is required.

---

# Related Articles

[Project Rate Card](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-rate-card-object-reference&tab=helparticle)
[Account](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=account-object-reference&tab=helparticle)
[Organization](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=organization-object-reference&tab=helparticle)
[Billing Type](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=billing-type-object-reference&tab=helparticle)
[Practice](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=practices-object-reference&tab=helparticle)
[Region](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=region-object-reference&tab=helparticle)
