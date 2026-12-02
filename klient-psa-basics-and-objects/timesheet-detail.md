---
title: "Timesheet Detail"
type: "Help Article"
feature: ""
category: ""
published: "2026-10-13"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AX4LKAW"
keywords: "timesheet line with daily hours, sun through sat hours, timesheet detail fields, pto and holiday timesheet lines, day notes, punch clock in out times, total billable formula, task and milestone lookups filtered, time entry line record, project task account required, parent task name timesheet, timesheet columns, field set klient task fields"
---

# Timesheet Detail

> Object reference for Krow__Timesheet_Detail__c (Timesheet Detail) in Klient PSA: a weekly Timesheet line capturing daily hours, rates, notes and PTO/holiday flags.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AX4LKAW)*

---

##### Table Of Contents

- [Description](#description)

  - [Good to know](#good-to-know)
  - [Data Model](#data-model)

- [Object Details](#object-details)

  - [Field Dictionary](#field-dictionary)
  - [How Calculated Fields Work](#calc)
  - [Buttons & Components](#buttons-components)

    - [Timesheet Grid](#comp-timesheet-grid)
    - [Day Notes](#comp-day-notes)
    - [Compact Layout](#comp-compact-layout)
    - [Timesheet Detail Record Page](#comp-record-page)

  - [Field Sets](#field-sets)

    - [Timesheet Detail Fieldset](#fs-timesheet-detail)
    - [Mobile Timesheet Detail Fieldset](#fs-mobile)

  - [Validation Rules](#validation-rules)

    - [Account Required](#vr-account-required)
    - [Milestone Required](#vr-milestone-required)
    - [Project Required](#vr-project-required)
    - [Task Required](#vr-task-required)

- [Related Articles](#related-articles)

---

# Timesheet Detail Object - Klient PSA Basics

A Timesheet Detail is a single line on a weekly Timesheet. It records the hours a resource logs against one Project, Task and Milestone, broken down day by day across the week.

---

# Description

The **Timesheet Detail** object (`Krow__Timesheet_Detail__c`) represents an individual time-entry line within a weekly Timesheet. Each Timesheet Detail captures the daily hours (Sunday through Saturday) that a resource records for a specific combination of Klient Project, Klient Task and Milestone, along with the associated bill and cost rates used to derive billable and cost amounts.

Timesheet Detail is a detail (child) record of the **Timesheet** object through a master-detail relationship, so each line inherits its sharing from the parent Timesheet and is summarized at the Timesheet level. In addition to standard project time, Timesheet Detail lines also represent time off and holiday entries, and can store punch-clock in/out times when punch tracking is enabled.

​

## Good to know

- Each Timesheet Detail belongs to one **Timesheet** (`Krow__Timesheet__c`) through a master-detail relationship. Because the object's sharing is controlled by its parent, a Timesheet Detail has no separate owner and cannot exist without a Timesheet.
- The seven day fields — **Sun**, **Mon**, **Tue**, **Wed**, **Thu**, **Fri** and **Sat** — hold the hours logged on each day of the week. **Total Hours** (`Krow__Total_Hours__c`) is a formula that adds the seven days together.
- The **Klient Task** (`Krow__Task__c`) lookup is filtered so only tasks belonging to the selected **Klient Project** (`Krow__Project__c`) can be chosen, and the **Milestone** (`Krow__Milestone__c`) lookup only shows tasks flagged as milestones.
- Billing amounts are derived: **Total Billable** (`Krow__Total_Billable__c`) is Bill Rate multiplied by Total Hours, and **Total Cost** (`Krow__Total_Cost__c`) is Cost Rate multiplied by Total Hours.
- Lines created from time off or company holidays are flagged by **Is From PTO** (`Krow__Is_From_PTO__c`) and **Is From Holidays** (`Krow__Is_From_Holidays__c`). The required-field validation rules skip these lines, so PTO and holiday entries do not require a Project, Task, Milestone or Account.
- The Project, Task, Milestone and Account requirements are governed by the **Klient Timesheet Configuration** custom setting (Project Required, Task Required, Milestone Required and Account Required) — each becomes mandatory only when its corresponding setting is enabled.
- When punch-clock tracking is used, the **Punch In** (`Krow__Punch_In__c`) and **Punch Out** (`Krow__Punch_Out__c`) date/time fields capture clock events for the **Punch Date** (`Krow__Punch_Date__c`).
- Field history tracking is enabled on the object, including the **Bill Rate** and **Cost Rate** fields, so rate changes can be audited over time.

​

## Data Model

The Timesheet Detail object is a detail record of the Timesheet object and references several project execution records. Below are its key parent and related objects:

| **Related Object** | **Object API Name** | **Field on Timesheet Detail** | **Relationship** |
| --- | --- | --- | --- |
| Timesheet | `Krow__Timesheet__c` | `Krow__Timesheet__c` | Master-detail parent. The weekly Timesheet this line belongs to. |
| Klient Project | `Krow__Project__c` | `Krow__Project__c` | Lookup. The Klient Project the logged time applies to. |
| Klient Task | `Krow__Task__c` | `Krow__Task__c` | Lookup, filtered to tasks of the selected Project. The Task the time is logged against. |
| Project Assignment | `Krow__Project_Assignment__c` | `Krow__Project_Assignment__c` | Lookup. The Project Assignment that links the resource to the project. |
| Project Resource | `Krow__Project_Resources__c` | `Krow__Project_Resource__c` | Lookup. The Project Resource who logged the time. |
| Time Off | `Krow__Time_Off__c` | `Krow__Time_Off__c` | Lookup. The Time Off request this line was generated from, when applicable. |
| Holiday Dates | `Krow__Holiday_Dates__c` | `Krow__Holiday_Dates__c` | Lookup. The Holiday Dates record this line was generated from, when applicable. |
| Klient Task (Milestone) | `Krow__Task__c` | `Krow__Milestone__c` | Lookup through the Milestone field, filtered to Tasks flagged as a Milestone. The milestone Task this line is associated with. |
| Account | `Account` | `Krow__Account__c` | Lookup. The customer Account the time is for, usually copied from the Klient Project. |
| User | `User` | `Krow__User__c` | Lookup. The Salesforce user the time belongs to (the Project Resource's user). |
| Project Role | `Krow__Krow_Role__c` | `Krow__Project_Role__c` | Lookup. The role the time is worked in; it decides which rates apply. |
| Timesheet Split | `Krow__Timesheet_Split__c` | `Krow__Timesheet_Detail__c` (on Timesheet Split) | Child (lookup from Timesheet Split). The daily Timesheet Splits created from this line, shown in the Timesheet Splits related list. Deleting a Timesheet Detail also deletes its Timesheet Splits. The delete is blocked while any of its splits that has hours, or its Timesheet, is Approved. It is also blocked while they are Submitted or Re-submitted, unless the user has **Timesheet Admin** (`Krow__Timesheet_Admin__c`) ticked in Klient Timesheet Configuration (`Krow__Krow_Timesheet_Configuration__c`). Error message: "This timesheet entry cannot be deleted because the related timesheet splits are submitted or approved. Please recall the approval before deleting." |

---

# Object Details

## Field Dictionary

​ Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Timesheet_Detail__c | ***Timesheet Detail*** | ***a1a*** | ***50*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Core Information** |  |  |  |
| `Name` | Timesheet Detail Name | Auto Number (TD{00000000}) | System-generated reference number for the line, in the format TD00000001. It cannot be edited. |
| `Krow__Timesheet__c` | Timesheet | Master-Detail(Timesheet) | The weekly Timesheet this line belongs to. Klient PSA finds or creates it when the line is saved, so a typed value is replaced. Removing a Timesheet’s last line deletes the Timesheet.<br>⚙ **Set automatically from the Project Resource and Week Start Date** — [How it works](#calc-timesheet) |
| `Krow__Account__c` | Account | Lookup(Account) | The customer Account the time is for. The Klient Project’s Account overwrites any value entered. Account Required (Klient Timesheet Configuration) makes it mandatory.<br>⚙ **Copied from the Klient Project’s Account, or the Klient Task’s when there is no project** — [How it works](#calc-defaults) |
| `Krow__Project__c` | Klient Project | Lookup(Klient Project) | The Klient Project the time is logged against. It decides the Project Assignment, Project Role, rates and Account. Project Required (Klient Timesheet Configuration) makes it mandatory.<br>⚙ **Filled in from the Klient Task’s project when left blank** — [How it works](#calc-defaults) |
| `Krow__Task__c` | Klient Task | Lookup(Klient Task) | The Klient Task the time is logged against (only tasks on the selected Klient Project). Tasks closed for time entry are rejected. Task Required (Klient Timesheet Configuration) makes it mandatory.<br>⚙ **Filled in from the Milestone when left blank** — [How it works](#calc-defaults) |
| `Krow__Milestone__c` | Milestone | Lookup(Klient Task) | A milestone (a Klient Task with Milestone? ticked) the time relates to. If Klient Task is blank, the Milestone is copied into it. Milestone Required (Klient Timesheet Configuration) makes it mandatory; time off and holiday lines are exempt. |
| `Krow__User__c` | User | Lookup(User) | The Salesforce user the time belongs to. Set once, when the line is created, from the Project Resource’s User (or the person saving). It can differ from whoever entered the time, for example a timesheet admin. |
| `Krow__Project_Resource__c` | Project Resource | Lookup(Project Resource) | The resource whose time this is. If blank on create, it is filled in from the User (or the person saving). It decides which Timesheet the line goes on and which assignment, role and rates apply; changing it re-runs the rate look-up. |
| `Krow__Project_Assignment__c` | Project Assignment | Lookup(Project Assignment) | The resource’s assignment on the Klient Project this time is charged to; it supplies the Bill Rate and Cost Rate. Blank on Global Projects with no assignment. It cannot be deleted while lines use it.<br>⚙ **Picked from the resource’s open Project Assignment for the project and role** — [How it works](#calc-rates) |
| `Krow__Project_Role__c` | Project Role | Lookup(Project Role) | The role the time is worked in; it decides which assignment and rates apply. If the resource has more than one open role on the task or project, a role must be chosen or the line is rejected.<br>⚙ **Filled in from the Task Assignment, Project Assignment or resource default when blank** — [How it works](#calc-rates) |
| **Daily Hours** |  |  |  |
| `Krow__Sun__c` | Sun | Number(4, 2) | Hours worked on Sunday, in decimal hours (for example 7.5); a blank is saved as 0. Each day above 0 creates a Timesheet Split dated that day, used by reports, approvals and billing. Only days between Week Start Date and Week End Date count. |
| `Krow__Mon__c` | Mon | Number(4, 2) | Hours worked on Monday, in decimal hours (for example 7.5); a blank is saved as 0. Each day above 0 creates a Timesheet Split dated that day, used by reports, approvals and billing. Only days between Week Start Date and Week End Date count. |
| `Krow__Tue__c` | Tue | Number(4, 2) | Hours worked on Tuesday, in decimal hours (for example 7.5); a blank is saved as 0. Each day above 0 creates a Timesheet Split dated that day, used by reports, approvals and billing. Only days between Week Start Date and Week End Date count. |
| `Krow__Wed__c` | Wed | Number(4, 2) | Hours worked on Wednesday, in decimal hours (for example 7.5); a blank is saved as 0. Each day above 0 creates a Timesheet Split dated that day, used by reports, approvals and billing. Only days between Week Start Date and Week End Date count. |
| `Krow__Thu__c` | Thu | Number(4, 2) | Hours worked on Thursday, in decimal hours (for example 7.5); a blank is saved as 0. Each day above 0 creates a Timesheet Split dated that day, used by reports, approvals and billing. Only days between Week Start Date and Week End Date count. |
| `Krow__Fri__c` | Fri | Number(4, 2) | Hours worked on Friday, in decimal hours (for example 7.5); a blank is saved as 0. Each day above 0 creates a Timesheet Split dated that day, used by reports, approvals and billing. Only days between Week Start Date and Week End Date count. |
| `Krow__Sat__c` | Sat | Number(4, 2) | Hours worked on Saturday, in decimal hours (for example 7.5); a blank is saved as 0. Each day above 0 creates a Timesheet Split dated that day, used by reports, approvals and billing. Only days between Week Start Date and Week End Date count. |
| `Krow__Total_Hours__c` | Total Hours | Formula (Number) | Total hours on the line for the week, blank days counted as 0. It is summed into Timesheet Hours on the parent Timesheet.<br>⚙ **Formula: Sun + Mon + Tue + Wed + Thu + Fri + Sat** |
| **Daily & Weekly Notes** |  |  |  |
| `Krow__Sun_Note__c` | Sun Note | Long Text Area(32768) | A comment about Sunday’s work. It is copied to the Time Comments of that day’s Timesheet Split (the Weekly Note is used when it is blank) and is cleared if that day’s hours are removed. |
| `Krow__Mon_Note__c` | Mon Note | Long Text Area(32768) | A comment about Monday’s work. It is copied to the Time Comments of that day’s Timesheet Split (the Weekly Note is used when it is blank) and is cleared if that day’s hours are removed. |
| `Krow__Tue_Note__c` | Tue Note | Long Text Area(32768) | A comment about Tuesday’s work. It is copied to the Time Comments of that day’s Timesheet Split (the Weekly Note is used when it is blank) and is cleared if that day’s hours are removed. |
| `Krow__Wed_Note__c` | Wed Note | Long Text Area(32768) | A comment about Wednesday’s work. It is copied to the Time Comments of that day’s Timesheet Split (the Weekly Note is used when it is blank) and is cleared if that day’s hours are removed. |
| `Krow__Thu_Note__c` | Thu Note | Long Text Area(32768) | A comment about Thursday’s work. It is copied to the Time Comments of that day’s Timesheet Split (the Weekly Note is used when it is blank) and is cleared if that day’s hours are removed. |
| `Krow__Fri_Note__c` | Fri Note | Long Text Area(32768) | A comment about Friday’s work. It is copied to the Time Comments of that day’s Timesheet Split (the Weekly Note is used when it is blank) and is cleared if that day’s hours are removed. |
| `Krow__Sat_Note__c` | Sat Note | Long Text Area(32768) | A comment about Saturday’s work. It is copied to the Time Comments of that day’s Timesheet Split (the Weekly Note is used when it is blank) and is cleared if that day’s hours are removed. |
| `Krow__Weekly_Note__c` | Weekly Note | Long Text Area(32768) | A note for the whole week on this line, entered in Full Week Entry mode on My Timesheets or on the mobile timesheet. A day with no note of its own takes it as its time comment. |
| **Billing & Financials** |  |  |  |
| `Krow__Billable__c` | Billable | Checkbox | Marks the hours on this line as billable. When the line is created it is filled in from the Klient Task’s Billable box (or else the Milestone’s, or else the Klient Project’s); users can change it on My Timesheets unless Disable Billable Flag hides it. Ticking a project’s Billable box ticks all its lines. The value is copied to every daily Timesheet Split, and only billable splits count as billable hours and are invoiced.<br>⚙ **Setting: copied to the daily Timesheet Splits; drives billable hours and invoicing** — [How it works](#calc-splits) |
| `Krow__Bill_Rate_New__c` | Bill Rate | Currency(18, 2) | The hourly bill rate for this line. Klient PSA fills it in when the line is saved and updates it when assignment or task rates change; approved time is normally left unchanged.<br>⚙ **From Task Rate, Project Assignment / Assignment Rate, Rate Card or Project Resource** — [How it works](#calc-rates) |
| `Krow__Bill_Rate_Amount_New__c` | Bill Rate Amount | Formula (Currency) | The bill value of the line. Blanks count as zero, so it shows 0.00 rather than blank; otherwise the same as Total Billable.<br>⚙ **Formula: Bill Rate x Total Hours (blanks treated as zero)** |
| `Krow__Cost_Rate_New__c` | Cost Rate | Currency(18, 2) | The hourly cost rate for this line. Klient PSA fills it in when the line is saved and updates it when assignment rates change; Task Rate never affects it. Approved time is normally left unchanged.<br>⚙ **From Project Assignment / Assignment Rate, else the Project Resource’s Cost Rate** — [How it works](#calc-rates) |
| `Krow__Cost_Rate_Amount_New__c` | Cost Rate Amount | Formula (Currency) | The cost of the line. Blanks count as zero; it is the same value as Total Cost.<br>⚙ **Formula: Cost Rate x Total Hours (blanks treated as zero)** |
| `Krow__Total_Billable__c` | Total Billable | Formula (Currency) | The bill value of the line; blank when Bill Rate is blank. It ignores the Billable box, so non-billable lines have a value too.<br>⚙ **Formula: Bill Rate x Total Hours (blank if Bill Rate is blank)** |
| `Krow__Total_Cost__c` | Total Cost | Formula (Currency) | The cost of the line, blanks counted as zero; the same result as Cost Rate Amount.<br>⚙ **Formula: Cost Rate x Total Hours (blanks treated as zero)** |
| `Krow__Hold_For_Billing__c` | Hold For Billing | Checkbox | Tick to keep this line’s time off invoices for now. The value is copied to Hold for Billing on each daily Timesheet Split. Invoice generation skips held splits only when Enable Hold for Billing (Klient Invoice) is ticked; with that setting off, the box has no effect. Unticked by default. To edit it on My Timesheets, an administrator adds it to the Timesheet Detail Fieldset.<br>⚙ **Setting: keeps the time off invoices when Enable Hold for Billing (Klient Invoice) is on** — [How it works](#calc-splits) |
| **Time Off & Holidays** |  |  |  |
| `Krow__Time_Off__c` | Time Off | Lookup(Time Off) | The approved Time Off request this line was created from. Lines are only created when Include PTO on Timesheets is ticked. Cleared if the Time Off record is deleted.<br>⚙ **Set automatically when a Time Off request is approved (Include PTO on Timesheets)** — [How it works](#calc-pto) |
| `Krow__Holiday_Dates__c` | Holiday Dates | Lookup(Holiday Dates) | The holiday on the resource’s Holiday Schedule this line was created for (Include Holidays on Timesheets ticked). Cleared if the Holiday Dates record is deleted.<br>⚙ **Set automatically from the resource’s Holiday Schedule (Include Holidays on Timesheets)** — [How it works](#calc-pto) |
| `Krow__Is_From_PTO__c` | Is From PTO | Checkbox | Ticked automatically on lines created from an approved Time Off request. Do not tick it by hand. When it is ticked: the line is read-only on My Timesheets, it is left out when the previous week is copied and in the mass timesheet operations screen, and the Account Required, Project Required, Milestone Required and Task Required rules do not apply. When time is rebuilt, the line’s splits keep an Approved status.<br>⚙ **Setting: set by Time Off approval; read-only line, skips required-field rules** — [How it works](#calc-pto) |
| `Krow__Is_From_Holidays__c` | Is From Holidays | Checkbox | Ticked automatically on lines created from a holiday on the resource’s Holiday Schedule. Do not tick it by hand. When ticked: the Account Required, Project Required, Milestone Required and Task Required rules do not apply, the line is left out when the previous week is copied and in the mass timesheet operations screen, and its hours count as holiday hours in utilization. When time is rebuilt, its splits keep an Approved status.<br>⚙ **Setting: set from the Holiday Schedule; skips required-field rules; holiday hours** — [How it works](#calc-pto) |
| **Punch Clock** |  |  |  |
| `Krow__Punch_Date__c` | Punch Date | Date | The date the resource punched in on this line. Set automatically from the punch-in when the Punch Time setting (Klient Timesheet Configuration) is on.<br>⚙ **Set from the punch-in (Punch Time setting in Klient Timesheet Configuration)** — [How it works](#calc-punch) |
| `Krow__Punch_In__c` | Punch In | Date/Time | When the resource started work. Stamped when the user clicks Punch In on My Timesheets or the mobile timesheet, and editable. Used only when Punch Time is ticked.<br>⚙ **Stamped on punch-in (Punch Time setting), editable** — [How it works](#calc-punch) |
| `Krow__Punch_Out__c` | Punch Out | Date/Time | When the resource stopped work. Stamped on Punch Out and editable; saving it writes the hours into the day fields. Punch In filled with Punch Out blank is an open punch.<br>⚙ **Stamped on punch-out; fills day hours from Punch In to Punch Out** — [How it works](#calc-punch) |
| `Krow__Punch_Comments__c` | Punch Comments | Long Text Area(32768) | A comment entered with a punch on My Timesheets or the mobile timesheet. When the punch-out is saved, it is copied into the note of each day that receives punched hours. |
| **Dates & Integration** |  |  |  |
| `Krow__Week_Start_Date__c` | Week Start Date | Date | The first date covered by this line. It decides the parent Timesheet and which Assignment Rate applies; changing it re-runs the rates. A month-end split can make it start mid-week.<br>⚙ **Set from the timesheet week; split at month end when Enable Timesheet Split By Month is on** — [How it works](#calc-timesheet) |
| `Krow__Week_End_Date__c` | Week End Date | Date | The last date covered by this line, normally Week Start Date + 6 days. With Week Start Date it decides which days get daily Timesheet Splits.<br>⚙ **Week Start Date + 6 days (or month end when split by month)** — [How it works](#calc-timesheet) |
| `Krow__Linked_Event_Id__c` | Linked Event Id | Text(255) | The calendar event this line was logged from (a Salesforce, Google or Microsoft event id). Set when time is logged from the calendar panel on My Timesheets. Do not edit by hand.<br>⚙ **Set when time is logged from a calendar event** |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | The unique Salesforce identifier for this Timesheet Detail record. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | The currency of the rates and amounts on this line (multi-currency orgs only). Set from the Project Assignment when the rates are filled in, and updated when the project’s currency changes.<br>⚙ **Copied from the Project Assignment / Project currency** — [How it works](#calc-rates) |
| `CreatedById` | Created By ID | Lookup(User) | The user who created this record. For lines created automatically (time off, holidays), this is the user whose action triggered the automation. |
| `CreatedDate` | Created Date | Date/Time | When this record was created. In multi-currency orgs, Klient PSA uses this date for the exchange rate when it converts a rate into the project’s currency. |
| `LastModifiedDate` | Last Modified Date | Date/Time | When this record was last changed, by a user or by Klient PSA automation (for example rate recalculations or time off updates). |

## How Calculated Fields Work

Fields with a **⚙** line in the Field Dictionary are filled in or checked by Klient PSA. Three rules apply throughout:

- **When the look-ups run.** The Timesheet, Account, Klient Project, Project Role, Project Assignment and rates are worked out when a line is created, and again whenever its Project Resource, Klient Project, Klient Task, Project Role or Week Start Date changes.
- **Typed values can be replaced.** A value you type into Timesheet, or into Account on a line whose Klient Project has an Account, is overwritten on the next save.
- **Submitted and approved lines are locked.** Once any daily Timesheet Split on the line is Submitted, Re-submitted or Approved, the line cannot be changed. Administrators can still change Submitted lines, but never Approved ones.

### 1. Which Timesheet a line goes on

Klient PSA looks for the Project Resource’s Timesheet whose Week Start Date to Week End Date covers the line’s own Week Start Date to Week End Date, and creates one if none exists. Two settings change the grouping:

| **Setting** | **Effect** |
| --- | --- |
| Neither ticked | One Timesheet per resource per week. |
| Enable Project Based Timesheet (Klient Timesheet Configuration) | One Timesheet per resource, per Klient Project, per week. A new project-based Timesheet is owned by the Klient Project owner. |
| Enable Timesheet Split By Month (Klient Configuration) | A week that crosses a month end becomes two lines and two Timesheets, one per month; the hours are divided by date. |

- Week End Date is normally Week Start Date + 6 days. A daily Timesheet Split is only created for dates from Week Start Date to Week End Date.
- When a line is deleted and its Timesheet is left with no lines, task time or Timesheet Splits, the Timesheet is deleted too.

**Example.** Week Start Date Monday 5 May gives Week End Date Sunday 11 May.

**Example (Split By Month).** Weeks start on Monday. The week of Monday 28 April becomes two lines: 28 to 30 April (Week End Date 30 April) and 1 to 4 May (Week Start Date 1 May), each on its own Timesheet.

**Example (Project Based).** Ana logs time on Project X and Project Y in the same week. With Enable Project Based Timesheet ticked she gets **2** Timesheets for that week; with it unticked, **1**.

### 2. Klient Project, Klient Task and Account

| **Field** | **How Klient PSA fills it in** |
| --- | --- |
| Klient Task | On every save, a blank Klient Task takes the Milestone value. |
| Klient Project | If blank and a Klient Task is set, the task’s Klient Project is copied in. |
| Account | If the Klient Project has an Account, that Account always wins. If the project has no Account, the value on the line is kept. With no Klient Project, the Klient Task’s Account is copied only when Account is blank. |
| User and Project Resource | On create only. A Project Resource sets User to that resource’s User (or the person saving, if it has none). Only a User given: the matching Project Resource is found. Neither: both are set to the person saving. |

Saving is blocked when the Klient Task is ticked Close Time Entry, belongs to a Task Template project, is a milestone while Disable Milestone is ticked, or when the resource’s Task Assignment on it is closed for time entry.

**Example.** A line has Klient Task "Design" (on Project X, Account Acme), Klient Project blank and Account "Beta" typed in. After saving: Klient Project = **Project X**, Account = **Acme**.

**Example.** Project Y has no Account. A line on Project Y with Account "Beta" keeps **Beta**.

**Example.** Timesheet admin Sam creates a line for resource Ana. User = **Ana’s user**, not Sam.

### 3. Project Role, Project Assignment and rates

Klient PSA uses the resource’s Project Assignments on the Klient Project whose Status is not Closed (archived and template projects are ignored):

- **Project Role, when blank:** taken from the resource’s single open Task Assignment on the Klient Task. If all those Task Assignments are closed, or more than one role is open, the line is rejected. Without Task Assignments, a resource with more than one open Project Assignment must choose a role.
- **Project Assignment:** the one with the line’s Project Role. With no role, the one whose Role equals the resource’s default Project Role, else the first one not ticked Close Time Entry; its Role is copied to the line. A role with no matching assignment is replaced by the fallback assignment’s role. An assignment ticked Close Time Entry blocks the save.

| **Order** | **Bill Rate** | **Cost Rate** |
| --- | --- | --- |
| 1 | The Klient Task’s Task Rate, if filled in | Not used |
| 2 | The Project Assignment’s Assignment Rate whose effective date covers the line’s week | Same |
| 3 | The Project Assignment’s Bill Rate | The Project Assignment’s Cost Rate |
| 4 (no Project Assignment) | Global Project with an active Project Rate Card: the rate for the line’s Project Role; else the Project Resource’s Bill Rate | The Project Resource’s Cost Rate (also used when the assignment has no cost rate) |

- In multi-currency orgs the rate is converted to the project’s currency, and Currency ISO Code is set from the Project Assignment.
- **Later updates:** changing a Project Assignment’s rates updates lines on timesheets that are not yet approved; saving an Assignment Rate re-rates the project’s time from its effective date; changing a Task Rate updates that task’s lines. An administrator can re-run rates from the Klient Utilities page, optionally including approved and invoiced time.
- **Amounts:** Bill Rate Amount and Total Billable are Bill Rate × Total Hours; Cost Rate Amount and Total Cost are Cost Rate × Total Hours. Total Billable does not check the Billable box.

**Example (role).** Ana has two open assignments on Project X: Consultant (Bill Rate 150) and Architect (Bill Rate 200). Her default Project Role is Architect. She logs time with no role: Project Role = **Architect**, Bill Rate = **200**.

**Example (Assignment Rate).** Task Rate blank; assignment Bill Rate 150; an Assignment Rate of 165 effective from 1 March. A line for the week of 3 March gets **165**; the week of 24 February gets **150**. With Cost Rate 80 and an Assignment Rate Cost Rate of 85 from 1 April, weeks from 1 April get **85**.

**Example (amounts).** Bill Rate 150.00 × Total Hours 7.5: Bill Rate Amount = Total Billable = **1,125.00**, even with Billable unticked. With Bill Rate blank, Bill Rate Amount = **0.00** and Total Billable is **blank**. Cost Rate 80.00 × 7.5 = **600.00**.

### 4. Daily Timesheet Splits, Billable and Hold For Billing

Each day with more than 0 hours creates a Timesheet Split dated that day; setting the day back to 0 removes it. Reports, approvals and invoicing use the splits. Each split receives:

- **Time Comments** from the day’s note, or the Weekly Note when the day’s note is blank.
- **Billable** and **Hold for Billing** from the line, plus the Account and Project Role.

| **Field** | **Where the value comes from** | **What it changes** |
| --- | --- | --- |
| Billable | On create: the Klient Task’s Billable box, else the Milestone’s, else the Klient Project’s. Copy Previous Week takes it from the task again. Ticking a project’s Billable box ticks all of its lines. | Only billable, not yet invoiced splits are picked up by invoice generation and counted as billable hours. |
| Hold For Billing | Unticked unless someone ticks it. | With Enable Hold for Billing (Klient Invoice) ticked, invoice generation skips held splits. With it unticked, no effect. |

**Example.** Mon 8 (note "Workshop"), Tue 7.5, Wed 8, Thu 0, Fri 4, Sat and Sun blank, Weekly Note "Sprint 12". Total Hours = **27.5** and **4** splits are created (Mon, Tue, Wed, Fri). Monday’s comment is "Workshop"; the other three read "Sprint 12".

**Example.** The Klient Task has Billable unticked and its project has Billable ticked. A new line gets Billable **unticked**, because the task comes first, and its hours are not invoiced.

**Example.** A billable line of 10 h has Hold For Billing ticked. With Enable Hold for Billing on, the invoice run leaves out all **10 h**; untick the box and regenerate to bill them. With the setting off, the 10 h are invoiced.

### 5. Time off and holiday lines

| **Line** | **Created when** | **Setting (Klient Timesheet Configuration)** |
| --- | --- | --- |
| Is From PTO, Time Off set | A Time Off request’s Approval Status becomes Approved. One line per resource per week, holding each day’s time-off hours. Rebuilt if the request’s dates or hours change; removed if it is un-approved. | Include PTO on Timesheets |
| Is From Holidays, Holiday Dates set | Holiday Dates are added to a Holiday Schedule, or a Work Schedule is linked to one. One line per resource per holiday, with the holiday’s Hours Worked on that day, inside the resource’s start and end dates. | Include Holidays on Timesheets |

- Both use the resource’s default Project Role, and skip the Account Required, Project Required, Milestone Required and Task Required rules.
- Both are left out of Copy Previous Week and the mass timesheet operations screen, and their splits keep the Approved status when time is rebuilt on an approved timesheet. Time off lines are read-only on My Timesheets.
- Holiday hours count as holiday hours in utilization. Holiday lines after a resource’s end date are removed when the end date changes.

**Example.** Ana’s Time Off of 8 h on Monday and 8 h on Tuesday is approved. One line is created: Is From PTO ticked, Mon **8**, Tue **8**, Total Hours **16**, no Klient Project needed.

**Example.** A Holiday Dates record on Thursday with Hours Worked 8. Each resource on that Holiday Schedule gets a line with Thu **8** and Is From Holidays ticked. A resource whose end date is the Tuesday before gets no line.

**Example.** Time off from Thursday to the following Tuesday creates **2** lines, one for each week.

### 6. Punch clock

With Punch Time ticked in Klient Timesheet Configuration, clicking Punch In stamps Punch In with the current date and time and Punch Date with today; clicking Punch Out stamps Punch Out. When Punch Out is saved, Klient PSA writes the elapsed hours (rounded to 2 decimals) into the day fields and copies Punch Comments into each of those days’ notes:

- A punch across several days gives the first day the hours up to midnight, the last day the hours from midnight, and any full day in between the resource’s Work Schedule hours for that weekday.
- A punch that runs into another week creates an extra line for each additional week.

**Example.** Punch In 09:00, Punch Out 17:30 on the same day: **8.5** hours on that day. Punch In 08:15, Punch Out 12:45: **4.5** hours.

**Example.** Punch In Monday 20:00, Punch Out Tuesday 02:00: Monday **4.0**, Tuesday **2.0**.

**Example.** Punch In Monday 18:00, Punch Out Wednesday 10:00, Work Schedule 8 h on Tuesday: Monday **6.0**, Tuesday **8.0**, Wednesday **10.0**.

​

## Buttons & Components

### Timesheet Grid

Timesheet Detail lines are normally created and edited through the weekly Timesheet grid rather than one record at a time. Each grid row corresponds to one Timesheet Detail, with a column for each day of the week (Sun through Sat) that maps to the matching day field, and a Total Hours column that reflects the sum across the week.

​

### Day Notes

Each day cell supports an associated note, stored in the matching day-note field (Sun Note through Sat Note). A separate Weekly Note field captures a note that applies to the whole week for the line.

​

### Compact Layout

The Timesheet Detail Compact layout surfaces the most relevant fields at a glance: Timesheet Detail Name, Project Resource, Billable, Bill Rate, Is From Holidays and Is From PTO.

​

### Timesheet Detail Record Page

The Timesheet Detail record page shows a highlights panel with the key fields, a Details tab with the full record, and a Related tab that lists the Timesheet Splits created from the line.

​

## Field Sets

### Timesheet Detail Fieldset

Controls the extra columns shown for each line on the Timesheet entry screen and on the Time tab of the task side panel. Out of the box no fields are displayed; Hold For Billing and Milestone are available to add. Admins can add editable fields or formula fields to show them as extra columns. Only fields that belong to the Timesheet Detail itself are shown. A field picked through a lookup in the field set editor, for example Klient Task > Parent Task, is not displayed. To show a value from the task, such as the parent task’s name, create a formula field on Timesheet Detail (for example Krow__Task__r.Krow__Parent_Task__r.Name) and add that formula field to the field set.

​

### Mobile Timesheet Detail Fieldset

Controls the extra fields shown for each line on the mobile timesheet. Out of the box no fields are displayed; Hold For Billing and Milestone are available to add. Only fields that belong to the Timesheet Detail itself are shown. A field picked through a lookup in the field set editor, for example Klient Task > Parent Task, is not displayed. To show a value from the task, such as the parent task’s name, create a formula field on Timesheet Detail (for example Krow__Task__r.Krow__Parent_Task__r.Name) and add that formula field to the field set.

​

## Validation Rules

### Account Required

When the Account Required setting is enabled in the Klient Timesheet Configuration custom setting, the Account field is required to save the line. This rule is skipped for lines flagged as Is From PTO or Is From Holidays. Error message: "Account field is required to save the timesheet."

​

### Milestone Required

When the Milestone Required setting is enabled in the Klient Timesheet Configuration custom setting, the Milestone field is required to save the line. The setting does not add a milestone row or field: on My Timesheets the Milestone is filled in from the task you select (the task itself if it is a milestone, otherwise the milestone it sits under). When **Split Project/Task Fields** is ticked, or **Disable Project** is ticked, only a task that is itself a milestone fills it in. This rule is skipped for lines flagged as Is From PTO or Is From Holidays. Error message: "Milestone field is required to save the timesheet."

​

### Project Required

When the Project Required setting is enabled in the Klient Timesheet Configuration custom setting, the Klient Project field is required to save the line. This rule is skipped for lines flagged as Is From PTO or Is From Holidays. Error message: "Project field is required to save the timesheet"

​

### Task Required

When the Task Required setting is enabled in the Klient Timesheet Configuration custom setting, the Klient Task field is required to save the line. This rule is skipped for lines flagged as Is From PTO or Is From Holidays. Error message: "Task field is required to save the timesheet"

---

# Related Articles

[Timesheet](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=timesheet-object-reference&tab=helparticle)
[Klient Project](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-project-object-reference&tab=helparticle)
[Klient Task](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-task-object-reference&tab=helparticle)
[Account](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=account-object-reference&tab=helparticle)
[Holiday Dates](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=holiday-dates-object-reference&tab=helparticle)
[Project Role](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-roles-object-reference&tab=helparticle)
