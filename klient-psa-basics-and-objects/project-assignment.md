---
title: "Project Assignment"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AWrRKAW"
keywords: "staff a resource, book someone on a project, allocate a resource, resource booking, allocation, soft booked pipeline booked, staffing record, who is assigned to a project, planned hours per week, weekly schedule on a project, unfilled role placeholder, bill rate and cost rate, resource plan entry, put a person on a project"
---

# Project Assignment

> Field dictionary, validation rules, layouts, and data model for the Klient PSA Project Assignment object (Krow__Project_Assignment__c).

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AWrRKAW)*

---

##### Table Of Contents

- [Description](#description)

  - [Good to know](#good-to-know)
  - [Data Model](#data-model)

- [Object Details](#object-details)

  - [Field Dictionary](#field-dictionary)
  - [How Calculated Fields Work](#calc)
  - [Buttons & Components](#buttons-components)

    - [Compact Layout](#comp-compact-layout)
    - [AssignmentUI Fields (Field Set)](#comp-assignmentui-fields)
    - [Resource Planner PA Tooltip Fields (Field Set)](#comp-resource-planner-tooltip)

  - [Validation Rules](#validation-rules)

    - [Resource or Role is Required](#vr-resource-or-role)
    - [Role is Required](#vr-role-required)

- [Related Articles](#related-articles)

---

# Project Assignment

A Project Assignment links a Project Resource (or an unfilled Role) to a Klient Project and holds the resource's booking status, rates, weekly scheduled hours, and the financial rollups for that assignment.

---

# Description

The **Project Assignment** object (`Krow__Project_Assignment__c`) represents the staffing of a single Project Resource onto a Klient Project. It is a master-detail child of the Klient Project and stores the booking details for that resource: the assigned Role, the Bill Rate and Cost Rate applied to logged time, the assignment Start and End dates, the planned hours for each day of the week, and the booking Status (Pipeline, Soft Booked, Booked, Closed).

Project Assignments are the backbone of the Resource Planner and the Gantt assignment view. Their weekly day fields feed the per-week **Project Assignment Schedule** records, which in turn roll up into the Total Schedule Hours on the assignment. Hours and amounts logged against the project by the resource are summarized back onto the assignment for reporting on planned versus actual effort, cost, and revenue.

​

## Good to know

- A Project Assignment is a **master-detail child of the Klient Project**. The project lookup is `Krow__Krow_Project__c` (labeled "Klient Project"), **not** `Krow__Project__c` — this is a common gotcha when creating assignments via the API.
- The resource is referenced through **Project Resource** (`Krow__Project_Resource__c`), which points at a Project Resource record — **not** directly at a User. A separate `Krow__User__c` lookup exists for the underlying Salesforce user.
- A **Role is required** on every assignment (enforced by validation), while the **Project Resource is optional**. An assignment with a Role but no Project Resource represents an unfilled booking to be staffed later.
- The **Status** field drives the booking lifecycle: *Pipeline* → *Soft Booked* → *Booked* (default) → *Closed*. This is used in the Resource Planner to distinguish tentative from confirmed bookings.
- The weekday fields (**Mon** through **Sun**) hold the planned hours per day for the assignment; when they are all left blank, they are filled from the Project Resource's work schedule. The **Total Schedule Hours** field sums the weekly Project Assignment Schedule rollups across all seven days.
- **Bill Rate** and **Cost Rate** on the assignment govern the revenue and cost of time logged by the resource on the project, and feed the Scheduled Revenue calculation (Total Schedule Hours × Bill Rate).
- Several fields mirror the parent project for convenience: **Project Status**, **Project Archived**, **Template Project**, and **Placeholder Resource** are formulas that read from the related project or resource.
- When an accounting integration (such as Sage Intacct) is in place, the **Update Accounting System Data** flag and **Intacct Resource Id** coordinate syncing the assignment with the external system.
- **Deleting** a Project Assignment also deletes its related Task Assignments (with their scheduled hours) and Resource Requests. A Project Assignment that already has Timesheet Details or Timesheet Splits logged against it cannot be deleted.

​

## Data Model

The Project Assignment sits between the Klient Project and the resource staffing model. It is a master-detail child of Klient Project, and is itself the parent of weekly schedule and rate records. Below are its key related objects:

| **Related Object** | **API Name** | **Relationship** | **Description** |
| --- | --- | --- | --- |
| Klient Project | `Krow__Project__c` | Master (parent) | The Klient Project this assignment belongs to. Referenced through the `Krow__Krow_Project__c` master-detail field. |
| Project Assignment Schedule | `Krow__Project_Assignment_Schedule__c` | Child (master-detail) | Per-week planned hours for the assignment. The weekday hours on these records roll up into the assignment's Total Schedule Hours fields. |
| Task Assignment | `Krow__Task_Assignment__c` | Child (lookup) | Assignments of the resource to individual tasks within the project, optionally linked back to the Project Assignment. They are deleted when the Project Assignment is deleted. |
| Assignment Rate | `Krow__Assignment_Rate__c` | Child (master-detail) | Date-effective bill and cost rate overrides for the assignment. |
| Project Assignment Utilization | `Krow__Project_Assignment_Utilization__c` | Child (master-detail) | Utilization breakdown records derived from the assignment's scheduled hours. |
| Resource Request | `Krow__Resource_Request__c` | Child (lookup) | Resource requests tied to the assignment; filtered to the same Klient Project as the assignment. They are deleted when the Project Assignment is deleted. |
| Project Timeline | `Krow__Project_Activity__c` | Child (lookup) | Project timeline (activity log) records optionally associated with the assignment. |
| Project Resource | `Krow__Project_Resources__c` | Lookup (parent) | The resource staffed by this assignment, referenced through `Krow__Project_Resource__c`. |
| Project Role | `Krow__Krow_Role__c` | Lookup (parent) | The Role assigned for this booking, referenced through `Krow__Role__c`. |
| User | `User` | Lookup (parent) | The Salesforce user behind the assigned resource, referenced through `Krow__User__c`. |
| Timesheet Detail | `Krow__Timesheet_Detail__c` | Child (lookup) | Time entries logged by the resource against this assignment. A Project Assignment with Timesheet Details cannot be deleted. |
| Timesheet Split | `Krow__Timesheet_Split__c` | Child (lookup) | Splits of the time logged against this assignment. A Project Assignment with Timesheet Splits cannot be deleted. |

---

# Object Details

## Field Dictionary

​ Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Project_Assignment__c | ***Project Assignment*** | ***PA-{0}*** | ***56*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Fields** |  |  |  |
| `Name` | Project Assignment Name | Auto Number (PA-{0}) | System-generated reference number for the assignment, in the format PA-1, PA-2 and so on. It cannot be edited. |
| `Krow__Krow_Project__c` | Klient Project | Master-Detail(Klient Project) | The project this assignment belongs to. Required, and it cannot be changed after saving: to move someone to another project, create a new assignment there. Deleting the project deletes its assignments. The assignment’s currency follows the project’s. |
| `Krow__Project_Resource__c` | Project Resource | Lookup(Project Resource) | The person (Project Resource) staffed by this assignment. Optional: a Role with no resource is an unfilled booking. The lookup suggests active resources, but an inactive one can still be chosen. A resource can hold each Role only once per project. Saving with only a User fills in that user’s Project Resource, creating one if none exists. Choosing a resource fills in several other fields, and changing it hands the work to the new person.<br>⚙ **Setting: controls User, Role, rates and day hours; changing it reassigns linked task work** — [How it works](#calc-resource) |
| `Krow__User__c` | User | Lookup(User) | The Salesforce user behind the Project Resource, filled in and kept in step by Klient PSA. While the assignment is not Closed, this user has access to the project and its tasks.<br>⚙ **Set from the Project Resource’s User** — [How it works](#calc-resource) |
| `Krow__Role__c` | Role | Lookup(Project Role) | The Project Role the resource fills on this project. It is required. If you leave it blank when you pick a resource, Klient PSA fills it from the resource’s Project Role. The Role decides the rates: Bill Rate comes from the project’s Rate Card line for this Role, and Cost Rate from the resource’s rate for this Role. A resource can hold each Role only once per project.<br>⚙ **Setting: controls Bill Rate (Rate Card) and Cost Rate (Resource Role Rate)** — [How it works](#calc-resource) |
| `Krow__Status__c` | Status | Picklist | The booking status: Pipeline, Soft Booked, Booked (the default) or Closed. Assignments that Klient PSA creates for you use the Default Project Assignment Status in Klient Configuration, if one is set. The status is copied to the assignment’s schedules and sets their colour in the Resource Planner, and your utilization settings decide which statuses count as soft-booked or pipeline hours. Closed ends the person’s involvement in the project.<br>⚙ **Setting: controls access and time entry (Closed) and utilization (Soft Booked, Pipeline)** — [How it works](#calc-status) |
| `Krow__IsOwner__c` | Owner | Checkbox | Marks the assignment of the project’s owner. It is unticked by default. Klient PSA ticks it when you choose the project owner on the project create or edit screen. If you change the Project Resource on the Owner assignment, the Project Owner changes to the new resource’s user. The owner’s assignment does not add contributor sharing, because the owner already has access to the project.<br>⚙ **Setting: controls the Project Owner when the resource on this assignment changes** — [How it works](#calc-status) |
| `Krow__Notes__c` | Notes | Long Text Area(32768) | Free-text notes about the assignment, for example staffing context or special arrangements. |
| **Scheduling & Weekly Hours** |  |  |  |
| `Krow__Start_Date__c` | Start Date | Date | First day of the assignment. Copied from the project when both dates are blank on creation; afterwards Klient PSA resets it to the start of the earliest assignment schedule.<br>⚙ **Defaults from Project Start Date; then re-synced from the assignment’s schedules** — [How it works](#calc-schedule) |
| `Krow__End_Date__c` | End Date | Date | Last day of the assignment. Copied from the project when both dates are blank on creation; afterwards reset to the end of the latest schedule, and pulled back when the project closes.<br>⚙ **Defaults from Project End Date; then re-synced from the assignment’s schedules** — [How it works](#calc-schedule) |
| `Krow__Effort__c` | % Effort | Percent(3, 0) | Share of the day hours (Mon to Sun) booked on this project when schedules are generated: 50% of an 8-hour Monday books 4 hours. Blank books the full day hours. On projects with Schedule Resource ticked, changing it rebuilds the schedules. |
| `Krow__Project_Hours__c` | Project Hours | Number(10, 2) | Total hours planned for this resource. Entered hours lay out the schedules from the Start Date; afterwards it is reset to the schedules’ total, so Resource Planner edits replace what you typed.<br>⚙ **Re-synced to the total of the assignment’s schedule hours** — [How it works](#calc-schedule) |
| `Krow__Mon__c` | Mon | Number(4, 2) | Hours per Monday. Copied from the resource’s most recent Work Schedule when all seven day fields are blank. Multiplied by % Effort, the day hours are the pattern for generating schedules; a Resource Schedule covering a date takes precedence. |
| `Krow__Tue__c` | Tue | Number(4, 2) | Hours per Tuesday for this assignment. Defaults, rules and effects are the same as Mon. |
| `Krow__Wed__c` | Wed | Number(4, 2) | Hours per Wednesday for this assignment. Defaults, rules and effects are the same as Mon. |
| `Krow__Thu__c` | Thu | Number(4, 2) | Hours per Thursday for this assignment. Defaults, rules and effects are the same as Mon. |
| `Krow__Fri__c` | Fri | Number(4, 2) | Hours per Friday for this assignment. Defaults, rules and effects are the same as Mon. |
| `Krow__Sat__c` | Sat | Number(4, 2) | Hours per Saturday for this assignment. Defaults, rules and effects are the same as Mon. |
| `Krow__Sun__c` | Sun | Number(4, 2) | Hours per Sunday for this assignment. Defaults, rules and effects are the same as Mon. |
| `Krow__AssignmentUI_Order__c` | AssignmentUI Order | Number(4, 0) | Position of this assignment in the project’s assignment list in the Gantt. Klient PSA sets it: new assignments go after the existing ones, and the numbers update when you drag assignments into a new order. There is no need to edit it by hand.<br>⚙ **Set automatically when assignments are added or reordered in the Gantt** |
| **Schedule Hours Rollups** |  |  |  |
| `Krow__Total_Schedule_Hours__c` | Total Schedule Hours | Formula (Number) | Total hours scheduled on this assignment across all its schedules; blanks count as zero. Drives Scheduled Revenue and the quantity sent to Sage Intacct.<br>⚙ **Formula: Total Sun + Mon + Tue + Wed + Thu + Fri + Sat Schedule Hours** |
| `Krow__Total_Mon_Schedule_Hours__c` | Total Mon Schedule Hours | Roll-Up Summary (SUM Project Assignment Schedule) | Monday hours of all the assignment’s Project Assignment Schedules (its weekly periods), whatever their status. Updates as soon as a schedule is saved or deleted.<br>⚙ **Roll-up: sum of Monday hours on the assignment’s schedules** — [How it works](#calc-schedule) |
| `Krow__Total_Tue_Schedule_Hours__c` | Total Tue Schedule Hours | Roll-Up Summary (SUM Project Assignment Schedule) | Tuesday hours of all the assignment’s Project Assignment Schedules (its weekly periods), whatever their status. Updates as soon as a schedule is saved or deleted.<br>⚙ **Roll-up: sum of Tuesday hours on the assignment’s schedules** — [How it works](#calc-schedule) |
| `Krow__Total_Wed_Schedule_Hours__c` | Total Wed Schedule Hours | Roll-Up Summary (SUM Project Assignment Schedule) | Wednesday hours of all the assignment’s Project Assignment Schedules (its weekly periods), whatever their status. Updates as soon as a schedule is saved or deleted.<br>⚙ **Roll-up: sum of Wednesday hours on the assignment’s schedules** — [How it works](#calc-schedule) |
| `Krow__Total_Thu_Schedule_Hours__c` | Total Thu Schedule Hours | Roll-Up Summary (SUM Project Assignment Schedule) | Thursday hours of all the assignment’s Project Assignment Schedules (its weekly periods), whatever their status. Updates as soon as a schedule is saved or deleted.<br>⚙ **Roll-up: sum of Thursday hours on the assignment’s schedules** — [How it works](#calc-schedule) |
| `Krow__Total_Fri_Schedule_Hours__c` | Total Fri Schedule Hours | Roll-Up Summary (SUM Project Assignment Schedule) | Friday hours of all the assignment’s Project Assignment Schedules (its weekly periods), whatever their status. Updates as soon as a schedule is saved or deleted.<br>⚙ **Roll-up: sum of Friday hours on the assignment’s schedules** — [How it works](#calc-schedule) |
| `Krow__Total_Sat_Schedule_Hours__c` | Total Sat Schedule Hours | Roll-Up Summary (SUM Project Assignment Schedule) | Saturday hours of all the assignment’s Project Assignment Schedules (its weekly periods), whatever their status. Updates as soon as a schedule is saved or deleted.<br>⚙ **Roll-up: sum of Saturday hours on the assignment’s schedules** — [How it works](#calc-schedule) |
| `Krow__Total_Sun_Schedule_Hours__c` | Total Sun Schedule Hours | Roll-Up Summary (SUM Project Assignment Schedule) | Sunday hours of all the assignment’s Project Assignment Schedules (its weekly periods), whatever their status. Updates as soon as a schedule is saved or deleted.<br>⚙ **Roll-up: sum of Sunday hours on the assignment’s schedules** — [How it works](#calc-schedule) |
| **Hours & Financial Tracking** |  |  |  |
| `Krow__Bill_Rate__c` | Bill Rate | Currency(16, 2) | Hourly rate charged for this resource’s work on the project. Defaulted from the Rate Card or the resource; editing it re-rates time not yet approved, and dated Assignment Rates take precedence.<br>⚙ **Defaulted from the Rate Card (by Role) or the resource’s Bill Rate; editable** — [How it works](#calc-resource) |
| `Krow__Cost_Rate__c` | Cost Rate | Currency(16, 2) | Hourly internal cost of this resource’s work. Defaulted from the resource’s rate for the Role; editing it re-rates time not yet approved, and dated Assignment Rates take precedence.<br>⚙ **Defaulted from the resource’s Role Rate or Cost Rate; editable** — [How it works](#calc-resource) |
| `Krow__Scheduled_Revenue__c` | Scheduled Revenue | Formula (Number) | Planned revenue for the assignment. Uses the current Bill Rate only, not dated Assignment Rates, and shows as a plain number without a currency symbol.<br>⚙ **Formula: Total Schedule Hours × Bill Rate (blanks count as zero)** |
| `Krow__Billable_Hours__c` | Billable Hours | Number(16, 2) | Approved billable hours logged on this assignment. Submitted time is not included; see Billable Hours(Logged). Recalculated automatically, so do not edit it by hand.<br>⚙ **Calculated from approved billable time entries** — [How it works](#calc-time) |
| `Krow__Non_Billable_Hours__c` | Non-Billable Hours | Number(16, 2) | Approved non-billable hours logged on this assignment. Time not yet approved is not included. Recalculated automatically.<br>⚙ **Calculated from approved non-billable time entries** — [How it works](#calc-time) |
| `Krow__Billable_Hour_Logged__c` | Billable Hours(Logged) | Number(16, 2) | All billable hours logged on this assignment, whatever their approval status. Unlike Billable Hours, it includes time not yet approved.<br>⚙ **Calculated from all billable time entries, any approval status** — [How it works](#calc-time) |
| `Krow__Total_Hours_Logged__c` | Total Hours (Logged) | Number(16, 2) | All hours logged on this assignment, billable and non-billable, whatever their approval status.<br>⚙ **Calculated from all time entries, any approval status** — [How it works](#calc-time) |
| `Krow__Billable_Amount_Logged__c` | Billable Amount(Logged) | Currency(16, 2) | Bill Amount of all billable time on this assignment, approved or not. Uses the rate stamped on each time entry, not the assignment’s current Bill Rate.<br>⚙ **Calculated from all billable time entries (bill rate × hours), any approval status** — [How it works](#calc-time) |
| `Krow__Billable_Cost_Amount_Logged__c` | Billable Cost Amount(Logged) | Currency(16, 2) | Cost of all billable time on this assignment, approved or not, at each entry’s own cost rate. Non-billable time is not included.<br>⚙ **Calculated from all billable time entries (cost rate × hours), any approval status** — [How it works](#calc-time) |
| `Krow__Total_Billable_Amount__c` | Billable Amount | Currency(16, 2) | Bill Amount of the approved billable time on this assignment. Unapproved time is not included; see Billable Amount(Logged).<br>⚙ **Calculated from approved billable time entries (bill rate × hours)** — [How it works](#calc-time) |
| `Krow__Total_Non_Billable_Amount__c` | Non-Billable Amount | Currency(16, 2) | Approved non-billable time valued at the bill rate: what that time would have been worth, not what it cost.<br>⚙ **Calculated: sum of Bill Amount on approved non-billable time entries** — [How it works](#calc-time) |
| `Krow__Total_Cost_Amount__c` | Total Cost Amount | Currency(16, 2) | Cost of all approved time on this assignment, billable and non-billable. Milestone costs and expenses are not included here; they are on the project.<br>⚙ **Calculated: sum of Cost Amount on approved time entries** — [How it works](#calc-time) |
| `Krow__Close_Time_Entry__c` | Close Time Entry | Checkbox | Tick to stop this resource logging time on the project under this assignment. New time, and changes to the hours, date, project, task, role or billable flag of existing time, are blocked, and the project no longer appears when adding timesheet rows. Time already logged stays and can still be approved. Only time for this assignment’s Role is blocked. Unticked by default.<br>⚙ **Setting: controls whether the resource can log time under this assignment** — [How it works](#calc-status) |
| **Project Context (Formula)** |  |  |  |
| `Krow__Project_Status__c` | Project Status | Formula (Text) | The Project Status of the Klient Project as text, for list views and reports. Blank when the project has no status.<br>⚙ **Formula: Klient Project’s Project Status** |
| `Krow__Project_Archived__c` | Project Archived | Formula (Checkbox) | Ticked when the Klient Project is archived. Keeps archived projects out of views such as the Unassigned Project list view.<br>⚙ **Formula: Klient Project’s Archived** |
| `Krow__Template_Project__c` | Template Project | Formula (Checkbox) | Ticked when the Klient Project is a template. Keeps template assignments out of views such as the Unassigned Project list view.<br>⚙ **Formula: Project Template OR Public Project Template OR Task Template on the Klient Project** |
| `Krow__Placeholder_Resource__c` | Placeholder Resource | Formula (Checkbox) | Ticked when the Project Resource is a placeholder, not yet a named person. Drives the Unassigned Project list view; the Resource Planner can hide these.<br>⚙ **Formula: Project Resource’s Placeholder** |
| **Integration & Sync Fields** |  |  |  |
| `Krow__Intacct_Resource_Id__c` | Intacct Resource Id | Text(30) | Record number of this assignment in Sage Intacct, filled in by the sync. Blank means the next sync creates the record; filled means later syncs update it. Do not edit or copy it.<br>⚙ **Set by the Sage Intacct sync** — [How it works](#calc-intacct) |
| `Krow__Item_Id__c` | Item Id | Text(255) | Optional Sage Intacct item ID. When filled in, the Sage Intacct sync sends it with the assignment; leave it blank if you do not use Intacct items. Changing it on a synced assignment marks the assignment for the next sync. |
| `Krow__Update_Accounting_System_Data__c` | Update Accounting System Data | Checkbox | Ticked by Klient PSA when a synced field changes on an assignment already in Sage Intacct; unticked when the next sync succeeds, and left ticked after a failure so it is retried.<br>⚙ **Set by Klient PSA for the Sage Intacct sync** — [How it works](#calc-intacct) |
| `Krow__Sync_Time_Rollup__c` | Sync Time Rollup | Checkbox | System flag: this assignment’s time totals are waiting to be recalculated. Ticked when linked time changes and cleared when the recalculation finishes. Do not change it by hand.<br>⚙ **Set and cleared by Klient PSA’s time rollup** — [How it works](#calc-time) |
| `Krow__Sync_Result__c` | Sync Result | Long Text Area(32768) | Last message from Klient PSA automation: the Sage Intacct sync result, or an error from the time rollup. A full time-rollup reset clears it.<br>⚙ **Written by the Sage Intacct sync and the time rollup** — [How it works](#calc-intacct) |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | The unique Salesforce ID of this Project Assignment record. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | The currency of the assignment’s amounts in a multi-currency org. Klient PSA always sets it to the currency of the Klient Project when the assignment is created or saved, so amounts and rates are held in the project’s currency. |
| `CreatedById` | Created By ID | Lookup(User) | User who created this record. |
| `CreatedDate` | Created Date | Date/Time | When this record was created. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | User who last modified this record. Automatic updates, such as time rollups, can also change it. |
| `LastModifiedDate` | Last Modified Date | Date/Time | When this record was last modified, by a user or by Klient PSA automation such as the time rollup or the Sage Intacct sync. |

## How Calculated Fields Work

Fields with a **⚙** line in the Field Dictionary are filled in, calculated or acted on by Klient PSA. Two rules apply throughout:

- **Typed values are replaced.** If you type into a calculated field (for example Project Hours, End Date or Billable Hours), the next recalculation overwrites it.
- **Many updates run in the background.** Dates, Project Hours, time totals and rate changes are applied a few moments after the save. Refresh the page if a figure has not moved yet.

### 1. Filled in from the Project Resource and Role

When an assignment is saved with a Project Resource, Klient PSA fills in the fields below. In multi-currency orgs, rates are converted to the project’s currency.

| **Field** | **When the assignment is created** | **Later** |
| --- | --- | --- |
| User | The resource’s User | Refilled when the Project Resource changes, and updated in the background when the User on the Project Resource record changes |
| Role | The resource’s Project Role, if left blank | Yours to change; it re-applies the rates below |
| Bill Rate | If blank or 0: the resource’s Bill Rate. Then, if the project has a Rate Card with a line for the Role, that line’s rate replaces it. | The Rate Card rate is applied again when the Role changes or the project’s Rate Card changes |
| Cost Rate | If blank or 0: the resource’s Resource Role Rate for the Role, else the resource’s Cost Rate | Cleared and filled again when the resource changes; looked up again when the Role changes (kept if no rate is found) |
| Mon to Sun | Only when all seven are blank: the resource’s most recent Work Schedule | Copied again on a resource change, only if all seven are blank |

- **Exceptions**: assignments created by syncing a project from a Proposal keep the proposal line’s rate, and assignments created by splitting an assignment keep the original rate.
- **Only a User entered**: Klient PSA finds that user’s Project Resource and fills it in. If none exists, it creates one named after the user, with the assignment’s Cost Rate and Role.
- **One per Role**: a resource can hold each Role once per project. A second one is rejected with "Project Assignment already exists for this Resource and Role."
- **Changing the resource** hands the work over: Task Assignments linked to the assignment, and those the old resource held for the same Role on the project’s tasks, move to the new resource; scheduled hours on timesheets move across; access to the project and its tasks moves to the new user; and on the Owner assignment the Project Owner changes too.
- **Editing Bill Rate or Cost Rate** updates, in the background, the rates on the resource’s time on this project whose timesheet is not Approved, and on their task assignments. Approved time keeps its rate. New time takes its rate from a matching dated Assignment Rate if one exists, otherwise from the assignment. A rate entered in mass time entry for the resource and project also updates Bill Rate.

**Example.** The resource has a Bill Rate of 120, a Cost Rate of 60 and a Resource Role Rate of 70 for Consultant. The project’s Rate Card has a Consultant line at 150. A new Consultant assignment saved with blank rates gets Bill Rate = **150** and Cost Rate = **70**. Without the Rate Card line, Bill Rate would be **120**.

**Example.** Bill Rate is changed from 150 to 160. 10 h on an approved timesheet keep their Bill Amount of **1,500**; 5 h on a submitted timesheet are re-rated to **800**.

### 2. Dates, Project Hours and schedules

The assignment’s planned work is held in weekly **Project Assignment Schedule** records. The assignment fields both shape those schedules and are kept in step with them.

- **New assignment**: only when both Start Date and End Date are blank are they copied from the project’s Project Start Date and Project End Date. Setting only one leaves the other blank.
- **Generating schedules**: each day gets day hours (Mon to Sun) × % Effort ÷ 100; a blank % Effort means the full day hours, and a Resource Schedule covering the date takes precedence. With Project Hours above 0, days are filled from the Start Date until Project Hours are used up, and End Date moves to that last day. With Project Hours blank or 0, every day from Start Date to End Date is booked. If all seven day fields are 0 and Project Hours is entered, no schedules are generated.
- **Rebuild**: on projects with **Schedule Resource** ticked, changing Start Date, End Date, Project Hours, % Effort or any day field deletes the assignment’s schedules and generates them again, as long as Start Date is filled in.
- **Re-sync**: whenever schedules are created, changed or deleted (in the Resource Planner, by schedule generation, or from task schedules when Sync Project/Task Schedules is ticked), Start Date becomes the earliest schedule start, End Date the latest schedule end, and Project Hours the total of all schedule hours. With no schedules left, the dates return to the project’s dates and Project Hours becomes 0.
- **Project closure** pulls End Date back to the close date on assignments that run past it.
- **Totals**: each Total <Day> Schedule Hours is a Salesforce roll-up of every schedule, whatever its status, and updates immediately. Total Schedule Hours adds the seven; Scheduled Revenue = Total Schedule Hours × Bill Rate.

**Example.** Mon to Fri = 8, % Effort = 50, Project Hours = 30, Start Date = Monday 5 January. Each day gets 4 h: week 1 takes 20 h, and week 2 takes Mon 4, Tue 4 and Wed 2. End Date becomes **Wednesday 14 January**, whatever was entered before.

**Example.** Mon to Fri = 8, % Effort = 100, Project Hours = 20: Mon 8, Tue 8, Wed 4. If a manager then adds 4 h on Thursday in the Resource Planner, Project Hours becomes **24**.

**Example.** Two weekly schedules of 8 h Monday to Friday: each Total <Day> Schedule Hours for a weekday is 16, so Total Schedule Hours = **80**. With a Bill Rate of 150, Scheduled Revenue = **12,000**.

### 3. Hours and amounts from time entries

These totals add up the time entries (Timesheet Split) linked to the assignment with more than 0 hours. Amounts use each entry’s own Bill Amount or Cost Amount, so they reflect the rate on the time, not the assignment’s current rate. Milestone costs and expenses are not included.

| **Field** | **Adds up** | **Entries** |
| --- | --- | --- |
| Total Hours (Logged) | All hours | Any approval status |
| Billable Hours(Logged), Billable Amount(Logged) | Hours / Bill Amount of billable entries | Any approval status |
| Billable Cost Amount(Logged) | Cost Amount of billable entries | Any approval status |
| Billable Hours, Non-Billable Hours | Hours of billable / non-billable entries | Approved |
| Billable Amount | Bill Amount of billable entries | Approved |
| Non-Billable Amount | Bill Amount of non-billable entries (their value, not a cost) | Approved |
| Total Cost Amount | Cost Amount of all entries, billable and non-billable | Approved |

**When totals refresh.** When linked time is created, edited or deleted, Klient PSA ticks **Sync Time Rollup** and a background job rebuilds the totals from zero, then unticks it. With **Enable Batch Actuals Update With Sch Job** ticked in Klient Configuration, the rebuild waits for the scheduled rollup job instead. With **Disable Time Rollup** ticked, saving time does not refresh the totals. Admins can force a full recalculation from the Klient PSA Utilities page.

**Example.** Entries: 10 h billable Approved (bill rate 100, cost rate 60), 5 h billable Submitted (same rates), 4 h non-billable Approved. Total Hours (Logged) = **19**, Billable Hours(Logged) = **15**, Billable Amount(Logged) = **1,500**, Billable Cost Amount(Logged) = **900**, Billable Hours = **10**, Non-Billable Hours = **4**, Billable Amount = **1,000**.

**Example.** Approved: 10 h billable at a cost rate of 50 = 500, and 4 h non-billable at 50 = 200. Another 3 h is only submitted. Total Cost Amount = **700**. Approved non-billable time of 4 h at a bill rate of 100 and 2 h at 120 gives Non-Billable Amount = **640**.

### 4. Status, Owner and closing time entry

- **Status** is copied to all the assignment’s schedules, which colour the Resource Planner bars. Assignments Klient PSA creates (project create or edit team, project clone, planner split) use **Default Project Assignment Status** in Klient Configuration when it is filled in.
- **Utilization**: hours of assignments whose Status is listed in **RU Soft Booked Hours Status** count as soft-booked hours, and those in **RU Pipeline Hours Status** as pipeline hours (both in Klient Configuration, set to Soft Booked and Pipeline on install). A Role must be filled in.
- **Closed**: every Task Assignment linked to the assignment is set to Closed, the user loses contributor access to the project and its tasks, and the assignment drops out of the My Projects quick view and the lists of people who can be given tasks. It is also treated as closed for time entry. Moving back to another status gives the access back. Closing a project sets its open assignments to Closed and pulls their End Date back to the close date.
- **Close Time Entry** blocks time for this assignment’s Role: saving new time, or changing the hours, date, project, task, role or billable flag of existing time, fails with a message that a related Project Assignment is closed for time entry. Changing only the approval status is allowed. Time with no role is blocked only when all the resource’s open assignments on the project are closed. The Jira app will not log time against it either. The Klient Project and Task have their own Close Time Entry boxes; project closure ticks the project’s, not the assignment’s.
- **Reopening**: when an approver moves time from the Mass Timesheet Approvals & Operations screen onto a project where the resource’s only assignment is closed, Klient PSA sets it back to Booked and unticks Close Time Entry.
- **Owner** is ticked on the owner’s assignment (created if missing, others unticked) when the project owner is chosen on the project create or edit screen, and project cloning carries it over. Changing the resource on that assignment makes the new resource’s user the Project Owner. The Jira integration uses this assignment’s resource when setting up the project in Jira.

**Example.** Anna has two assignments on Project X: Consultant, with Close Time Entry ticked, and Architect, unticked. She can still log time as Architect, but saving time as Consultant fails. The 12 h she logged as Consultant last week can still be approved, but changing them to 10 h is blocked.

### 5. Sage Intacct sync

These fields are used only when **Sync Projects** and **Sync Project Assignments** are ticked in Intacct Integration. An assignment is sent when its Project Resource has an Intacct Employee Id and its Klient Project has an Intacct Project Id. The sync sends Start Date, Bill Rate, Item Id, a description made of the Project Assignment Name and Role, and Total Schedule Hours as the estimated quantity.

- **Intacct Resource Id** blank: the record is created in Intacct and its number stored here. A user edit of an assignment with a blank Intacct Resource Id sends the create straight away. Filled: later syncs update that record.
- **Update Accounting System Data** is ticked when a user (not a background job or the sync) changes Project Resource, Start Date, Bill Rate, Project Assignment Name, Role or Item Id on an assignment that already has an Intacct Resource Id. The scheduled sync sends every ticked assignment; the manual sync utility also sends those with a blank Intacct Resource Id.
- **Sync Result** shows "Last Synced Date : <date>" followed by "Record Synced Successfully" (the box is unticked) or "Error :- <message>" (the box stays ticked and the assignment is retried). Time rollup errors are also written here, and a full time-rollup reset clears it.

**Example.** PA-12 has a Bill Rate of 150 and 80 Total Schedule Hours. The first sync creates it in Intacct and stores the returned number in Intacct Resource Id. A manager then changes Bill Rate to 160: Update Accounting System Data is ticked, the next sync sends 160 and 80 hours, unticks the box and writes "Record Synced Successfully" to Sync Result.

​

## Buttons & Components

The Project Assignment object has no custom buttons. The **New** button is hidden on the Project Assignment list view and related lists; assignments are normally created from the project (for example in the Resource Planner or the Gantt). Editing and deleting use the standard Salesforce actions. In Salesforce Classic only, **Delete** opens a Delete Project Assignment confirmation window that warns when related Task Assignments or Resource Requests will also be deleted; in Lightning Experience and on mobile the standard Delete is used. In every case, deleting an assignment also deletes its Task Assignments and Resource Requests, and an assignment with logged time (Timesheet Details or Timesheet Splits) cannot be deleted. The record page is the **Project Assignment Record Page**, a standard page with a highlights panel, a Details tab and a Related tab. The following layout components and field sets shape how the object appears in the Klient app.

### Compact Layout

The **Project Assignment Compact Layout** highlights the key identifying fields on the record: Project Assignment Name, Project Resource, Role, Start Date, End Date, and Total Schedule Hours.

​

### AssignmentUI Fields (Field Set)

The **AssignmentUI Fields** field set defines the column headers of the Gantt assignment view. Its displayed fields are Project Resource, Role, Bill Rate, Cost Rate, Project Hours, Start Date, End Date, and Status.

​

### Resource Planner PA Tooltip Fields (Field Set)

The **Resource Planner PA Tooltip Fields** field set determines the fields users see when hovering over the "i" icon of a Project Assignment row in the Resource Planner. Its displayed fields include the parent project's Account, Project Status, Name and Sub-Status, along with the assignment's Role, Project Status, Project Hours, and Total Schedule Hours.

​

## Validation Rules

### Resource or Role is Required

Either the Project Resource or the Role field must be filled. An assignment cannot be saved with both left blank. (Error: "Either Resource or Role field must be filled".)

​

### Role is Required

The Role field is required on every project assignment resource. An assignment cannot be saved without a Role. (Error: "A role is required for each project assignment resource".)

​

*Note: a third rule, "Role Cannot Be Inactive", exists on the object but is currently inactive and is therefore not enforced.*

---

# Related Articles

[Klient Project](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-project-object-reference&tab=helparticle)
[Project Role](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-roles-object-reference&tab=helparticle)
[Project Resource](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-resource-object-reference&tab=helparticle)
[Task Assignment](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=task-assignment-object-reference&tab=helparticle)
[Timesheet Detail](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=timesheet-detail-object-reference&tab=helparticle)
[Timesheet Split](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=timesheet-split-object-reference&tab=helparticle)
