---
title: "Klient Task"
type: "Help Article"
feature: ""
category: ""
published: "2026-11-03"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008ubJKAQ"
keywords: "task, to-do item, project task, subtask, child task, milestone, phase, task list, log time on a task, assign a task, task progress percent complete, parent task auto complete, due date and start date, task scheduling mode, checklist, jira sync, task status definitions, task status values, out of the box task status picklist values, completed closes time entry, status side effects, close time entry, due date holiday, public holiday, organization holidays, holidays task dates, parent task Not Started updates children, subtasks reset to Not Started, task status reset"
---

# Klient Task

> The Klient Task object (Krow__Task__c) is the core building block of project execution in Klient PSA. It allows you to divide your project into several parts, track their progress, assign them to different team members, 

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008ubJKAQ)*

---

##### Table Of Contents

- [Description](#description)

  - [Good to know](#good-to-know)
  - [Data Model](#data-model)

- [Object Details](#object-details)

  - [Field Dictionary](#field-dictionary)
  - [Fields added by Klient Jira Sync](#jira-sync-fields)
  - [How Calculated Fields Work](#calc)
  - [Field Sets](#field-sets)
  - [Buttons & Components](#buttons-components)

    - [Schedule](#comp-schedule)
    - [Checklist](#comp-checklist)
    - [Log Time](#comp-log-time)
    - [Files](#comp-files)
    - [View in Klient](#btn-view-in-klient)
    - [Sync Date](#btn-sync-date)
    - [New Task](#btn-new-task)
    - [Email](#btn-email)
    - [Project Agent](#comp-project-agent)
    - [Charts](#comp-charts)
    - [Klient Advisor](#comp-klient-advisor)

  - [Validation Rules](#validation-rules)

    - [Due Date Should Be Greater than Start Date](#vr-due-date)
    - [End Time Format Is Invalid](#vr-end-time)
    - [Manual Scheduling Mode Incompatibility](#vr-manual-scheduling)
    - [Milestone Task Payment](#vr-milestone-payment)
    - [Missing Mandatory Fields For Event Creation](#vr-event-fields)
    - [Percentage Must Be Within Range 0 to 100](#vr-percentage)
    - [Project Match](#vr-project-match)
    - [Start Time Format Is Invalid](#vr-start-time)

- [Related Articles](#related-articles)

---

# Klient Task Object - Klient PSA Basics

Klient Tasks are the main subdivisions of a Klient Project object. Each task represents an item on your project's to-do list.

---

# Description

The **Klient Task** object (`Krow__Task__c`) represents a component of work within a project. It provides key information about the work to be done such as the start and due date, the planned hours and cost, and the actual time and cost spent on the task. A Klient Project's hours and cost are calculated by adding up the amounts logged against all tasks within the project.

The Task object supports a rich set of capabilities including hierarchical task structures (parent-child subtasks), resource assignments, time tracking, financial tracking, scheduling, checklists, and integration with external systems such as Jira, Intacct, and Accounting Seed.

​

## Good to know

- A Klient Task can be assigned to one or several Project Resources through **Task Assignments**. The Task Assignment also determines the Bill Rate and Scheduled Hours for the task.
- **Project Resources** assigned to a Klient Task via a Task Assignment can view the project and interact with its components according to their permission level. They can also log time against it in their Timesheet.
- A Klient Task can have one or several **Child Tasks** (subtasks). Parent and child tasks must be related to the same Klient Project. The task hierarchy is visible in the Project Workspace.
- When all the Child Tasks under a Parent Task are marked as **Complete**, then the Parent Task is automatically marked as Complete.
- If a Parent Task has **Close Time Entry** checked, you can still log time against its Child Tasks. This allows you to hide Klient Tasks used as phases from My Timesheet for a cleaner view.
- When the Klient Project’s **Completion Method** is Task Completion, the project’s % Complete is the average of its top-level tasks’ % Complete. When all those tasks are complete, the project reaches 100% and its Project Status is automatically set to Complete (the project is also archived unless auto-archive is disabled). With the Milestone method, the same happens when all milestone tasks are complete.
- Tasks support **Scheduling Modes** (Normal, Fixed Effort, Fixed Duration, % Actual Workday and Manual) that control how dates, durations and hours are calculated. The default mode is Normal unless a different default is set on the Klient Project. Note that the Manual Scheduling Mode cannot be used together with the Split Across Team or Schedule All Resource options.
- The **Task Health Indicator** and **Hours Status (Act vs Est) Indicator** fields show a green, amber or red flag for the overall health of the task and its hours consumption, making it easy to identify tasks that need attention.
- Tasks can be linked to **Issues** via the Issue field, allowing teams to track which tasks originated from reported issues.
- If **Enable Task Completion from Checklists** is checked, the Task completion percentage is automatically calculated based on the number of completed checklist items compared to the total number of items.

​

## Data Model

The Klient Task object is at the center of the project execution model. Below are its key child objects:

| **Child Object** | **API Name** | **Description** |
| --- | --- | --- |
| Task Assignment | `Krow__Task_Assignment__c` | Maps resources to the task with scheduled hours, bill rates, and cost rates. |
| Task Assignment Schedule | `Krow__Task_Assignment_Schedule__c` | Defines scheduled work periods for each Task Assignment. It is related to the task through its Task Assignment (it has no direct link to the Klient Task). |
| Klient Task Time | `Krow__Task_Time__c` | Records time entries logged against the task via Timesheets or Log Time. |
| Task Checklist | `Krow__Task_Checklist__c` | Stores checklist/to-do items associated with the task. |
| Klient Task Link | `Krow__Task_Link__c` | Defines predecessor/successor dependencies between tasks. The predecessor is the Source Task (master-detail) and the successor is the Target Task (lookup). |
| Klient Task Section Junction | `Krow__Task_Section_Junction__c` | Associates the task with a Task Section grouping within the project. |
| Task Skill | `Krow__Task_Skill__c` | Defines required skills/competencies for the task. |
| Klient Task (Child Tasks) | `Krow__Task__c` | Subtasks of this task, linked through the Parent Task field. The Root and Template Task fields also link a task to other Klient Tasks (the top-level task of its hierarchy, and the template task it was created from). |
| Timesheet Split | `Krow__Timesheet_Split__c` | Daily time entries from timesheets logged against the task. |
| Timesheet Detail | `Krow__Timesheet_Detail__c` | Timesheet lines logged against the task (Klient Task field) or against a milestone task (Milestone field). |
| Expense Line | `Krow__Expense_Line__c` | Expenses charged to the task. |
| Invoice Line Item | `Krow__Invoice_Line_Item__c` | Invoice lines billed for the task. |
| Invoice Fixed-Fee Item | `Krow__Invoice_Fixed_Fee_Item__c` | Fixed-fee (milestone) amounts invoiced for the task, linked through the Item Name field. |
| Contract Line | `Krow__Contract_Line__c` | Contract lines tied to the task. |
| Proposal Line | `Krow__Proposal_Line__c` | Proposal lines tied to the task. |
| Vendor Line Item | `Krow__Vendor_Line_Item__c` | Vendor costs tied to the task. |
| Baseline Task | `Krow__Baseline_Task__c` | Snapshot of the task saved when a project baseline is created. |
| Project Timeline | `Krow__Project_Activity__c` | Project timeline entries related to the task. |

---

# Object Details

## Field Dictionary

​ Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Task__c | ***Klient Task*** | ***a1a*** | ***149*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Fields** |  |  |  |
| `Name` | Task Name | Text(80) | The name of the task, as entered. It is shown on the Gantt, task lists, timesheets and the task board, and it is used to build the task’s parent path (for example Phase 1 > Design > Wireframes) for sub-tasks. |
| `Krow__Project__c` | Project | Lookup(Klient Project) | The Klient Project this task belongs to. The task picks up the project’s owner, Account, Default Duration Scale, Default Scheduling Mode and currency. A sub-task without a project takes its parent’s; moving a top-level task moves its sub-tasks. |
| `Krow__Account__c` | Account | Lookup(Account) | The customer account for the task, filled from the project’s Account. A different account entered on a task is overwritten when the project’s Account or owner changes.<br>⚙ **Filled from the project’s Account; reset on all tasks when it changes** — [How it works](#calc-auto) |
| `Krow__Parent_Task__c` | Parent Task | Lookup(Klient Task) | The task directly above this one in the task hierarchy, normally set by indenting on the Gantt or by creating a sub-task. Parent and child must belong to the same Klient Project. Once a task has sub-tasks, its Start Date, Due Date, Duration and % Complete come from them, completing it completes them (unless Disable Task Auto-Completion is ticked in Klient Trigger Settings), and deleting it deletes them.<br>⚙ **Setting: Makes the parent’s dates, Duration and % Complete follow its sub-tasks** — [How it works](#calc-hier) |
| `Krow__Root__c` | Root | Lookup(Klient Task) | The top-level task of this task’s hierarchy; blank on top-level tasks. Do not edit it: it drives % Complete roll-ups, and the project’s % Complete averages only tasks with a blank Root.<br>⚙ **Set automatically from the task’s position in the hierarchy** — [How it works](#calc-hier) |
| `Krow__Description__c` | Description | Rich Text Area(32768) | A description of the task, as entered. It is copied when the project or task is cloned or created from a template. |
| `Krow__Proposed_Solution__c` | Proposed Solution | Rich Text Area(32768) | A description of the proposed solution for the task, as entered. Klient PSA does not use it in any calculation. |
| `Krow__Next_Step__c` | Next Step | Text(255) | The next action to be taken on this task, as entered (up to 255 characters). |
| `Krow__Details__c` | Details | Rich Text Area(32768) | Legacy field from the retired Jira integration. No longer used. |
| **Status & Progress** |  |  |  |
| `Krow__Status__c` | Status | Picklist | Values: Not Started (default), Scheduled, In Progress, Blocked, Priority, Completed, Canceled. Completed ticks Complete, sets % Complete to 100 and Completion Date to today, and completes open sub-tasks. Back to Not Started resets % Complete to 0; any other value unticks Complete. It also follows % Complete (above 0: In Progress; 100: Completed). Canceled tasks are never Overdue and, like Completed, are not in the project’s Open Tasks count.<br>⚙ **Setting: Kept in step with Complete, % Complete and Completion Date** — [How it works](#calc-status) |
| `Krow__Complete__c` | Complete | Checkbox | Ticked when the task is complete. Ticking it sets Status to Completed, % Complete to 100 and Completion Date to today, and completes open sub-tasks unless Disable Task Auto-Completion is ticked in Klient Trigger Settings. It is ticked automatically at Status Completed or % Complete 100, and unticked when Status changes to another value. Completed tasks are never Overdue and can be hidden from timesheets and the task planner by settings.<br>⚙ **Setting: Kept in step with Status and % Complete** — [How it works](#calc-status) |
| `Krow__Percent_Complete__c` | % Complete | Percent(3, 2) | How far the task has progressed (0-100%). Entered on tasks without sub-tasks; calculated on parent tasks and when Enable Task Completion from Checklists is ticked, so typed values are replaced there.<br>⚙ **Averaged from sub-tasks or from the checklist; changes Status** — [How it works](#calc-status) |
| `Krow__Completion_Date__c` | Completion Date | Date | The date the task was completed. Set to today when the task is completed, unless a date is already there; cleared when the task is reopened.<br>⚙ **Set to today on completion; cleared on reopening** — [How it works](#calc-status) |
| `Krow__Overdue__c` | Overdue | Formula (Checkbox) | Ticked when the task is past its Due Date and not complete. Canceled tasks and tasks without a Due Date are never overdue. Updates daily without a save.<br>⚙ **Formula: Due Date before today AND Complete not ticked AND Status not Canceled** |
| `Krow__Priority__c` | Priority | Picklist | The priority of the task: High, Normal (default) or Low. It is shown on the Gantt and copied when a project is cloned; it does not change any calculation. |
| `Krow__Task_Type__c` | Task Type | Picklist | A label for the kind of task: Time & Material, Fixed Fee or Milestone. It is for reporting only; it does not drive billing or milestone behaviour (use the Billable and Milestone? fields for that). |
| `Krow__Task_Health__c` | Task Health | Picklist | Your overall health rating for the task: Green, Amber or Red. It is set by hand (Klient PSA does not calculate it), drives the Task Health Indicator icon, and is captured in project snapshots. |
| `Krow__Task_Health_Indicator__c` | Task Health Indicator | Formula (Text) | Shows a green, amber or red status icon matching the Task Health value. Blank when Task Health is blank. To change it, change Task Health.<br>⚙ **Formula: green, amber or red icon for the Task Health value** |
| `Krow__Hours_Status_Act_vs_Est__c` | Hours Status (Act vs Est) | Picklist | Your rating of how actual hours compare with estimated hours: Green, Amber or Red. Set by hand; Klient PSA does not calculate it. It drives the Hours Status (Act vs Est) Indicator icon and is captured in project snapshots. |
| `Krow__Hours_Status_Act_vs_Est_Indicator__c` | Hours Status (Act vs Est) Indicator | Formula (Text) | Shows a green, amber or red icon matching Hours Status (Act vs Est). Blank when that field is blank; change Hours Status (Act vs Est) to change it.<br>⚙ **Formula: green, amber or red icon for the Hours Status (Act vs Est) value** |
| **Scheduling & Dates** |  |  |  |
| `Krow__Start_Date__c` | Start Date | Date | The date the task starts. Entered, or set by Klient PSA from the Due Date, by Gantt scheduling, and on parent tasks (earliest sub-task Start Date). It must not be after the Due Date.<br>⚙ **Set from Due Date and Duration, Gantt scheduling and sub-tasks; entered otherwise** — [How it works](#calc-dates) |
| `Krow__Due_Date__c` | Due Date | Date | The date the task is due. Entered, or calculated from Start Date + Duration in working days; on parent tasks, the latest sub-task Due Date. It cannot be earlier than the Start Date.<br>⚙ **Calculated from Start Date + Duration, and from sub-tasks; entered otherwise** — [How it works](#calc-dates) |
| `Krow__Duration__c` | Duration | Number(4, 2) | The task’s length in its Duration Scale unit. For Day, it is the working days from Start Date to Due Date, both included, and entering it moves the Due Date. For Hour and Minute it stays as entered.<br>⚙ **Working days between the dates (Day scale); entered for Hour/Minute** — [How it works](#calc-dates) |
| `Krow__Duration_Scale__c` | Duration Scale | Picklist | The unit of Duration: Day (default), Hour or Minute. New tasks take the project’s Default Duration Scale; sub-tasks always take their parent’s, and changing a parent’s scale changes its sub-tasks. Only Day calculates Duration and Due Date from the dates; with Hour or Minute, Duration stays as entered.<br>⚙ **Setting: Day works Duration out from the dates; Hour/Minute keep it as entered** — [How it works](#calc-dates) |
| `Krow__Start_Time__c` | Start Time | Text(8) | The time the task starts, in HH:MM AM/PM format (for example 09:00 AM). If Start Time and End Time are both blank they are set to 09:00 AM and 10:00 AM. It combines with Start Date into Task Start Date. |
| `Krow__End_Time__c` | End Time | Text(8) | The time the task ends on its Due Date, in HH:MM AM/PM format. If blank, it is set to one hour after Start Time (10:00 AM when both are blank). It combines with Due Date into Task Due Date and sets the end of calendar events. |
| `Krow__Include_Weekends__c` | Include Weekends | Checkbox | Tick if work on the task can happen on Saturdays and Sundays. Unticked (the default), weekends are skipped when Klient PSA counts Duration, works out the Due Date, spreads assignment hours across days and moves linked tasks. Ticked, every calendar day counts. Changing it recalculates Duration straight away. Holiday Dates are not skipped: a holiday counts as a working day for the task’s dates, whether or not a resource is assigned. Holidays only reduce the hours scheduled for the resources whose Work Schedule uses that Holiday Schedule.<br>⚙ **Setting: controls whether Saturdays and Sundays count as working days** — [How it works](#calc-dates) |
| `Krow__Planned_Start_Date__c` | Planned Start Date | Date | The task’s Start Date in the project’s current baseline. Blank for tasks added after the last baseline; compare it with Start Date to see slippage.<br>⚙ **Copied from Start Date when a baseline is saved with Set As Baseline ticked** — [How it works](#calc-dates) |
| `Krow__Planned_Due_Date__c` | Planned Due Date | Date | The task’s Due Date in the project’s current baseline. Blank for tasks added after the last baseline; compare it with Due Date to see slippage.<br>⚙ **Copied from Due Date when a baseline is saved with Set As Baseline ticked** — [How it works](#calc-dates) |
| `Krow__Constraint_Type__c` | Constraint Type | Picklist | How the Gantt may move this task when it reschedules linked tasks. As Soon As Possible (default) lets it move freely. The other values (As Late As Possible, Start No Earlier Than, Start No Later Than, Finish No Earlier Than, Finish No Later Than, Must Start On, Must Finish On) tie it to the Task Constraint Date. Only the Gantt’s automatic scheduling applies it; saves from other screens do not.<br>⚙ **Setting: Applied by Gantt automatic scheduling, with Task Constraint Date** — [How it works](#calc-dates) |
| `Krow__Task_Constraint_Date__c` | Task Constraint Date | Date/Time | The date the Constraint Type refers to. The Gantt fills it with the task’s start or end date if you pick a date-based Constraint Type without entering one. Blank means As Soon As Possible. |
| `Krow__Scheduling_Mode__c` | Scheduling Mode | Picklist | How Klient PSA spreads assignment hours across the task’s days: Normal, Fixed Duration, Fixed Effort, % Actual Workday or Manual. A new task takes the project’s Default Scheduling Mode (Normal if blank). Manual is allowed only when the project’s Default Scheduling Mode is Manual, and then every task must stay Manual. Manual cannot be combined with Split Across Team or Schedule All Resource, which take priority over the mode.<br>⚙ **Setting: controls how assignment hours are spread; defaults from the project** — [How it works](#calc-sched) |
| `Krow__Relative_Start_Days__c` | Relative Start Days | Number(3, 0) | Template tasks only: when a project is created from the template, the task starts this many working days after the Project Start Date. Calendar days count only when the project’s Include Weekend and the task’s Include Weekends are both ticked. |
| `Krow__Predecessor_Tasks_Name__c` | Predecessor | Long Text Area(32768) | Read-only list of the tasks this task depends on. Add or remove predecessors with Task Links or on the Gantt, not by editing this field.<br>⚙ **Filled with predecessor task names when Task Links are added or removed** — [How it works](#calc-auto) |
| `Krow__Create_Event__c` | Create Event | Checkbox | Tick to have Klient PSA create Salesforce calendar events for the task: one set per assigned user, or for the task owner if nobody is assigned. Events are rebuilt when dates, times, owner or assignments change, and removed when you untick the box or delete the task. The task needs a Start Date or a Due Date.<br>⚙ **Setting: Creates and maintains calendar events for the task’s assigned users** — [How it works](#calc-auto) |
| `Krow__Task_Start_Date__c` | Task Start Date | Date/Time | The task’s start as a date and time: Start Date at Start Time. If a screen or integration changes it directly, Start Date is updated to match.<br>⚙ **Calculated: Start Date + Start Time** — [How it works](#calc-dates) |
| `Krow__Task_Due_Date__c` | Task Due Date | Date/Time | The task’s end as a date and time: Due Date at End Time. If a screen or integration changes it directly, Due Date is updated to match.<br>⚙ **Calculated: Due Date + End Time** — [How it works](#calc-dates) |
| `Krow__Total_Duration__c` | Total Duration | Number(16, 2) | The task’s length in its Duration Scale unit. Equals Duration, except on Hour or Minute parent tasks, where it adds the Total Duration of all sub-tasks. Do not edit it.<br>⚙ **Equals Duration; Hour/Minute parents add their sub-tasks** — [How it works](#calc-dates) |
| **Hours & Time Tracking** |  |  |  |
| `Krow__Estimated_Hours__c` | Estimated Hours | Number(16, 2) | The hours you expect the task to take. Drives Fixed Effort scheduling and the hours-remaining fields. With Roll-Up Estimated Hours ticked, a parent’s typed value is replaced by its sub-tasks’ total.<br>⚙ **Summed from sub-tasks when Roll-Up Estimated Hours is ticked; entered otherwise** — [How it works](#calc-sched) |
| `Krow__Scheduled_Hours__c` | Scheduled Hours | Roll-Up Summary (SUM Task Assignment) | The total hours assigned on this task: the Hour of all its Task Assignments. Updates as soon as an assignment changes. Sub-tasks are not included.<br>⚙ **Roll-up: SUM of Task Assignment Hour** — [How it works](#calc-sched) |
| `Krow__Billable_Hours__c` | Billable Hours Approved | Number(16, 2) | Billable hours from approved time logged on this task. Submitted, rejected and recalled time is left out, as is sub-task time.<br>⚙ **Calculated from approved billable time entries** — [How it works](#calc-time) |
| `Krow__Non_Billable_Hours__c` | Non-Billable Hours | Number(16, 2) | Non-billable hours from approved time logged on this task. Unapproved time and sub-task time are left out.<br>⚙ **Calculated from approved non-billable time entries** — [How it works](#calc-time) |
| `Krow__Total_Hours__c` | Hours Approved | Formula (Number) | All approved hours logged against this task: Billable Hours Approved + Non-Billable Hours. Blank values count as zero.<br>⚙ **Formula: Billable Hours Approved + Non-Billable Hours** |
| `Krow__Total_Hours_Logged__c` | Hours Logged | Number(16, 2) | Every hour logged on this task, billable or not, whatever its approval status; rejected time counts until the entry is changed or deleted. Sub-task time is not included.<br>⚙ **Calculated from all time entries, any approval status** — [How it works](#calc-time) |
| `Krow__Total_Hours_Billable_Logged__c` | Billable Hours Logged | Number(16, 2) | All billable time logged on this task, whatever its approval status (submitted, rejected and recalled included). Sub-task time is not included.<br>⚙ **Calculated from billable time entries, any approval status** — [How it works](#calc-time) |
| `Krow__Estimated_Time_to_Complete__c` | Estimated Hours to Complete | Number(16, 2) | Your own estimate of the hours still needed to finish the task, entered by hand; Klient PSA never calculates it. It adds up into the project’s Estimated Hours To Complete and into EAC Hours (ETC). Set it to 0 when the task is finished. |
| `Krow__Percent_Hours_Spent__c` | % Hours Spent | Formula (Percent) | Share of the estimate used so far, counting all logged time (unapproved and rejected included). Can go above 100%. Needs an Estimated Hours value.<br>⚙ **Formula: Hours Logged / Estimated Hours** |
| `Krow__Hours_Remaining_Task__c` | Hours Remaining (Logged) | Formula (Number) | Assigned hours not yet used. Hours Logged includes unapproved and rejected time; negative when more is logged than scheduled.<br>⚙ **Formula: Scheduled Hours - Hours Logged** |
| `Krow__Hours_Remaining_Billable__c` | Hours Remaining (Billable) | Formula (Number) | Scheduled hours not yet logged as billable (any approval status). Always 0 when Billable is unticked; negative when billable time passes the schedule.<br>⚙ **Formula: if Billable, Scheduled Hours - Billable Hours Logged; otherwise 0** |
| `Krow__Hours_Remaining_Estimated__c` | Hours Remaining (Estimated) | Formula (Number) | Estimate not yet used, counting all logged time; negative when the estimate is overrun. Not the same as the hand-entered Estimated Hours to Complete.<br>⚙ **Formula: Estimated Hours - Hours Logged** |
| `Krow__Hours_Remaining_Forecasted__c` | Hours Remaining (Forecasted) | Formula (Number) | Forecast of the hours still needed, projected from % Complete. At 0% it uses Estimated Hours and never goes below 0; above 0% with no hours logged it shows 0.<br>⚙ **Formula: (Hours Logged ÷ % Complete) − Hours Logged; at 0%: Estimated Hours − Hours Logged (min 0)** |
| `Krow__Hours_Remaining_Billable_Forecasted__c` | Hours Remaining Billable (Forecasted) | Formula (Number) | Forecast of billable hours still needed, projected from % Complete. At 0% it uses the full Estimated Hours and never goes below 0.<br>⚙ **Formula: Billable Hours Logged ÷ % Complete − Billable Hours Logged; at 0%: Estimated Hours − Billable Hours Logged** |
| `Krow__EAC_forecasted__c` | EAC Hours (%Complete) | Formula (Number) | Forecast of the total hours logged at the finish: Hours Logged ÷ % Complete, or at 0% the larger of Estimated Hours and Hours Logged.<br>⚙ **Formula: Hours Remaining (Forecasted) + Hours Logged** |
| `Krow__EAC_Hours_ETC__c` | EAC Hours (ETC) | Formula (Number) | Forecast of total billable hours at the finish, from your Estimated Hours to Complete. Keep that value current (0 when finished) or this overstates the total.<br>⚙ **Formula: Billable Hours Logged + Estimated Hours to Complete** |
| `Krow__Act_vs_Est_Hours__c` | Act vs Est Hours | Formula (Number) | Approved hours against the estimate: positive means over the estimate, negative means estimate left. Unapproved time does not count.<br>⚙ **Formula: Hours Approved − Estimated Hours** |
| `Krow__Est_vs_Sch_Hours__c` | Est vs Sch Hours | Formula (Number) | Estimated hours not yet scheduled (positive) or scheduled beyond the estimate (negative). Same result as Variance.<br>⚙ **Formula: Estimated Hours − Scheduled Hours** |
| `Krow__Variance__c` | Variance | Formula (Number) | Estimated hours not yet scheduled (positive) or scheduled beyond the estimate (negative). Same result as Est vs Sch Hours.<br>⚙ **Formula: Estimated Hours − Scheduled Hours** |
| `Krow__Close_Time_Entry__c` | Close Time Entry | Checkbox | Tick to stop time being logged on this task. It is then left out of My Timesheets, the mobile timesheet, mass timesheet entry and the Jira time app, and a timesheet with a line on it cannot be submitted (’You cannot save this Timesheet because the selected Klient Task is closed for time entry.’). Time already logged is kept. Never ticked automatically; time can also be closed for a whole project or one assignment.<br>⚙ **Setting: controls whether time can be logged and submitted on this task** — [How it works](#calc-time) |
| **Sub-Task Rollup Hours** |  |  |  |
| `Krow__Billable_Hours_Logged_from_Subtasks__c` | Billable Hours Logged from Subtasks | Number(16, 2) | Billable hours logged on all subtasks below this task, at every level, any approval status. The task’s own time is not included; 0 without subtasks.<br>⚙ **Calculated: sum of subtasks’ Billable Hours Logged** — [How it works](#calc-sub) |
| `Krow__Billable_Hours_Logged_including_Subtasks__c` | Billable Hours Logged including Subtasks | Formula (Number) | Billable hours logged on this task and on all of its subtasks: Billable Hours Logged + Billable Hours Logged from Subtasks.<br>⚙ **Formula: Billable Hours Logged + Billable Hours Logged from Subtasks** |
| `Krow__Total_Estimated_Hours_From_Sub_Tasks__c` | Total Estimated Hours from Subtasks | Number(16, 2) | Estimated Hours of all subtasks below this task, at every level. The task’s own estimate is not included; 0 without subtasks.<br>⚙ **Calculated: sum of subtasks’ Estimated Hours** — [How it works](#calc-sub) |
| `Krow__Total_Estimated_Hours_Including_Sub_Task__c` | Total Estimated Hours Including Subtasks | Formula (Number) | This task’s Estimated Hours plus its subtasks’. With Roll-Up Estimated Hours ticked, a parent’s own Estimated Hours already holds its subtasks’ total.<br>⚙ **Formula: Estimated Hours + Total Estimated Hours from Subtasks** |
| `Krow__Sub_Tasks_Scheduled_Hours__c` | Total Scheduled Hours from Subtasks | Number(16, 2) | Scheduled Hours of all subtasks below this task, at every level. The task’s own Scheduled Hours are not included; 0 without subtasks.<br>⚙ **Calculated: sum of subtasks’ Scheduled Hours** — [How it works](#calc-sub) |
| `Krow__Total_Scheduled_Hours_Incl_Sub_Tasks__c` | Total Scheduled Hours including Subtasks | Formula (Number) | Scheduled hours for this task and all of its subtasks: Scheduled Hours + Total Scheduled Hours from Subtasks.<br>⚙ **Formula: Scheduled Hours + Total Scheduled Hours from Subtasks** |
| `Krow__Sub_Tasks_Total_Hours__c` | Total Hours Approved from Subtasks | Number(16, 2) | Approved hours, billable and non-billable, on all subtasks below this task, at every level. The task’s own time is not included.<br>⚙ **Calculated: sum of subtasks’ approved hours** — [How it works](#calc-sub) |
| `Krow__Sub_Tasks_Total_Logged_Hours__c` | Total Hours Logged from Subtasks | Number(16, 2) | Hours logged on all subtasks below this task, at every level, approved or not. The task’s own time is not included.<br>⚙ **Calculated: sum of subtasks’ Hours Logged** — [How it works](#calc-sub) |
| `Krow__Total_Hours_Including_Sub_Tasks__c` | Total Hours Approved including Subtasks | Formula (Number) | Approved hours on this task and all of its subtasks: Hours Approved + Total Hours Approved from Subtasks. Billable and non-billable approved time both count.<br>⚙ **Formula: Hours Approved + Total Hours Approved from Subtasks** |
| `Krow__Total_Logged_Hours_Including_Sub_Tasks__c` | Total Hours Logged including Subtasks | Formula (Number) | Hours logged on this task and all of its subtasks, whether approved or not: Hours Logged + Total Hours Logged from Subtasks.<br>⚙ **Formula: Hours Logged + Total Hours Logged from Subtasks** |
| `Krow__Total_Billable_Hours_including_sub_tasks__c` | Total Billable Hrs Approved inc. Sub | Formula (Number) | Approved billable hours on this task and all of its subtasks: Billable Hours Approved + Total Billable Hrs Approved from Sub.<br>⚙ **Formula: Billable Hours Approved + Total Billable Hrs Approved from Sub** |
| `Krow__Total_Billable_Hours_Sub_Tasks__c` | Total Billable Hrs Approved from Sub | Number(16, 2) | Approved billable hours on all subtasks below this task, at every level. The task’s own time is not included.<br>⚙ **Calculated: sum of subtasks’ Billable Hours Approved** — [How it works](#calc-sub) |
| **Financial & Billing** |  |  |  |
| `Krow__Scheduled_Cost_Variance__c` | Scheduled Cost Variance | Roll-Up Summary (SUM Task Assignment) | Estimated cost minus scheduled cost across this task’s assignments (Estimated Hours × Cost Rate minus scheduled hours × Cost Rate). Positive means less is scheduled than estimated.<br>⚙ **Roll-up: SUM of Task Assignment Scheduled Cost Variance (Rejected excluded)** — [How it works](#calc-assign) |
| `Krow__Scheduled_Revenue_Variance__c` | Scheduled Revenue Variance | Roll-Up Summary (SUM Task Assignment) | Estimated revenue minus scheduled revenue across this task’s billable assignments. Positive means less is scheduled than estimated. Unticking Billable on the task drops every assignment out.<br>⚙ **Roll-up: SUM of billable Task Assignment Scheduled Revenue Variance** — [How it works](#calc-assign) |
| `Krow__Billable__c` | Billable | Checkbox | Marks the task as billable work. Unticked by default; ticked automatically only for tasks created from the Project Board or task list on a billable project. It is copied to every Task Assignment on the task. Unticking it sets Expected Revenue to 0. With Bottom-Up Planning only billable tasks get Expected Revenue; with Rollup Task Budgets only billable tasks add up into the project’s Expected Revenue. Revenue roll-ups count billable work only.<br>⚙ **Setting: Drives Expected Revenue, assignment billability and revenue roll-ups** — [How it works](#calc-money) |
| `Krow__Task_Rate__c` | Task Rate | Currency(16, 2) | An optional bill rate for all work on this task. When filled, it overrides the resource’s usual rate (project assignment Bill Rate, date-based rate or rate card) on the task’s assignments and time. Changing it re-rates the task’s existing assignments and time entries; clearing it puts them back to normal rates.<br>⚙ **Setting: When filled, overrides the resource bill rate on this task** — [How it works](#calc-money) |
| `Krow__Expected_Revenue__c` | Expected Revenue | Currency(16, 2) | The revenue expected from this task. Entered, but calculated and overwritten on projects with Bottom-Up Planning. Unticking Billable always resets it to 0.<br>⚙ **Calculated when the project has Bottom-Up Planning; entered otherwise** — [How it works](#calc-money) |
| `Krow__Expected_Revenue_From_Sub_Tasks__c` | Expected Revenue from Subtasks | Currency(16, 2) | Expected Revenue of all subtasks below this task, at every level, billable or not. The task’s own Expected Revenue is not included.<br>⚙ **Calculated: sum of Expected Revenue of all subtasks at every level** — [How it works](#calc-sub) |
| `Krow__Expected_Revenue_Including_Sub_Tasks__c` | Expected Revenue Including Subtasks | Formula (Currency) | This task’s own Expected Revenue plus the Expected Revenue of all its subtasks, at every level. Blank values count as zero.<br>⚙ **Formula: Expected Revenue + Expected Revenue from Subtasks** |
| `Krow__Actual_Cost_Task__c` | Actual Cost | Currency(16, 2) | A cost amount you can enter by hand. Klient PSA does not fill it in or update it from timesheets. For the cost of approved time use Total Cost Amount; for all logged time use Logged Cost. |
| `Krow__Budgeted_Cost_Task__c` | Budgeted Cost | Currency(16, 2) | The planned cost of this task. Entered, but calculated from the assignments (hours × cost rate) and overwritten on projects with Bottom-Up Planning. It adds up into parent and project totals.<br>⚙ **Calculated when Bottom-Up Planning is ticked on the project; entered otherwise** — [How it works](#calc-money) |
| `Krow__Budgeted_Cost_From_Sub_Tasks__c` | Budgeted Cost from Subtasks | Currency(16, 2) | The total Budgeted Cost of every subtask below this task, at all levels. It does not include this task’s own Budgeted Cost. Klient PSA recalculates it automatically. Defaults to 0.<br>⚙ **Calculated: sum of Budgeted Cost of all subtasks at every level** — [How it works](#calc-sub) |
| `Krow__Budgeted_Cost_Including_Sub_Tasks__c` | Budgeted Cost Including Subtasks | Formula (Currency) | This task’s own Budgeted Cost plus the Budgeted Cost of all its subtasks, at every level. Blank values count as zero.<br>⚙ **Formula: Budgeted Cost + Budgeted Cost from Subtasks** |
| `Krow__Estimated_Cost_at_Completion__c` | Scheduled Cost | Currency(16, 2) | The cost of the work planned on this task: each assignment’s hours × Cost Rate, added up, billable or not. It adds up into the project’s Scheduled Cost.<br>⚙ **Calculated: sum of assignment Hour × Cost Rate** — [How it works](#calc-money) |
| `Krow__Estimated_Revenue_At_Completion__c` | Scheduled Revenue | Currency(16, 2) | The revenue of the work planned on this task: each assignment’s hours × Bill Rate, added up. 0 when the task is not Billable. It adds up into the project’s Scheduled Revenue.<br>⚙ **Calculated: sum of assignment Hour × Bill Rate (Billable tasks only)** — [How it works](#calc-money) |
| `Krow__Billable_Amount_Logged__c` | Billable Amount (Logged) | Currency(16, 2) | Billable value (hours × bill rate) of all time logged on this task, whatever its approval status. For approved time only, use Total Billable Amount.<br>⚙ **Calculated from billable logged time, any approval status** — [How it works](#calc-money) |
| `Krow__Total_Billable_Amount__c` | Total Billable Amount | Currency(16, 2) | Billable value (hours × bill rate) of approved billable time on this task only; subtasks are added in Total Billable Amount Including Subtasks.<br>⚙ **Calculated from approved billable time** — [How it works](#calc-money) |
| `Krow__Total_Billable_Amount_Incl_Sub_Tasks__c` | Total Billable Amount Including Subtasks | Formula (Currency) | The billable value of approved time on this task and all its subtasks, at every level. Blank values count as zero.<br>⚙ **Formula: Total Billable Amount + Total Billable Amount from Subtasks** |
| `Krow__Total_Billable_Amount_Sub_Tasks__c` | Total Billable Amount from Subtasks | Currency(16, 2) | Billable value of approved time on all subtasks below this task, at every level. The task’s own amount is not included.<br>⚙ **Calculated: sum of Total Billable Amount of all subtasks at every level** — [How it works](#calc-sub) |
| `Krow__Total_Non_Billable_Amount__c` | Total Non-Billable Amount | Currency(16, 2) | Approved non-billable time on this task valued at bill rate: what it would have been worth if billed. It is not a cost figure.<br>⚙ **Calculated from approved non-billable time × bill rate** — [How it works](#calc-money) |
| `Krow__Total_Cost_Amount__c` | Total Cost Amount | Currency(16, 2) | Actual cost of this task: approved time × cost rate (billable or not) plus its Fixed Cost Amount. Subtasks are not included.<br>⚙ **Calculated: cost of approved time + Fixed Cost Amount** — [How it works](#calc-money) |
| `Krow__Total_Cost_Amount_Incl_Sub_Tasks__c` | Total Cost Amount from Subtasks | Formula (Currency) | Despite its label, this is the combined figure: this task’s Total Cost Amount plus that of all its subtasks. Blank values count as zero.<br>⚙ **Formula: Total Cost Amount + Total Cost Amount Including Subtasks (the subtasks-only field)** |
| `Krow__Total_Cost_Amount_Sub_Tasks__c` | Total Cost Amount Including Subtasks | Currency(16, 2) | Despite its label, this is the subtasks-only figure: the Total Cost Amount of all subtasks at every level. The combined figure is Total Cost Amount from Subtasks.<br>⚙ **Calculated: sum of Total Cost Amount of all subtasks at every level** — [How it works](#calc-sub) |
| `Krow__Act_vs_Est_Budget__c` | Act vs Est Budget | Formula (Currency) | Billable value of approved time minus Budgeted Cost, this task only: billed value against cost, not cost against cost. Negative means less billed than budgeted.<br>⚙ **Formula: Total Billable Amount − Budgeted Cost** |
| `Krow__Logged_Cost__c` | Logged Cost | Roll-Up Summary (SUM Task Assignment) | Cost of all time logged on this task, any approval status, at each assignment’s current Cost Rate. It can differ from Total Cost Amount, which uses approved time at the timesheet rate.<br>⚙ **Roll-up: SUM of Task Assignment Logged Cost** — [How it works](#calc-assign) |
| `Krow__Logged_Revenue__c` | Logged Revenue | Roll-Up Summary (SUM Task Assignment) | Revenue from billable time logged on this task, any approval status, at each billable assignment’s current Bill Rate. Non-billable time is left out.<br>⚙ **Roll-up: SUM of billable Task Assignment Logged Revenue** — [How it works](#calc-assign) |
| `Krow__Scheduled_Cost_at_Completion__c` | Scheduled Cost at Completion | Roll-Up Summary (SUM Task Assignment) | Forecast total cost: logged plus remaining scheduled cost. It always works out to scheduled hours × Cost Rate, so it does not grow when the task runs over.<br>⚙ **Roll-up: SUM of Task Assignment Remaining Scheduled Cost + Logged Cost** — [How it works](#calc-assign) |
| `Krow__Scheduled_Revenue_at_Completion__c` | Scheduled Revenue at Completion | Roll-Up Summary (SUM Task Assignment) | Forecast total revenue on billable assignments: logged plus remaining. It works out to scheduled hours × Bill Rate.<br>⚙ **Roll-up: SUM of billable Task Assignment Remaining Scheduled Revenue + Logged Revenue** — [How it works](#calc-assign) |
| `Krow__Remaining_Scheduled_Cost__c` | Remaining Scheduled Cost | Roll-Up Summary (SUM Task Assignment) | Cost of scheduled time not yet logged (billable and non-billable time are both subtracted). Negative when more is logged than scheduled.<br>⚙ **Roll-up: SUM of (Total Schedule Hours − Total Hours(Logged)) × Cost Rate** — [How it works](#calc-assign) |
| `Krow__Remaining_Scheduled_Revenue__c` | Remaining Scheduled Revenue | Roll-Up Summary (SUM Task Assignment) | Revenue of scheduled time not yet logged as billable, on billable assignments. Non-billable time does not reduce it; negative when billable time passes the schedule.<br>⚙ **Roll-up: SUM of (Total Schedule Hours − Billable Hours(Logged)) × Bill Rate** — [How it works](#calc-assign) |
| **Milestone & Fixed Fee** |  |  |  |
| `Krow__Milestone__c` | Milestone? | Checkbox | Tick to make the task a milestone. Once its Status is Completed and Invoiced? is unticked, milestone invoicing bills its Milestone Payment (or Milestone % Payment of the project’s Expected Revenue). Its Duration is set to 1 day (0 with Enable Point-in-Time Milestones in Klient Configuration) and Due Date to Start Date. Billable milestones forecast their payment by Due Date and, with Create Contract on the project, create contract lines.<br>⚙ **Setting: controls milestone invoicing, forecasting, Duration, contract lines and timesheet lists** — [How it works](#calc-milestone) |
| `Krow__Milestone_Payment__c` | Milestone Payment | Currency(16, 2) | The fixed amount to invoice for this milestone (Milestone? ticked), billed once its Status is Completed. It drives the milestone’s forecast revenue and, under Bottom-Up Planning, a billable milestone’s Expected Revenue. |
| `Krow__Milestone_Percent_Payment__c` | Milestone % Payment | Percent(3, 0) | The milestone payment as a whole-number percentage of the project’s Expected Revenue (25 = 25%), billed once the milestone is Completed. Ignored when Milestone Payment is filled; nothing is billed if Expected Revenue is blank or 0. |
| `Krow__Milestone_Completion_Percent__c` | Milestone Completion % | Percent(5, 2) | How far along this milestone is, entered by hand. When the project’s Completion % Method is Milestone, the project’s % Complete is the average of this value across its milestone tasks (blank counts as 0). |
| `Krow__Milestone_Cost_Amount__c` | Fixed Cost Amount | Currency(18, 2) | A one-off fixed cost for this task, entered by hand and meant for milestones. It is added to the task’s Total Cost Amount and, for milestones, to the project’s Fixed Cost Amount and forecast cost. |
| `Krow__Invoiced__c` | Invoiced? | Checkbox | Ticked automatically when this milestone’s payment is put on an invoice; unticked if that line is excluded or deleted, or the invoice is deleted. While ticked, later invoice runs skip it.<br>⚙ **Set by invoice generation** — [How it works](#calc-milestone) |
| **Assignment & Resource** |  |  |  |
| `Krow__Task_Assignment_Owner__c` | Task Assignment Owner | Lookup(Project Resource) | The Project Resource accountable for this task, from the Task Assignment with Owner ticked; that resource’s user becomes the task owner. Cleared when no assignment is Owner.<br>⚙ **Set from the Task Assignment with Owner ticked** — [How it works](#calc-auto) |
| `Krow__Assigned_By__c` | Assigned By | Lookup(User) | The user who assigned the task: the creating user, or whoever sets the owning assignment. Blank means the task counts as unassigned in the Un-Assigned Task filter and the Task Planner.<br>⚙ **Set automatically on create and on assignment** — [How it works](#calc-auto) |
| `Krow__Number_of_Resources__c` | Number of Resources | Number(18, 0) | For information only: the number of resources this task needs, as entered. It is shown as a Gantt column and copied when tasks are cloned, created from templates or repeated. Klient PSA does not use it to create assignments or split hours. |
| `Krow__Role__c` | Role | Lookup(Project Role) | The Project Role this task needs, as entered. Resource searches for the task are pre-filtered by this role (with the task’s required skills). Copied to cloned, template and recurring tasks; snapshots use it as the task’s role. |
| `Krow__Schedule_All_Resource__c` | Schedule All Resource | Checkbox | When ticked, every resource assigned to the task is scheduled for the task’s full Estimated Hours, not a share: each new assignment with blank hours gets Hour = Estimated Hours at 100% of work schedule. When Estimated Hours change, unallocated hours are shared across assignments with blank hours. It overrides the Scheduling Mode; Split Across Team wins if both are ticked. Default: unticked.<br>⚙ **Setting: Gives each assignment the task’s full Estimated Hours** — [How it works](#calc-sched) |
| `Krow__Split_Across_Team__c` | Split Across Team | Checkbox | When ticked, the task’s Estimated Hours are split equally between all assigned resources. Every assignment’s Hour is reset to Estimated Hours ÷ number of assignments when resources are added or Estimated Hours change (not in Manual mode). Budgeted Cost and Expected Revenue use each equal share. It takes priority over Schedule All Resource and the Scheduling Mode. Default: unticked.<br>⚙ **Setting: Splits Estimated Hours equally across assignments** — [How it works](#calc-sched) |
| **Project Context** |  |  |  |
| `Krow__Project_Owner__c` | Project Owner | Lookup(User) | The owner of the task’s Klient Project, copied on save and updated on all tasks when the project owner changes (not when the project is owned by a queue).<br>⚙ **Copied from the project owner** — [How it works](#calc-auto) |
| `Krow__Project_Status__c` | Project Status | Formula (Text) | The Project Status of the task’s Klient Project; blank without a project. Only tasks of In Progress or At Risk projects count in the overdue-tasks count.<br>⚙ **Formula: the project’s Project Status** |
| `Krow__Project_Archived__c` | Project Archived | Formula (Checkbox) | Ticked when the task’s Klient Project is archived. Such tasks are left out of task boards, task lists and the overdue-tasks count.<br>⚙ **Formula: the project’s Archived checkbox** |
| `Krow__Project_Phase__c` | Project Phase | Checkbox | Ticked automatically while the task has child tasks; setting it by hand gives an error. Dependency links to or from a parent task are ignored when the Gantt reschedules.<br>⚙ **Set automatically when the task has child tasks** — [How it works](#calc-hier) |
| `Krow__Project_Task_Order__c` | Project Task Order | Number(18, 0) | Sequence number of the task in the project’s task list, following the sections and the tasks in each. Renumbered automatically when tasks move; use it to sort reports.<br>⚙ **Renumbered when tasks move between sections** — [How it works](#calc-auto) |
| `Krow__Section__c` | Section | Text(250) | Legacy field. Not used by Klient PSA; a task’s section comes from its Task Section records. |
| `Krow__Sprint__c` | Sprint | Picklist | The sprint this task belongs to, chosen from the numbers 0 to 25. You can use it to group and filter tasks on the project task board, in My Work and in the Gantt chart. |
| `Krow__Visibility__c` | Visibility | Picklist | Controls who can see the task outside your internal team. Values:<br>- All (default): visible to everyone.<br>- Customer: visible to everyone, including guest (unauthenticated site) users.<br>- Internal: hidden from guest users, and left out of the task lists and the task completion figures in the Project Status Report.<br>Guest users see tasks set to All, Customer or blank.<br>⚙ **Setting: Internal hides the task from guest users and the Project Status Report** |
| `Krow__Parent_Track__c` | Parent Track | Text(255) | Record IDs of all tasks above this one, from the top-level task down to the parent, comma-separated. Blank on top-level tasks. Do not edit it.<br>⚙ **Built from the parent task chain** — [How it works](#calc-hier) |
| `Krow__Parent_Name_Track__c` | Parent Name Track | Text(255) | Names of the tasks above this one, from the parent up to the top-level task, separated by ’ < ’. Blank on top-level tasks; handy in list views and reports.<br>⚙ **Built from the parent task names** — [How it works](#calc-hier) |
| **Checklist, Related Records & Templates** |  |  |  |
| `Krow__Related_To_ID__c` | Related To ID | Text(18) | The ID of the record the linked standard Salesforce Task is related to. Filled only when Sync SFDC Task With Klient is ticked in Klient Configuration.<br>⚙ **Filled by the Sync SFDC Task With Klient setting** — [How it works](#calc-auto) |
| `Krow__Related_To_Name__c` | Related To Name | Text(80) | The name of the record the linked standard Salesforce Task is related to (the Case Number for a Case). Filled only by the Sync SFDC Task With Klient setting.<br>⚙ **Filled by the Sync SFDC Task With Klient setting** — [How it works](#calc-auto) |
| `Krow__Template_Project__c` | Template Project | Formula (Checkbox) | Ticked when the task’s project is a template. Such tasks are left out of task boards, task lists, the overdue-tasks count and the timesheet task picker.<br>⚙ **Formula: Project Template OR Public Project Template OR Task Template ticked on the project** |
| `Krow__Enable_Completion_From_Checklist__c` | Enable Task Completion from Checklists | Checkbox | Ticked by default. When ticked, % Complete is recalculated each time a checklist item is added, removed or ticked (completed items ÷ total items × 100), so the task is completed when every item is. When unticked, checklist items do not change % Complete. Ticking it takes effect at the next checklist change. Copied to cloned, template and recurring tasks.<br>⚙ **Setting: When ticked, % Complete follows the checklist** — [How it works](#calc-status) |
| `Krow__Issue__c` | Issue | Lookup(Issue) | The Issue this task was raised to resolve, as entered. The task then appears in the Issue’s Klient Tasks related list. Klient PSA does not fill it in automatically. |
| `Krow__Related_To__c` | Related To | Formula (Text) | A link to the record a standard Salesforce Task was related to, filled only on Klient Tasks created by the Salesforce Task sync.<br>⚙ **Formula: link to Related To ID, labelled with Related To Name** |
| `Krow__IsRecurrenceTask__c` | Recurrence Task | Checkbox | Ticked automatically on each occurrence generated from a recurring task (not on the original). Informational only; useful for filtering reports.<br>⚙ **Set automatically on tasks generated by the recurring-task feature** — [How it works](#calc-auto) |
| `Krow__Template_Task__c` | Template Task | Lookup(Klient Task) | The task this one was copied from, filled when a project, template or task is cloned and used to copy owner, assignees, checklist and links. Cleared if the source is deleted.<br>⚙ **Set when a task is created by cloning a project, template or task** — [How it works](#calc-auto) |
| **AI Agent** |  |  |  |
| `Krow__Agent_Instructions__c` | Agent Instructions | Long Text Area(32768) | Plain-English rules a Klient AI agent follows when working on this task. Wrap them in the agent’s block (for example TOUCHY1: { ... }). The first level with rules wins: this task, then the project, then the agent’s Project Resource. |
| **Integration Fields** |  |  |  |
| `Krow__Intacct_Record_Number__c` | Intacct Record Number | Text(30) | Sage Intacct’s record number for this task, written back after the first sync and used to update the same Intacct task later. Do not edit it.<br>⚙ **Written back by the Sage Intacct task sync** — [How it works](#calc-int) |
| `Krow__Intacct_Utilized__c` | Intacct Utilized? | Checkbox | Sent to Sage Intacct as the task’s Utilized setting; no effect inside Klient PSA. Changing it on a task already in Intacct marks it to be re-sent on the next sync. Default: unticked. |
| `Krow__Item_Id__c` | Item Id | Picklist | The Sage Intacct item ID sent for this billable task and its vendor bill lines; blank uses the Default Item Id in the Intacct Integration settings. Edit the picklist values (310, 320, 330 out of the box) to match your Intacct items. |
| `Krow__Enable_Time_Entry_in_Jira__c` | Enable Time Entry in Jira | Checkbox | Makes the task available in the Klient Jira Time Tracker app. It applies only when Enable Sync for Jira Time Tracker App is ticked in Klient Configuration: the app then offers only tasks with this box ticked (and time entry not closed). Otherwise the app shows the user’s assigned tasks. New tasks inherit it from the project, and ticking it on a project ticks it on all its tasks.<br>⚙ **Setting: controls which tasks the Jira Time Tracker app offers; defaults from the project** — [How it works](#calc-int) |
| `Krow__Class__c` | Class | Text(255) | The Sage Intacct class ID for this task, sent to Intacct as the task’s class when the task is synced. Leave blank if you do not use classes in Intacct. Changing it on a task already in Intacct marks the task to be re-sent on the next sync. |
| `Krow__Sync_Message__c` | Sync Message | Text Area(255) | The error returned when this task could not be sent to Accounting Seed. Not used by Sage Intacct, which uses Sync Result.<br>⚙ **Written by the Accounting Seed task sync when it fails** — [How it works](#calc-int) |
| `Krow__Account_Code_Mapping__c` | Account Code Mapping | Lookup(Account Code Mapping) | The accounting item/account code for billing this task in QuickBooks or Sage Intacct. Invoice line items for the task without their own Account Code Mapping take this one and are posted with its Account Code. |
| `Krow__External_Task_ID__c` | External Task ID | Text(255) (External ID) | An ID for this task from another system, usually filled by data migration or an integration. As an External ID it can match records on import or upsert. Klient PSA does not set it or require it to be unique. |
| `Krow__Create_Task_In_Jira__c` | Create Task In Jira | Checkbox | Used only with the Klient Jira Sync add-on: ticking it, when the task is created or later, creates the task as an issue in Jira. Saving it ticked needs Enable Jira Integration on. Not used by Klient PSA on its own. |
| `Krow__Jira_Task_Id__c` | Jira Task Id | Text(10) | The ID of the Jira issue linked to this task. The Klient Jira Sync add-on fills it when it imports the issue or creates it in Jira; otherwise it is only filled on older records or if you enter it. The Jira Time Tracker app receives it with each task it lists. |
| `Krow__Intacct_Task_Id__c` | Intacct Task Id | Text(30) | The task’s ID in Sage Intacct, written back after the first sync. While blank, the next sync creates the task in Intacct; once filled, syncs update it. Also sent with its time and billing lines.<br>⚙ **Written back by the Sage Intacct task sync** — [How it works](#calc-int) |
| `Krow__Accounting_seed_Id__c` | Accounting seed Id | Text(18) | The ID of the matching Accounting Seed Project Task, written back on the first sync. Later saves update that record, and billing lines for the task link to it.<br>⚙ **Written back by the Accounting Seed task sync** — [How it works](#calc-int) |
| `Krow__SFDC_TaskId__c` | SFDC_TaskId | Text(18) | The ID of the standard Salesforce Task linked to this Klient Task, set by the Salesforce Task sync settings. While the sync is on, changes and deletions flow both ways.<br>⚙ **Set by the Salesforce Task sync settings in Klient Configuration** — [How it works](#calc-auto) |
| `Krow__Update_Accounting_System_Data__c` | Update Accounting System Data | Checkbox | Ticked automatically when a task already in Sage Intacct is edited in a synced field, so the next scheduled sync re-sends it; unticked once Intacct accepts the update.<br>⚙ **Set on Intacct-synced tasks when a synced field changes; cleared after a successful sync** — [How it works](#calc-int) |
| `Krow__Sync_Result__c` | Sync Result | Long Text Area(32768) | Outcome of the last Sage Intacct sync of this task: the date and ’Record Synced Successfully’ or the Intacct error. It can also hold recurring-task generation errors. Do not edit it.<br>⚙ **Written by the Sage Intacct task sync (and by recurring-task errors)** — [How it works](#calc-int) |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | The unique 18-character Salesforce ID of this task, set by Salesforce when the record is created. Use it to match records in imports and reports. |
| `OwnerId` | Owner ID | Lookup(User,Group) | The user or queue that owns this task record, which controls record access through Salesforce sharing. When the Salesforce Task sync is on, the owner is kept in step with the linked Salesforce Task. |
| `CreatedById` | Created By ID | Lookup(User) | The user who created this record. Set by Salesforce. |
| `CreatedDate` | Created Date | Date/Time | When this record was created. Set by Salesforce. |
| `LastModifiedDate` | Last Modified Date | Date/Time | When this record was last changed, by a user or by Klient PSA automation (for example roll-ups, integration syncs or scheduled jobs). Set by Salesforce. |

## Fields added by Klient Jira Sync

These fields come with the Klient Jira Sync add-on package and exist only in orgs where it is installed. Jira Sync fills and uses them; see the [Jira Sync Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008q33KAA) for how the sync works.

​

| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| --- | --- | --- | --- |
| `Klient_JiraSync__Jira_Issue_Key__c` | Jira Issue Key | Text(50) | Key of the Jira issue linked to this task, e.g. ABC-123. Filled when Jira Sync imports the issue or creates it in Jira. |
| `Klient_JiraSync__Jira_Issue_URL__c` | Jira Issue URL | URL | Opens the linked Jira issue. |
| `Klient_JiraSync__Jira_Issue_Type__c` | Jira Issue Type | Picklist | Jira work type used when Jira Sync creates the issue. Blank: picked from the task’s place in the task hierarchy (Epic for a project phase with no parent, Sub-task for a task two or more levels down, otherwise Task). Imported tasks show the type from Jira. |
| `Klient_JiraSync__Jira_Auto_Sync_Enabled__c` | Jira Auto Sync Enabled | Checkbox | Ticked: task sync and auto-sync update this task from its Jira issue. Unticked: the task is counted as Skipped and keeps its Klient values. Default: unticked.<br>⚙ **Setting: Lets Jira update the task** |
| `Klient_JiraSync__Jira_Last_Auto_Sync__c` | Jira Last Auto Sync | Date/Time | When this task was last created or updated from Jira. Filled by Jira Sync.<br>⚙ **Filled in automatically** |
| `Klient_JiraSync__Update_Task_In_Jira__c` | Update Task In Jira | Checkbox | Ticked, on a task linked to a Jira issue: saving a change to Name, Description, Due Date or Status, or to a field in a Klient to Jira Account Code Mapping, sends the changed fields to Jira. Status and Priority are sent only through a mapping. Default: unticked.<br>⚙ **Setting: Sends task changes to Jira** |
| `Klient_JiraSync__Update_Chatter_to_Jira__c` | Update Chatter to Jira | Checkbox | Ticked, on a task linked to a Jira issue: new Chatter posts and comments on the task are added as comments on the Jira issue. Default: unticked.<br>⚙ **Setting: Copies Chatter to Jira** |

​

## How Calculated Fields Work

Fields with a **⚙** line in the Field Dictionary are filled in or controlled by Klient PSA. Four rules apply throughout:

- **Typed values are replaced.** If you type into a calculated field, the next recalculation overwrites it.
- **"Logged" means every saved entry; "Approved" means approved only.** A field with Logged in its label counts time in any approval status, including submitted, rejected and recalled time. Fields with Approved in the label, Non-Billable Hours, Total Billable Amount, Total Non-Billable Amount and Total Cost Amount count approved time only.
- **This task, from Subtasks, Including Subtasks.** A task’s own totals cover time and values on that task only. "from Subtasks" fields add up every task below it, at all levels, without the task itself. "Including Subtasks" formulas add the two together.
- **When time totals refresh.** Time totals update when time is saved, approved, changed or deleted. With **Enable Batch Actuals Update** in Klient Configuration they update in a background job instead, and with **Enable Batch Actuals Update With Sch Job** a couple of minutes later. Nothing updates while **Disable Time Rollup** is ticked. Refresh the page if a figure has not moved yet.

### 1. Parent tasks and the task hierarchy

A task becomes a parent when another task names it in Parent Task. Parent and child must belong to the same Klient Project. Klient PSA then keeps these values on the parent:

| **Field** | **On a parent task** |
| --- | --- |
| Start Date, Due Date | Earliest Start Date and latest Due Date of its sub-tasks (sub-tasks with both dates set); Duration is recalculated from them |
| % Complete | Simple average of its direct sub-tasks’ % Complete; each counts equally whatever its hours. Recalculated up every level. |
| Status | In Progress while the sub-tasks are partly done; Completed at 100% |
| Project Phase | Ticked while the task has at least one child |
| Root, Parent Track, Parent Name Track | On every task below: the top-level task; the IDs from the top down; the names from the parent up, separated by " < " |

- Completing a parent marks its open sub-tasks Completed, unless **Disable Task Auto-Completion** is ticked in Klient Trigger Settings.
- Deleting a parent deletes its sub-tasks. A task that loses its last sub-task goes back to % Complete 0 and Not Started.
- Sub-tasks take the parent’s Duration Scale, and its Project when their own is blank.
- When the project’s Completion % Method is Task Completion, the project’s % Complete averages only the top-level tasks (Root blank).

**Example.** Sub-tasks A (1 to 5 Sep, 100%) and B (8 to 12 Sep, 50%): the parent’s Start Date is 1 Sep, Due Date 12 Sep and % Complete (100 + 50) / 2 = **75%**.

**Example.** Phase 1 > Design > Wireframes: Design and Wireframes both have Root = Phase 1, and Phase 1 has a blank Root. The Parent Name Track of Wireframes is **Design < Phase 1**.

### 2. Status, Complete and % Complete

These fields are kept in step on every save:

| **Change** | **Result** |
| --- | --- |
| Status set to Completed, or Complete ticked | Complete ticked, % Complete 100, Completion Date today (if blank); open sub-tasks completed too |
| % Complete goes above 0 on a Not Started or Completed task | Status In Progress |
| % Complete reaches 100 | Status Completed, Complete ticked, Completion Date today (if blank) |
| % Complete back to 0 | Status Not Started |
| Status back to Not Started from Completed or In Progress | % Complete 0, Complete unticked, Completion Date cleared; every task below it that is not Completed is also set to Not Started with % Complete 0 |
| Status changed to any other value | Complete unticked, Completion Date cleared; % Complete is left as it is |

- **Checklists.** With **Enable Task Completion from Checklists** ticked (the default), % Complete = completed items / total items × 100, recalculated when an item is added, deleted or ticked. Ticking the box does not recalculate straight away; the next checklist change does.
- A Completion Date you enter yourself is kept.
- Canceled tasks are never Overdue. Completed and Canceled tasks are left out of the project’s Open Tasks count and its Remaining Scheduled Revenue and Remaining Scheduled Cost.

**Example.** A Not Started task has % Complete changed to 40: Status becomes **In Progress**. Status is then set to Completed: Complete is ticked, % Complete becomes **100** and Completion Date = today.

**Example.** 4 checklist items, 3 completed: % Complete = 3 / 4 × 100 = **75%**. Delete the open item and it becomes 3 / 3 = **100%**.

### 3. Dates, Duration and times

With the Day duration scale (the default), Start Date, Due Date and Duration are worked out from one another. Only Saturdays and Sundays are skipped, and only while Include Weekends is unticked. Holiday Dates are not skipped, even when no resource is assigned: holidays belong to each resource’s Work Schedule, not to the task.

| **You enter** | **Klient PSA sets** |
| --- | --- |
| Start Date + Duration | Due Date = the last day of Duration working days from the Start Date |
| Start Date + Due Date | Duration = working days between them, both dates included |
| Due Date only | Start Date = Due Date, or counted back Duration working days when a Duration is given |
| A new Start Date | Due Date moves to keep the Duration |

- **Hour and Minute scales:** Duration is entered and not recalculated. Total Duration equals Duration, but on a parent task it also adds the Total Duration of all its sub-tasks.
- **Milestones** get a Duration of 1 (0 with **Enable Point-in-Time Milestones** in Klient Configuration), and their Due Date is set to the Start Date.
- **Task Start Date** = Start Date at Start Time; **Task Due Date** = Due Date at End Time. Blank times become 09:00 AM and 10:00 AM. If a screen or integration changes Task Start Date or Task Due Date directly, Start Date or Due Date follows.
- **Planned Start Date and Planned Due Date** copy the task’s dates when a Project Baseline is saved with **Set As Baseline** ticked (in a background job), and keep them until the next such baseline.
- **Constraint Type** and Task Constraint Date are applied only when the Gantt reschedules linked tasks.
- With **Sync Dates** ticked on the project, Project Start Date = earliest task Start Date and Project End Date = latest task Due Date.

**Example.** Start Date Mon 1 Sep, Duration 5: Due Date **Fri 5 Sep**. Duration 6: **Mon 8 Sep**; with Include Weekends ticked: **Sat 6 Sep**.

**Example.** Start Date Mon 23 Nov, Duration 3, with 25 Nov a Holiday Date: Due Date **Wed 25 Nov**. To leave room for the holiday, use Duration 4: **Thu 26 Nov**.

**Example.** A baseline is set when Start Date = 10 Feb. The task later moves to 17 Feb: Start Date 17 Feb, Planned Start Date stays **10 Feb** until the next baseline is set.

**Example.** Hour-scale parent with Duration 2 and sub-tasks of 3 and 4 hours: Total Duration = **9**.

### 4. Estimated Hours and how they reach assignments

Scheduled Hours is the total Hour of the task’s Task Assignments (this task only). How Estimated Hours become assignment hours depends on three options, in this order of priority:

| **Option** | **Assignment hours** |
| --- | --- |
| Split Across Team | Estimated Hours ÷ number of assignments, reset each time resources are added or Estimated Hours change (not in Manual mode) |
| Schedule All Resource | Each new assignment with blank hours gets the full Estimated Hours at 100% of work schedule |
| Scheduling Mode | **Normal:** hours spread over the working days of the task, using the resource’s work schedule. **Fixed Duration:** like Normal, but the task dates stay fixed. **Fixed Effort:** Estimated Hours divided across the resources’ work schedules. **% Actual Workday:** the assignment’s % of work schedule sets the hours per day. **Manual:** no automatic day-by-day schedule. |

- A new task takes the project’s Default Scheduling Mode (Normal if blank). Manual is allowed only when the project’s mode is Manual, and then every task stays Manual. Manual cannot be combined with Split Across Team or Schedule All Resource.
- **Roll-Up Estimated Hours** (Klient Configuration): a parent’s Estimated Hours becomes the total of its direct sub-tasks’, replacing a typed value, and the project adds up top-level tasks only. Unticked, the project adds up every task.

**Example.** Estimated Hours 60, three resources, Split Across Team ticked: **20** hours each. Add a fourth: all four are reset to **15**. With Schedule All Resource instead, Estimated Hours 40 and two resources: **40** each, 80 scheduled in total.

**Example.** Roll-Up Estimated Hours ticked, sub-tasks of 10 and 15 hours: the parent’s Estimated Hours is **25**, even if 40 was typed.

### 5. Hours from time entries

These add up the task’s time entries (Timesheet Split) with more than 0 hours, logged directly on this task.

| **Field** | **Adds up** | **Entries** |
| --- | --- | --- |
| Hours Logged | All hours | Any approval status |
| Billable Hours Logged | Billable hours | Any approval status |
| Billable Hours Approved | Billable hours | Approved |
| Non-Billable Hours | Non-billable hours | Approved |
| Hours Approved (formula) | Billable Hours Approved + Non-Billable Hours | Approved |

- Rejected time stays in the Logged totals until the entry is changed or deleted.
- **Close Time Entry** stops new time on the task and blocks submitting a timesheet with a line on it; time already logged is kept.

**Example.** Entries: 6 h billable Approved, 2 h non-billable Approved, 3 h billable Submitted, 1 h non-billable Rejected. Hours Logged = **12**, Billable Hours Logged = **9**, Billable Hours Approved = **6**, Non-Billable Hours = **2**, Hours Approved = **8**.

**Example.** Estimated Hours 40, Scheduled Hours 24, Hours Logged 30: % Hours Spent = **75%**, Hours Remaining (Estimated) = **10**, Hours Remaining (Logged) = **−6**.

### 6. Totals from subtasks

Each "from Subtasks" field adds up one value across every task below this one (children, grandchildren and deeper). Hour and amount totals refresh with the time totals; the others refresh when the value or a Parent Task changes, when a task is deleted, and after a clone.

| **Subtasks-only field** | **Adds up the subtasks’** |
| --- | --- |
| Billable Hours Logged from Subtasks | Billable Hours Logged |
| Total Hours Logged from Subtasks | Hours Logged |
| Total Hours Approved from Subtasks | Billable Hours Approved + Non-Billable Hours |
| Total Billable Hrs Approved from Sub | Billable Hours Approved |
| Total Estimated Hours from Subtasks | Estimated Hours |
| Total Scheduled Hours from Subtasks | Scheduled Hours |
| Expected Revenue from Subtasks | Expected Revenue, billable or not |
| Budgeted Cost from Subtasks | Budgeted Cost |
| Total Billable Amount from Subtasks | Total Billable Amount |
| Total Cost Amount Including Subtasks | Total Cost Amount |

- Mind the two cost labels: **Total Cost Amount Including Subtasks** holds the subtasks only, and **Total Cost Amount from Subtasks** is the task plus its subtasks.
- With Roll-Up Estimated Hours ticked, a parent’s own Estimated Hours already equals its subtasks’ total.

**Example.** Parent P: child A has 5 billable hours logged, A’s subtask A1 has 3, child B has 2. P’s Billable Hours Logged from Subtasks = **10**. If P logs 4 itself, Billable Hours Logged including Subtasks = **14**.

**Example.** A has Expected Revenue 1,000, A1 200 and B 500. P’s Expected Revenue from Subtasks = **1,700**, A’s = 200. With P’s own 2,000, Expected Revenue Including Subtasks = **3,700**.

### 7. Revenue, cost and rates

| **Field** | **How it is worked out** |
| --- | --- |
| Expected Revenue | Entered, unless the project has **Bottom-Up Planning**: billable tasks get assigned hours × bill rate, plus the Milestone Payment for milestones; non-billable tasks get 0. Unticking Billable always sets it to 0. |
| Budgeted Cost | Entered, unless the project has Bottom-Up Planning: assigned hours × cost rate (the assignment’s Cost Rate, else the Project Assignment’s) |
| Scheduled Cost, Scheduled Revenue | Each assignment’s Hour × Cost Rate / Bill Rate. Scheduled Revenue is 0 when the task is not Billable. |
| Total Billable Amount | Hours × bill rate of approved billable time |
| Billable Amount (Logged) | The same, in any approval status |
| Total Non-Billable Amount | Approved non-billable time at bill rate: its value, not a cost |
| Total Cost Amount | Approved time × cost rate, billable or not, **plus** the task’s Fixed Cost Amount |

- **Bill rate** under Bottom-Up Planning: the assignment’s Bill Rate, else Task Rate, else the resource’s Bill Rate on the Project Assignment. With Split Across Team, the task’s Scheduled Hours are shared equally. Only tasks with Scheduled Hours, a Start Date and a Due Date are recalculated.
- **Task Rate**, when filled, overrides the resource’s rate on the task’s assignments and time; changing it re-rates them and clearing it puts them back.
- The task’s **Billable** value is copied to every Task Assignment on it.

**Example (Bottom-Up Planning).** Billable task with two assignments: 10 h at Bill Rate 100, and 5 h with no Bill Rate where Task Rate is 120. Expected Revenue = 1,000 + 600 = **1,600**. As a milestone with Milestone Payment 500: **2,100**.

**Example (Bottom-Up Planning).** 10 h at assignment Cost Rate 50, plus 20 h with no assignment Cost Rate and Project Assignment Cost Rate 40. Budgeted Cost = 500 + 800 = **1,300**.

**Example.** Approved time: 10 h billable and 5 h non-billable, both at cost rate 60; Fixed Cost Amount 250. Total Cost Amount = 600 + 300 + 250 = **1,150**.

### 8. Assignment totals: logged, remaining and at completion

These add up values on the task’s Task Assignments, at each assignment’s current rate, so they change when a rate changes. Revenue fields count billable assignments only. Logged hours include every approval status.

| **Field** | **Per assignment** |
| --- | --- |
| Logged Cost | Total Hours(Logged) × Cost Rate |
| Logged Revenue | Billable Hours(Logged) × Bill Rate |
| Remaining Scheduled Cost | (Total Schedule Hours − Total Hours(Logged)) × Cost Rate; can go negative |
| Remaining Scheduled Revenue | (Total Schedule Hours − Billable Hours(Logged)) × Bill Rate; can go negative |
| Scheduled Cost / Revenue at Completion | Remaining + Logged, which equals Total Schedule Hours × rate: extra logged hours do not raise it |
| Scheduled Cost / Revenue Variance | (Estimated Hours − scheduled hours) × rate. Positive = less scheduled than estimated. |

**Example.** One assignment scheduled for 40 h at Cost Rate 50. With 25 h logged: Logged Cost 1,250, Remaining Scheduled Cost 750, Scheduled Cost at Completion **2,000**. With 50 h logged: 2,500, −500 and still **2,000**.

**Example.** Assignment 1: 20 h estimated, 16 h scheduled, Cost Rate 50 = 200. Assignment 2: 10 h estimated, 12 h scheduled, Cost Rate 40 = −80. Scheduled Cost Variance = **120**.

### 9. Milestones and fixed fees

A task with **Milestone?** ticked is picked up by milestone invoicing once its Status is Completed and Invoiced? is unticked. The amount billed is the Milestone Payment or, when that is blank, the project’s Expected Revenue × Milestone % Payment / 100 (nothing when Expected Revenue is blank or 0).

- **Invoiced?** is ticked when the fixed-fee line is created, and unticked when that line is excluded or deleted or the invoice is deleted.
- **Forecasting:** a billable milestone’s Milestone Payment is forecast by its Due Date and counts as actual once the task is Completed.
- **Fixed Cost Amount** is added to the task’s Total Cost Amount; for milestones, also to the project’s Fixed Cost Amount.
- **Milestone Completion %:** when the project’s Completion % Method is Milestone, the project’s % Complete is the average across its milestone tasks, blanks counting as 0.

**Example.** Project Expected Revenue 80,000; milestone with Milestone % Payment 25, Milestone Payment blank, Status Completed. The invoice run bills 80,000 × 25 / 100 = **20,000** and ticks Invoiced?. With Milestone Payment 15,000, **15,000** is billed instead.

**Example.** Three milestones with Milestone Completion % of 100%, 50% and blank: project % Complete = (100 + 50 + 0) / 3 = **50%**.

### 10. Filled in automatically

| **Field** | **Set when** |
| --- | --- |
| Account | On create when blank, from the project’s Account. Reset on every task of the project when the project’s Account or owner changes. |
| Project Owner | Copied from the project owner on save; updated on all tasks when it changes |
| Task Assignment Owner | From the Task Assignment with Owner ticked; its user becomes the task owner. Cleared when no assignment is Owner. |
| Assigned By | The creating user on create, then the user who sets the owning assignment; cleared when all assignments are removed |
| Predecessor | Names of the tasks linked to this one, rebuilt when a Task Link is created or deleted |
| Create Event | When ticked: Salesforce events for each assigned user (or the owner), rebuilt when dates, times, owner or assignments change |
| Template Task, Recurrence Task | The source task when the task is created by a clone or template; ticked on occurrences generated from a recurring task |
| SFDC_TaskId, Related To ID, Related To Name | By the Salesforce Task sync settings in Klient Configuration (Sync SFDC Task With Klient, Create SFDC Task from Klient Task) |
| Project Task Order | Renumbered when tasks are added to, moved between or removed from sections |

**Example.** The project’s Account is Acme. A new task saved with Account blank gets **Acme**. The project’s Account is later changed to Globex: every task on the project, including one entered with another account, now shows **Globex**.

**Example.** Task C has Task Links from Task A and Task B: Predecessor = **Task A,Task B**.

### 11. Integration fields

| **Integration** | **What Klient PSA writes** |
| --- | --- |
| Sage Intacct (Sync Tasks) | Intacct Task Id and Intacct Record Number after the first sync. Update Accounting System Data is ticked when a synced field changes and unticked after a successful sync. Sync Result holds the last outcome. |
| Accounting Seed | Accounting seed Id after the first sync; errors go to Sync Message. Only for projects with Send to AccountingSeed ticked. |
| Jira Time Tracker | Enable Time Entry in Jira defaults from the project; with **Enable Sync for Jira Time Tracker App** ticked, the app offers only tasks with it ticked. |

**Example.** A task already in Intacct has its Due Date changed: Update Accounting System Data is ticked, the next scheduled sync re-sends the task, the box is unticked and Sync Result reads **Last Synced Date : 2026-9-28 Record Synced Successfully**.

**Example.** Project Website Redesign has Enable Time Entry in Jira ticked. A new task QA round 1 is ticked automatically; unticking it removes it from the Jira app’s task list.

​

## Field Sets

Field sets control which Klient Task fields appear in specific screens. An administrator can add or remove fields in each one.

**Gantt Guest User Fields** (`Krow__Gantt_Guest_User_Fields`): Columns shown on the Gantt for guest users.

**Grid Columns** (`Krow__Gantt_New_Task_Fields`): Columns on the Workspace Grid.

**Global Kanban Card Fields** (`Krow__Global_Kanban_Board_Fields`): Fields on the cards of the Global Kanban.

**Kanban New Task Form Fields** (`Krow__K_ProjectTaskBoard_Add`): Fields shown when creating a Klient Task from the Kanban (Project and Global Kanban).

**Project Kanban Card Fields** (`Krow__K_ProjectTaskBoard_Fields`): Fields on the cards of the Project Kanban.

**Kanban Sorting Fields** (`Krow__K_ProjectTaskBoard_SortFields`): Fields offered under Sort By on the Kanban.

**Kanban Grouping Options** (`Krow__Kanban_Grouping_Options`): Fields offered under Group By on the Kanban.

**My Deadline Columns** (`Krow__My_Deadline_Columns`): Fields available in the My Deadlines column picker.

**Project Status Report - Milestone Columns** (`Krow__Project_Status_Report_Milestone_Columns`): Columns of the Milestone table in the Project Status Report.

**Project Status Report - Task Columns** (`Krow__Project_Status_Report_Task_Columns`): Columns of the This Week’s and Next Week’s Tasks tables in the Project Status Report.

**Resource Planner - Fields Below Task Name** (`Krow__Resource_Planner_Fields_Below_Task_Name`): Fields shown under the task name in the Resource Planner.

**Subtask Details** (`Krow__Subtask_Details`): Columns in the Subtasks tab of the Task Side Panel, and fields on the New Subtask form.

**Task Clone** (`Krow__Task_Clone`): Custom fields copied to the new project when creating a project from a template.

**Task Detail** (`Krow__Task_Detail`): Fields on the create/edit task form.

**Task Financials** (`Krow__Task_Financials`): Financial fields displayed on the task.

**Task Kanban** (`Krow__Task_Kanban`): Fields on the card view of My Work.

**Task List View** (`Krow__Task_List_View`): Additional fields displayed in the task list.

One further field set, labelled Deprecated, is no longer used.

​

## Buttons & Components

### Schedule

Under the Schedule tab, you can see the details of the Task's scheduled Start Date, Due Date and Hours. You will also find a breakdown of the scheduled dates and hours for each assigned resource. Moreover, you can add resources to create new Task Assignments, and select a scheduling mode that will apply to all assignments.

​

### Checklist

The Checklist component allows you to create a to-do list for everything that pertains to this task. Type in **Add Checklist** to add an item, tick an item to complete it (the Completed By column shows who completed it), edit or delete items inline, reorder them by drag and drop, and use the **Hide Completed** toggle to show only open items. In the Task side panel of the Workspace, the Checklist tab also shows a counter of incomplete items.

If **Enable Task Completion from Checklists** is checked, the Task’s % Complete follows the share of completed items, and the Task is automatically marked as Completed when all the items in the list are checked. If you add a new checklist item after the task is marked as Completed, the Task Status reverts back to In Progress.

​

### Log Time

The Log Time component helps you track the time you spend on a Klient Task, either by using the integrated timer or by entering your time manually. Time entries created from this component are recorded as Task Time records and appear in your Timesheet.

​

### Files

In the Files tab, you can upload any file related to the task. Uploaded files can be viewed or downloaded by any user that has access to the Klient Task.

​

### View in Klient

Opens the task in the Klient app. If the task belongs to a Klient Project, it opens the project’s page with the task selected; otherwise it opens the task on the Tasks home page.

​

### Sync Date

Recalculates the task’s date-and-time fields: Start Date and Start Time are combined into Task Start Date, and Due Date and End Time are combined into Task Due Date. Use it to keep these fields in step after editing dates or times manually. The button is not on the default page layout; an administrator can add it.

​

### New Task

A button on Klient Task related lists (for example Child Tasks, or the Klient Tasks list on a Klient Project or Account). It opens the Klient New Task form with the record you started from already filled in on the matching field, such as the Klient Project, Account, Parent Task or Issue.

​

### Email

Opens an email composer to send a quick message about the task. The To field is pre-filled with the email of the Billing Contact on the task’s Klient Project, and you can add Cc addresses (comma-separated), a subject and a body.

​

### Project Agent

The Project Agent tab (open by default on the side of the task page) is an AI assistant that drafts requirements, creates Projects and Tasks, and retrieves Project and Task information on request. It can make mistakes, so check important information.

​

### Charts

The Charts tab shows two report charts for the task: Estimated Hours Remaining, and Estimated vs Scheduled vs Logged Hours by Role.

​

### Klient Advisor

The Klient Advisor tab gives quick access to Help Articles and Release Notes (and Klient Advisory, when available to you) without leaving the task.

​

## Validation Rules

### Due Date Should Be Greater than Start Date

The Task’s Due Date cannot be earlier than its Start Date (the same day is allowed). Error: "Task Due Date should not be less than start date".

​

### End Time Format Is Invalid

The End Time must be entered in HH:MM AM/PM format.

​

### Manual Scheduling Mode Incompatibility

The Split Across Team or Schedule All Resource options and the Manual Scheduling Mode cannot be used simultaneously on the same task.

​

### Milestone Task Payment

You cannot add a value in both Milestone Payment and Milestone % Payment fields.

​

### Missing Mandatory Fields For Event Creation

When Create Event is checked, the Task must have a Start Date or a Due Date. Error: "Task start date and due date is mandatory to create event from task."

​

### Percentage Must Be Within Range 0 to 100

The % Complete value must be between 0 and 100.

​

### Project Match

Parent and child tasks must be from the same Klient Project.

​

### Start Time Format Is Invalid

The Start Time must be entered in HH:MM AM/PM format.

---

# Related Articles

[Klient Project](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-project-object-reference&tab=helparticle)
[Account](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=account-object-reference&tab=helparticle)
[Project Role](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-roles-object-reference&tab=helparticle)
[Account Code Mapping](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=account-code-mapping-object-reference&tab=helparticle)
[Project Resource](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-resource-object-reference&tab=helparticle)
[Expense Line](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=expense-line-object-reference&tab=helparticle)
