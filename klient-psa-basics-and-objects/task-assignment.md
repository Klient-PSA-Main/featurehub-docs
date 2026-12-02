---
title: "Task Assignment"
type: "Help Article"
feature: ""
category: ""
published: "2026-10-13"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AWt3KAG"
keywords: "assign a resource to a task, scheduled hours on a task, task assignment fields, bill rate and cost rate for a task, assignment status pipeline soft booked booked closed, close for time entry, project assignment required first, rolls up from schedule records, resource on a task, task level forecasting"
---

# Task Assignment

> Field dictionary, data model, and validation rules for the Klient PSA Task Assignment object (Krow__Task_Assignment__c), which assigns a resource to a task.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AWt3KAG)*

---

##### Table Of Contents

- [Description](#description)

  - [Good to know](#good-to-know)
  - [Data Model](#data-model)

- [Object Details](#object-details)

  - [Field Dictionary](#field-dictionary)
  - [How Calculated Fields Work](#calc)
  - [Buttons & Components](#buttons-components)

    - [Schedule](#comp-schedule)
    - [Compact Layout](#comp-compact-layout)
    - [Resource Planner Tooltip](#comp-resource-planner)
    - [Task Assignment Record Page](#comp-record-page)
    - [Schedule tab (Klient Task)](#comp-task-schedule-tab)

  - [Validation Rules](#validation-rules)

    - [Hour Cannot Be Negative](#vr-hour-negative)
    - [Role Is Required](#vr-role-required)
    - [Task Start Date Rule](#vr-start-date)

- [Related Articles](#related-articles)

---

# Task Assignment

A Task Assignment links a Project Resource to a Klient Task, carrying the scheduled hours, rates, and status that drive resourcing and financial forecasting for the work.

---

# Description

The **Task Assignment** object (`Krow__Task_Assignment__c`) is the junction record that assigns a Project Resource to a Klient Task. It is a master-detail child of the Klient Task and stores the scheduled hours, the Bill Rate and Cost Rate to apply for that resource on the task, the assignment status, and the date range over which the work is scheduled.

A Task Assignment also serves as the basis for cost and revenue forecasting at the task level: its scheduled hours roll up from Task Assignment Schedule records, and a set of formula fields derive the estimated, scheduled, logged, and remaining cost and revenue for the assigned resource.

​

## Good to know

- A Task Assignment is a master-detail child of the **Klient Task** via the Klient Task field (`Krow__Krow_Task__c`). Because the relationship is master-detail, every Task Assignment must reference a parent Klient Task and is owned and shared through it.
- A **Project Assignment** does not need to exist beforehand. When a Task Assignment is saved, it is linked to the resource's matching Project Assignment on the project (Project Assignment field, `Krow__Project_Assignment__c`); if the resource has none on that project for the Role, one is created automatically.
- The **Role** (`Krow__Role__c`) is required on every Task Assignment, and the Bill Rate and Cost Rate are set for the resource on behalf of that Role. If the Role is left blank, it is filled in from the resource's Project Assignment on the project (or the resource's default Project Role), so the **Role Is Required** rule only blocks the save when no Role can be found.
- The same resource cannot be assigned to the same task twice with the same Role; saving a duplicate shows the error "The resource is already assigned on the task with same role."
- The Project Resource must have a **Work Schedule**. Otherwise the save fails with "Task assignment schedule cannot be created due to the project resource not having a work schedule set up."
- The **Total Schedule Hours** (`Krow__Total_Schedule_Hours__c`) is a roll-up summary of the Total Week Hours from the related **Task Assignment Schedule** records, so editing the weekly schedule updates the assignment's scheduled hours.
- The **Status** (`Krow__Status__c`) follows the resourcing lifecycle Pipeline, Soft Booked, Booked (default), and Closed.
- If **Close Time Entry** (`Krow__Closed_for_Time_Entry__c`) is checked, the resource on this assignment cannot enter time against the task. The box is checked automatically when the Status changes to Closed. When **Only Allow Time On Booked Assignments** is enabled in Klient Timesheet Configuration, it is checked whenever the Status changes to anything other than Booked, and cleared again when the Status changes back to Booked.
- When a Task Assignment is created, its **Billable** box is copied from the parent Klient Task, and it is updated whenever the task's Billable box changes.
- The cost and revenue formula fields use a consistent model: Bill Rate drives revenue, Cost Rate drives cost, the *Estimated* figures are based on Estimated Hours and the *Scheduled* figures on Total Schedule Hours. Logged Cost uses all hours logged (Total Hours(Logged)), while Logged Revenue uses billable hours only (Billable Hours(Logged)); the *Remaining Scheduled* figures subtract those same logged hours from Total Schedule Hours.

​

## Data Model

The Task Assignment object sits between the Klient Task and the resource's scheduled and logged work. Below are its parent and child objects:

| **Related Object** | **API Name** | **Relationship** | **Description** |
| --- | --- | --- | --- |
| Klient Task | `Krow__Task__c` | Parent (Master-Detail) | The Klient Task this assignment belongs to. The Task Assignment is a master-detail child of the Klient Task. |
| Task Assignment Schedule | `Krow__Task_Assignment_Schedule__c` | Child (Master-Detail) | Defines the weekly scheduled hours for the assignment. Total Week Hours roll up into the assignment's Total Schedule Hours. |
| Timesheet Split | `Krow__Timesheet_Split__c` | Child (Lookup) | Links logged time to the Task Assignment for the Klient Task against which time is entered. |
| Project Assignment | `Krow__Project_Assignment__c` | Lookup | The Project Assignment that places the resource on the project. It is linked automatically, and created if the resource does not have one on the project yet. |
| Project Resource | `Krow__Project_Resources__c` | Lookup | The Project Resource (the assignable person) assigned to the task by this record. |
| Klient Project | `Krow__Project__c` | Lookup | The Klient Project the assignment's task belongs to. |
| Project Role | `Krow__Krow_Role__c` | Lookup | The Role the resource performs on this task; it drives the Bill Rate and Cost Rate. |
| User | `User` | Lookup | The Salesforce user linked to the assigned resource. |

---

# Object Details

## Field Dictionary

​ Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Task_Assignment__c | ***Task Assignment*** | ***a1Q*** | ***45*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Fields** |  |  |  |
| `Name` | Task Assignment Name | Auto Number (TA-{0000}) | The record’s unique reference, generated automatically when the assignment is created (for example TA-0042). It cannot be edited. |
| `Krow__Krow_Task__c` | Klient Task | Master-Detail(Klient Task) | The Klient Task the resource is assigned to. Required; it cannot be changed once saved, so create a new assignment to move a resource. Deleting the task deletes its assignments. The task’s settings drive its hours, dates and rates. |
| `Krow__Project_Resource__c` | Project Resource | Lookup(Project Resource) | The resource assigned to the task; filled in from User if only a User is entered. The resource must have a Work Schedule and cannot be on the same task twice with the same Role. Their schedule and rates fill Hour, Role and the rates. |
| `Krow__User__c` | User | Lookup(User) | The Salesforce user behind the resource. It drives task sharing, task ownership (with Owner) and calendar events. Change the Project Resource rather than this field.<br>⚙ **Filled from the Project Resource’s User when blank** — [How it works](#calc-auto) |
| `Krow__Project__c` | Project | Lookup(Klient Project) | The Klient Project of the assignment’s task. Copied from the task, so any other value entered is overwritten.<br>⚙ **Copied from the Klient Task’s Project** — [How it works](#calc-auto) |
| `Krow__Project_Assignment__c` | Project Assignment | Lookup(Project Assignment) | The resource’s Project Assignment for this Role, which supplies the rates. It does not need to exist first: Klient PSA links it, or creates it when missing.<br>⚙ **Linked, or created, automatically for the resource and Role** — [How it works](#calc-rates) |
| `Krow__Role__c` | Role | Lookup(Project Role) | The Project Role the resource performs on this task. Required, but filled in automatically when blank. It picks the Project Assignment and so the rates; one resource per Role per task.<br>⚙ **Defaulted from the Project Assignment or the resource’s Project Role** — [How it works](#calc-rates) |
| `Krow__IsOwner__c` | Owner | Checkbox | Marks the task owner’s assignment. Ticked automatically on the first assignment added to a task. When ticked, the task’s owner becomes this assignment’s User and the task’s Task Assignment Owner becomes this resource. Changing the task’s owner moves the tick to that user’s assignment, creating one if needed. In scheduling modes other than Normal, Fixed Duration or Manual, a blank Hour on the Owner assignment gets all the task’s Estimated Hours.<br>⚙ **Setting: drives the task’s owner and Task Assignment Owner** — [How it works](#calc-auto) |
| `Krow__Resource_Role_Key__c` | Resource Role Key | Formula (Text) | System key that stops the same resource being added to a task twice with the same Role. It holds record IDs, not names; not for display or editing.<br>⚙ **Formula: Klient Task ID + Project Resource ID + Role ID** |
| **Status & Scheduling** |  |  |  |
| `Krow__Status__c` | Status | Picklist | Staffing firmness: Pipeline, Soft Booked, Booked (default) or Closed. Closed ticks Close Time Entry. With Only Allow Time On Booked Assignments ticked in Klient Timesheet Configuration, any status but Booked ticks it and a change back to Booked unticks it. New Task Assignment Schedules without a status take this one, and the resource planner colours assignments by status (colours in Task Assignment Status Color Codes, Klient Configuration).<br>⚙ **Setting: controls Close Time Entry; copied to new schedules** — [How it works](#calc-status) |
| `Krow__Hold__c` | Hold | Checkbox | Flags the assignment as on hold; ticked from the task’s schedule and board views and shown in yellow in the resource planner. Visual only: no effect on hours, schedules, time entry or calculations. |
| `Krow__Closed_for_Time_Entry__c` | Close Time Entry | Checkbox | When ticked, the resource cannot log time on this task under this assignment’s Role: the task leaves their timesheet task lists and saving time for it is blocked (notes can still be edited and entries deleted). Tick it by hand, or Klient PSA ticks it when Status changes to Closed and, with Only Allow Time On Booked Assignments, when Status changes to anything but Booked (unticked on a change back to Booked).<br>⚙ **Setting: blocks time entry; also set from Status** — [How it works](#calc-status) |
| `Krow__Start_Date__c` | Start Date | Date | First day of the resource’s work on the task. Typed dates can be reset to the task’s dates. In Fixed Effort and Fixed Duration modes it must stay within the task’s dates. Picks the Assignment Rate.<br>⚙ **Defaults to, and is reset to, the task’s Start Date** — [How it works](#calc-dates) |
| `Krow__End_Date__c` | End Date | Date | Last day of the resource’s work on the task. Typed dates can be reset to the task’s dates. In Fixed Effort and Fixed Duration modes it must stay within the task’s dates.<br>⚙ **Defaults to, and is reset to, the task’s Due Date** — [How it works](#calc-dates) |
| **Hours** |  |  |  |
| `Krow__Hour__c` | Hour | Number(18, 2) | Hours planned for this resource on the task. Enter it, or let Klient PSA fill it; once schedules exist it follows them. It feeds the task’s Scheduled Hours, Scheduled Cost and Scheduled Revenue.<br>⚙ **Filled from task Estimated Hours, % of Work Schedule or schedules unless entered** — [How it works](#calc-hours) |
| `Krow__Estimated_Hours__c` | Estimated Hours | Number(6, 2) | An estimate of this resource’s hours, entered in the TA Est. Hrs column of the task’s resource assignment panel. Used only by Estimated Cost and Estimated Revenue; scheduling uses Hour, and it is not the task’s Estimated Hours. Max 9,999.99. |
| `Krow__Percentage_of_Work_Schedule__c` | % of Work Schedule | Percent(8, 2) | The resource’s share of effort on the task, kept in step with Hour: enter either and the other is calculated. What it is a share of depends on the task.<br>⚙ **Calculated from Hour, or drives Hour** — [How it works](#calc-hours) |
| `Krow__Total_Schedule_Hours__c` | Total Schedule Hours | Roll-Up Summary (SUM Task Assignment Schedule) | Total hours on the assignment’s weekly schedules, updated as soon as a schedule is saved. Hour follows it except in Fixed Effort and % Actual Workday modes.<br>⚙ **Roll-up: SUM of Task Assignment Schedule Total Week Hours** — [How it works](#calc-hours) |
| `Krow__Billable_Hours_Logged__c` | Billable Hours(Logged) | Number(18, 2) | Billable hours this resource has logged on the task for this Role, approved or not. Filled in from time entries; a typed value is overwritten.<br>⚙ **Calculated from billable time logged for this resource and Role** — [How it works](#calc-logged) |
| `Krow__Non_Billable_Hours_Logged__c` | Non-Billable Hours(Logged) | Number(18, 2) | Non-billable hours this resource has logged on the task for this Role, approved or not. Filled in from time entries; a typed value is overwritten.<br>⚙ **Calculated from non-billable time logged for this resource and Role** — [How it works](#calc-logged) |
| `Krow__Total_Hours_Logged__c` | Total Hours(Logged) | Formula (Number) | All hours logged on the task under this assignment. A blank part counts as 0.<br>⚙ **Formula: Billable Hours(Logged) + Non-Billable Hours(Logged)** |
| **Rates & Billable** |  |  |  |
| `Krow__Bill_Rate__c` | Bill Rate | Currency(18, 2) | Hourly rate charged for this resource on the task. Filled in when blank and refreshed when rates change, so a typed rate can be overwritten. Hour × Bill Rate feeds the task’s Scheduled Revenue.<br>⚙ **From Task Rate, Assignment Rate, Project Assignment, Rate Card or resource** — [How it works](#calc-rates) |
| `Krow__Cost_Rate__c` | Cost Rate | Currency(18, 2) | Hourly cost of this resource on the task. Filled in when blank and refreshed when rates change, so a typed rate can be overwritten. Hour × Cost Rate feeds the task’s Scheduled Cost.<br>⚙ **From Project Assignment, Resource Role Rate or resource** — [How it works](#calc-rates) |
| `Krow__Billable__c` | Billable | Checkbox | Whether the assignment is billable. Copied from the parent task on create and kept in step when the task’s Billable changes, so change it on the task.<br>⚙ **Copied from the parent Klient Task’s Billable** — [How it works](#calc-auto) |
| **Cost & Revenue Forecasting** |  |  |  |
| `Krow__Estimated_Cost__c` | Estimated Cost | Formula (Currency) | Estimated cost of the assignment. Blank values count as 0.<br>⚙ **Formula: Estimated Hours × Cost Rate** |
| `Krow__Estimated_Revenue__c` | Estimated Revenue | Formula (Currency) | Estimated revenue of the assignment. Ignores Billable, so a non-billable assignment with a Bill Rate still shows a value.<br>⚙ **Formula: Estimated Hours × Bill Rate** |
| `Krow__Scheduled_Cost__c` | Scheduled Cost | Formula (Currency) | Cost of the hours currently scheduled; changes whenever the schedules change.<br>⚙ **Formula: Total Schedule Hours × Cost Rate** |
| `Krow__Scheduled_Revenue__c` | Scheduled Revenue | Formula (Number) | Revenue of the hours currently scheduled, shown as a plain number without a currency symbol. Ignores Billable.<br>⚙ **Formula: Total Schedule Hours × Bill Rate** |
| `Krow__Logged_Cost__c` | Logged Cost | Formula (Currency) | Cost of all time logged, billable and non-billable, at the current Cost Rate.<br>⚙ **Formula: Total Hours(Logged) × Cost Rate** |
| `Krow__Logged_Revenue__c` | Logged Revenue | Formula (Currency) | Revenue of the billable time logged, at the current Bill Rate; non-billable hours add nothing.<br>⚙ **Formula: Billable Hours(Logged) × Bill Rate** |
| `Krow__Remaining_Scheduled_Cost__c` | Remaining Scheduled Cost | Formula (Currency) | Cost of the scheduled hours not yet logged. Negative when more time is logged than scheduled.<br>⚙ **Formula: (Total Schedule Hours − Total Hours(Logged)) × Cost Rate** |
| `Krow__Remaining_Scheduled_Revenue__c` | Remaining Scheduled Revenue | Formula (Currency) | Revenue of the scheduled hours not yet logged as billable; non-billable hours are not subtracted. Negative when billable time exceeds the schedule.<br>⚙ **Formula: (Total Schedule Hours − Billable Hours(Logged)) × Bill Rate** |
| `Krow__Scheduled_Cost_at_Completion__c` | Scheduled Cost at Completion | Formula (Currency) | Forecast total cost. Both parts use the same Cost Rate, so it always equals Scheduled Cost: extra logged hours do not raise it.<br>⚙ **Formula: Remaining Scheduled Cost + Logged Cost** |
| `Krow__Scheduled_Revenue_at_Completion__c` | Scheduled Revenue at Completion | Formula (Currency) | Forecast total revenue. Both parts use the same Bill Rate, so it always equals Scheduled Revenue: extra billable hours do not raise it.<br>⚙ **Formula: Remaining Scheduled Revenue + Logged Revenue** |
| `Krow__Scheduled_Cost_Variance__c` | Scheduled Cost Variance | Formula (Currency) | Positive when less is scheduled than estimated, negative when more. Compares with the current schedule, not a saved baseline.<br>⚙ **Formula: Estimated Cost − Scheduled Cost** |
| `Krow__Scheduled_Revenue_Variance__c` | Scheduled Revenue Variance | Formula (Currency) | Positive when less is scheduled than estimated, negative when more. Compares with the current schedule, not a saved baseline.<br>⚙ **Formula: Estimated Revenue − Scheduled Revenue** |
| **Integration Fields** |  |  |  |
| `Krow__Intacct_Resource_Id__c` | Intacct Resource Id | Text(30) | ID of the matching Task Resource in Sage Intacct, filled in by the sync after the assignment is first sent; blank means it is not in Sage Intacct yet. Used only when Sync Tasks and Sync Task Assignments are ticked in the Intacct Integration settings.<br>⚙ **Set by the Sage Intacct sync** |
| `Krow__Update_Accounting_System_Data__c` | Update Accounting System Data | Checkbox | Ticked automatically when a synced assignment’s Task, Project Resource or Total Schedule Hours changes, so the next scheduled Sage Intacct sync sends the update; unticked once Sage Intacct accepts it. On a failed sync it stays ticked.<br>⚙ **Set and cleared by the Sage Intacct sync** |
| `Krow__Sync_Result__c` | Sync Result | Long Text Area | Result of the last Sage Intacct sync for this assignment: the sync date and a success message, or the error returned. Overwritten on each attempt.<br>⚙ **Set by the Sage Intacct sync** |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | Salesforce’s unique identifier for this Task Assignment record. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | The record’s currency in a multi-currency org. When Klient PSA sets the rates it aligns this with the parent task’s currency and converts Bill Rate and Cost Rate into it. |
| `CreatedById` | Created By ID | Lookup(User) | User who created this record. |
| `CreatedDate` | Created Date | Date/Time | When this record was created. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | User who last modified this record, including changes made by Klient PSA automation running as that user. |
| `LastModifiedDate` | Last Modified Date | Date/Time | When this record was last modified, including automatic updates by Klient PSA. |

## How Calculated Fields Work

Fields with a **⚙** line in the Field Dictionary are filled in by Klient PSA. Two rules apply throughout:

- **Typed values are replaced.** If you type into a calculated field, the next recalculation overwrites it.
- **The Klient Task decides a lot.** Its Scheduling Mode, Estimated Hours, Split Across Team, Schedule All Resource, dates, Task Rate and Billable drive the assignment’s hours, dates, rates and Billable box.

### 1. Hour, % of Work Schedule and Total Schedule Hours

When an assignment is created with Hour and % of Work Schedule both blank (task not in Manual mode), Hour is filled in from the task:

| **Task** | **Hour on a new assignment** |
| --- | --- |
| Split Across Team or Schedule All Resource ticked, or Scheduling Mode Normal or Fixed Duration (unless **Disable Task Scheduling** is ticked in Klient Configuration) | (task Estimated Hours − hours already on the task’s other assignments) ÷ number of new assignments; left blank when nothing remains |
| Other modes (for example Fixed Effort) | Only the Owner assignment gets the task’s full Estimated Hours (100%), unless Disable Task Scheduling is ticked |
| Manual | Not filled in |

- **% of Work Schedule and Hour stay in step**: enter either and the other is calculated. The percentage is Hour ÷ the task’s Estimated Hours × 100 (blank when Estimated Hours is blank or 0). In Normal, Fixed Duration and Manual modes with dates, and without Split Across Team or Schedule All Resource, it is Hour ÷ the resource’s available hours × 100, where available hours are their Work Schedule hours for each day from Start Date to End Date (Resource Schedules override the Work Schedule). Changing the dates in those modes recalculates the percentage from Hour. When you enter a percentage on a task in Normal or Fixed Duration mode with dates, Hour becomes that percentage of the Work Schedule hours for those dates (not of Estimated Hours). When the daily schedule is then rebuilt, the percentage is recalculated with holiday hours (the holiday date’s Hours Worked) and approved time off subtracted, so it can come back higher than entered, and above 100% when Hour is more than the available hours.
- **Total Schedule Hours** adds up Total Week Hours (Monday to Sunday) on all the assignment’s Task Assignment Schedules. When it changes, Hour is set to the same value, except for tasks in Fixed Effort or % Actual Workday mode. Changing Hour re-splits the schedules (not in Manual mode).
- **Task changes**: when the task’s Estimated Hours, Split Across Team, Schedule All Resource or Scheduling Mode change (unless **Disable Resource Rescheduling** is ticked in Klient Configuration), or an assignment is removed, blank hours are refilled from the Estimated Hours still unassigned (with Split Across Team, all assignments are re-divided).
- **On the task**, Scheduled Hours adds up the assignments’ Hour, Scheduled Cost adds up Hour × Cost Rate, and Scheduled Revenue adds up Hour × Bill Rate (billable tasks only).

**Example.** Task in Normal mode with 50 Estimated Hours; one assignment already has 10 h. Two resources are added: each gets (50 − 10) ÷ 2 = **20 h**.

**Example.** The resource works 8 h a day, Monday to Friday; the assignment runs Monday to Friday, so 40 h are available. Hour 20 gives % of Work Schedule = **50%**. On a Split Across Team task with 50 Estimated Hours, Hour 20 gives **40%**.

**Example.** Two weekly schedules of 16 h and 24 h: Total Schedule Hours = **40**, and Hour becomes 40 (unless the task is in Fixed Effort or % Actual Workday mode).

### 2. Start Date and End Date

- **Defaults**: a blank Start Date takes the task’s Start Date; a blank End Date takes the task’s Due Date.
- **Resets**: both are set back to the task’s Start Date and Due Date when the task’s Estimated Hours, Split Across Team, Schedule All Resource or Scheduling Mode change (unless Disable Resource Rescheduling is ticked in Klient Configuration) and after an assignment is deleted from the task. Tasks in Manual mode are left alone.
- **Schedules**: outside the resource planner, when the schedules change without Hour being edited, Start Date moves to the earliest schedule and End Date to the latest.
- **Task Start Date Rule**: when the task’s Scheduling Mode is Fixed Effort or Fixed Duration (or not set), both dates must fall within the task’s Start Date and Due Date.
- **Rates**: Start Date decides which Assignment Rate is in effect for the Bill Rate and Cost Rate.

**Example.** A task runs 2–13 March. An assignment saved without dates runs **2–13 March**. Setting its End Date to 20 March is refused when the task is in Fixed Effort mode, and accepted in Normal mode.

### 3. Role, Project Assignment, Bill Rate and Cost Rate

- **Role**: when blank, it takes the Role of the resource’s Project Assignment on the project, or else the resource’s default Project Role. The Role Is Required rule only blocks the save when neither exists.
- **Project Assignment**: linked to the resource’s Project Assignment on the project with the same Role. If there is none, one is created (with the Default Project Assignment Status from Klient Configuration) and linked.
- **Bill Rate** (when blank, and whenever the Role changes): the task’s Task Rate if set, else the Assignment Rate in effect on the Start Date, else the Project Assignment’s Bill Rate. Still blank: the project’s Rate Card rate for the Role, then the Task Rate, then the Project Resource’s Bill Rate.
- **Cost Rate** (when blank): the Project Assignment’s Cost Rate, else the resource’s Resource Role Rate for the Role, else the Project Resource’s Cost Rate (0 if none).
- **Refreshes**: both rates are refreshed in the background when the task’s Task Rate, a Project Assignment’s rates or Role, an Assignment Rate or the project’s Rate Card changes. Changing the task’s Task Rate sets every assignment’s Bill Rate to it. Rates are converted into the task’s currency.

**Example.** No Task Rate; the Project Assignment’s Bill Rate is 150 and an Assignment Rate of 175 is in effect on the Start Date: Bill Rate = **175**. With Hour 20 on a billable task, the task’s Scheduled Revenue includes 20 × 175 = **3,500**.

**Example.** The Project Assignment’s Cost Rate is 80: Cost Rate = **80**, and with Hour 20 the task’s Scheduled Cost includes 20 × 80 = **1,600**.

### 4. Status and Close Time Entry

Close Time Entry changes only when Status changes (or on create). **Only Allow Time On Booked Assignments** is in Klient Timesheet Configuration.

| **Status changes to…** | **Setting off (default)** | **Setting on** |
| --- | --- | --- |
| Closed | Close Time Entry ticked | Close Time Entry ticked |
| Pipeline or Soft Booked | No change | Close Time Entry ticked |
| Booked | No change | Close Time Entry unticked |

- Saves that do not change Status leave a hand-set tick alone. Turning the setting on does not close existing assignments until their Status changes.
- The block applies per Role: time for this resource on this task with the same Role is refused with "You cannot save this Timesheet Detail because a related Task Assignment is closed for time entry."
- New Task Assignment Schedules without a status take the assignment’s Status.

**Example (setting on).** Booked to Soft Booked: Close Time Entry is **ticked**. Back to Booked: it is **unticked**.

**Example (setting off).** Booked to Closed: Close Time Entry is **ticked**. Back to Booked: it **stays ticked** until you untick it.

### 5. Hours logged

Billable Hours(Logged) and Non-Billable Hours(Logged) add up the hours of the time entries (Timesheet Split, more than 0 h) on the same task and Project Resource, billable and non-billable respectively, **whatever their approval status**. An entry counts when its role matches the assignment’s Role, or when the entry or the assignment has no role. Total Hours(Logged) is their sum.

They refresh after time is saved, edited or deleted, in the background when **Enable Batch Actuals Update** is ticked. **Disable Time Rollup** (Klient Configuration) stops the refresh.

**Example.** The resource logs 6 h billable and 2 h non-billable on the task with the assignment’s Role: Billable Hours(Logged) = **6**, Non-Billable Hours(Logged) = **2**, Total Hours(Logged) = **8**. If the same resource also has a Developer assignment on the task, 4 h logged with the Developer role count only on that assignment.

### 6. Cost and revenue forecast

These formula fields use the assignment’s **current** rates for all hours, past and future. Estimated Revenue and Scheduled Revenue ignore the Billable box.

| **Hours** | **Cost (× Cost Rate)** | **Revenue (× Bill Rate)** |
| --- | --- | --- |
| Estimated Hours | Estimated Cost | Estimated Revenue |
| Total Schedule Hours | Scheduled Cost | Scheduled Revenue |
| Logged | Logged Cost: Total Hours(Logged) | Logged Revenue: Billable Hours(Logged) |
| Scheduled − logged | Remaining Scheduled Cost: Total Schedule Hours − Total Hours(Logged) | Remaining Scheduled Revenue: Total Schedule Hours − Billable Hours(Logged) |
| Remaining + logged | Scheduled Cost at Completion | Scheduled Revenue at Completion |
| Estimated − scheduled | Scheduled Cost Variance | Scheduled Revenue Variance |

Remaining figures go negative when more is logged than scheduled. The at-Completion figures always equal Scheduled Cost and Scheduled Revenue, because both parts use the same rate.

**Example.** Estimated Hours 40, Total Schedule Hours 32, 10 h billable and 2 h non-billable logged, Cost Rate 60, Bill Rate 150. Estimated Cost = **2,400**, Estimated Revenue = **6,000**. Scheduled Cost = **1,920**, Scheduled Revenue = **4,800**. Logged Cost = 12 × 60 = **720**, Logged Revenue = 10 × 150 = **1,500**. Remaining Scheduled Cost = (32 − 12) × 60 = **1,200**; Remaining Scheduled Revenue = (32 − 10) × 150 = **3,300**. Scheduled Cost at Completion = 1,200 + 720 = **1,920**. Scheduled Cost Variance = 2,400 − 1,920 = **480**; Scheduled Revenue Variance = **1,200**.

**Example.** Same assignment with 40 h logged: Remaining Scheduled Cost = (32 − 40) × 60 = **−480**, and Scheduled Cost at Completion is still −480 + 2,400 = **1,920**.

### 7. Filled in automatically

- **Project**: copied from the Klient Task on create, and whenever Hour, the dates, % of Work Schedule, Project Resource, User or Role change.
- **User**: copied from the Project Resource’s User when blank, and re-filled when the Project Resource changes. Entering only a User fills in that user’s Project Resource. Users on non-owner assignments get access to the task; the access is removed when they leave the task’s last assignment. When the task has Create Event ticked, calendar events are created for the user.
- **Owner**: ticked on the first assignment added to a task. The Owner’s User becomes the task’s owner and its resource the task’s Task Assignment Owner. When the task’s owner changes, the tick moves to that user’s assignment, and a new assignment is created if they have none. If the Owner assignment is deleted and no other remains, the task’s owner goes back to the project owner.
- **Billable**: copied from the task on create, and updated on every assignment when the task’s Billable changes. **Recalculate Estimated vs Actuals from Task Assignments to Project** (Klient Utilities) re-copies it for one project or all.

**Example.** A billable Fixed Effort task with 50 Estimated Hours gets its first resource, with no hours entered: the assignment is ticked as Owner, gets Hour = **50** (100%) and Billable ticked, and the task’s owner becomes that resource’s user.

​

## Buttons & Components

### Schedule

A Task Assignment's scheduled hours are managed through its related **Task Assignment Schedule** records, which define the weekly planned hours for the resource. The Total Week Hours from those schedule records roll up into the assignment's **Total Schedule Hours** field, which in turn feeds the Scheduled Cost and Scheduled Revenue forecasts.

​

### Compact Layout

The Task Assignment Compact layout highlights the key fields on the record: Task Assignment Name, Klient Task, Project Resource, Status, Hour, Total Schedule Hours, % of Work Schedule, Total Hours(Logged), Bill Rate, and Cost Rate.

​

### Resource Planner Tooltip

The Resource Planner TA Tooltip field set determines the fields users see when hovering over the information icon of a Task Assignment row in the Resource Planner. By default it displays Status, Start Date, End Date, Role, and Total Schedule Hours.

​

### Task Assignment Record Page

The Task Assignment record page shows the record's key fields in the header, a Details tab with the full record, and a Related tab listing the assignment's Task Assignment Schedules and Timesheet Splits. There is no New button on the Task Assignments list view: assignments are created by assigning a resource to a task.

​

### Schedule tab (Klient Task)

The Schedule tab on the Klient Task record page shows the task's Start Date, Due Date, Estimated Hours, Scheduled Hours and Variance, and is where the task's resource assignments and their weekly scheduled hours are managed. It appears only to users who can edit the task.

​

## Validation Rules

### Hour Cannot Be Negative

Resources cannot be assigned a negative amount of hours.

​

### Role Is Required

A Role is required when assigning a resource to a task.

​

### Task Start Date Rule

When a Task Assignment is created, or its Start Date or End Date is changed, both dates must fall within the parent task's Start Date and Due Date. The rule applies when the task's Scheduling Mode is Fixed Effort or Fixed Duration (or not set). Error: "Start date and End date can not be beyond the task start date and due date."

---

# Related Articles

[Klient Task](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-task-object-reference&tab=helparticle)
[Project Resource](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-resource-object-reference&tab=helparticle)
[Klient Project](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-project-object-reference&tab=helparticle)
[Project Role](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-roles-object-reference&tab=helparticle)
[Project Assignment](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-assignment-object-reference&tab=helparticle)
[Timesheet Split](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=timesheet-split-object-reference&tab=helparticle)
