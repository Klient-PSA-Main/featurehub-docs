---
title: "Timesheet Split"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-30"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AX5xKAG"
keywords: "a line of logged time, hours per date per task, timesheet split fields, bill rate and cost rate on a line, exclude from calculation flag, source record timesheet detail or task time, feeds invoice line items, jira imported time, approval status on a split, per day work item line"
---

# Timesheet Split

> Field reference for the Timesheet Split object (Krow__Timesheet_Split__c): the line-item breakdown of a Timesheet recording hours logged per date, project, and task.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AX5xKAG)*

---

##### Table Of Contents

- [Description](#description)

  - [Good to know](#good-to-know)
  - [Data Model](#data-model)

- [Object Details](#object-details)

  - [Field Dictionary](#field-dictionary)
  - [How Calculated Fields Work](#calc)
  - [Buttons & Components](#buttons-components)

    - [Timesheet Split Record Page](#comp-record-page)
    - [Timesheet Approval Split Columns](#comp-mass-timesheet)
    - [Timesheet Approval Rollup](#comp-approval-rollup)
    - [Mass Timesheet Operations](#comp-mass-operations)
    - [Link Timesheet Split to TA/TAS](#comp-link-ta-tas)

  - [Validation Rules](#validation-rules)

    - [Date Cannot Be Outside Timesheet Master Dates](#vr-date-master)
    - [Date Must Match Task Time Date](#vr-date-task-time)
    - [Either Excluded or Must Have Source Record](#vr-either-excluded)
    - [Project Matching](#vr-project-matching)
    - [Project Required](#vr-project-required)
    - [Task Matching](#vr-task-matching)
    - [Task Required](#vr-task-required)
    - [Timesheet Matching](#vr-timesheet-matching)

- [Related Articles](#related-articles)

---

# Timesheet Split Object - Klient PSA Basics

A Timesheet Split is the line-level breakdown of a Timesheet, recording the hours a resource logged on a specific date against a single project and task.

---

# Description

The **Timesheet Split** object (`Krow__Timesheet_Split__c`) represents an individual line of logged time within a Timesheet. Each Timesheet Split records the number of hours a resource worked on a given date for a specific Klient Project and Klient Task, along with the bill rate, cost rate, billable flag, and the resulting bill and cost amounts. A weekly Timesheet is made up of many Timesheet Splits, one per day and work item.

Timesheet Splits are the foundation of time-based revenue and cost in Klient PSA. They feed the approval workflow through their Approval Status, roll up into project and task hour and amount totals, and become the source for billing through Invoice Line Items and for vendor payments through Vendor Line Items. Splits are generated automatically when a resource enters time (for example in My Timesheet) or imported from external systems such as Jira. They are not meant to be created or edited by hand: in Salesforce Classic the New, Edit, Clone and Delete actions open a page saying splits can't be created and edited manually, and every new split must be linked to a Timesheet Detail or Task Time record unless it is marked **Exclude From Calculation**.

​

## Good to know

- A Timesheet Split is a detail of the **Timesheet** (`Krow__Timesheet__c`) through a master-detail relationship, so a Split is always owned by its parent Timesheet and inherits its sharing. The relationship is reparentable.
- The **Bill Amount** (`Krow__Bill_Amount__c`) and **Cost Amount** (`Krow__Cost_Amount__c`) are formula fields, calculated as the Hours multiplied by the Bill Rate and Cost Rate respectively.
- The **Billable** (`Krow__Billable__c`) flag drives the **Billable Hours** and **Non-Billable Hours** formula fields, which split the logged Hours into billable and non-billable buckets used on the Timesheet Approval interface.
- A Split should either be flagged as **Exclude From Calculation** (`Krow__Exclude_From_Calculation__c`) or be linked to a **Timesheet Detail** (`Krow__Timesheet_Detail__c`) or **Task Time** (`Krow__Task_Time__c`) source record. This keeps every counted line traceable to its origin.
- The **Date** (`Krow__Date__c`) of a Split must fall within the parent Timesheet's week and, when linked to a Task Time, must match that Task Time's date.
- When the **Project Required** or **Task Required** option is turned on in the Klient Timesheet Configuration custom setting, the **Klient Project** (`Krow__Krow_Project__c`) or **Klient Task** (`Krow__Krow_Task__c`) field becomes mandatory before a Split can be saved. Lines marked Exclude From Calculation and lines created from a Timesheet Detail are not affected.
- Splits that have been billed are linked to an **Invoice Line Item**, and splits paid out to a subcontractor are linked to a **Vendor Line Item**. The **Invoiced** and **Vendor Paid** checkboxes track these states.
- Once a Split is marked **Invoiced** it can no longer be changed or deleted; saving shows "Invoiced time cannot be updated/deleted." Administrators can allow this by turning on **Override Invoiced** in the Klient Timesheet Configuration custom setting.

​

## Data Model

The Timesheet Split is the line-item detail of a Timesheet and the source of billable and cost data downstream. Its parent and key child objects are below:

| **Related Object** | **Object API Name** | **Field on Timesheet Split** | **Relationship** | **Description** |
| --- | --- | --- | --- | --- |
| Timesheet | `Krow__Timesheet__c` | `Krow__Timesheet__c` | Master (parent) | The weekly Timesheet that owns this Split. Each Split is one line of the parent Timesheet. |
| Invoice Line Item | `Krow__Invoice_Line_Item__c` | `Krow__Timesheet_Split__c` (on Invoice Line Item) | Child (lookup) | References the Timesheet Split that was billed on an invoice line. |
| Vendor Line Item | `Krow__Vendor_Line_Item__c` | `Krow__Timesheet_Split__c` (on Vendor Line Item) | Child (lookup) | References the Timesheet Split included on a vendor payment line. |
| Timesheet Detail | `Krow__Timesheet_Detail__c` | `Krow__Timesheet_Detail__c` | Parent (lookup) | The Timesheet Detail (weekly time entry row) that this Split was generated from. |
| Klient Task Time | `Krow__Task_Time__c` | `Krow__Task_Time__c` | Parent (lookup) | The Task Time entry that this Split was generated from. |
| Klient Project | `Krow__Project__c` | `Krow__Krow_Project__c` | Parent (lookup) | The project the logged time is charged to. |
| Klient Task | `Krow__Task__c` | `Krow__Krow_Task__c` | Parent (lookup) | The task the logged time is charged to. |
| Project Resource | `Krow__Project_Resources__c` | `Krow__Project_Resource__c` | Parent (lookup) | The resource the logged time belongs to. |
| Project Assignment | `Krow__Project_Assignment__c` | `Krow__Project_Assignment__c` | Parent (lookup) | The resource's assignment on the project. |
| Task Assignment | `Krow__Task_Assignment__c` | `Krow__Task_Assignment__c` | Parent (lookup) | The resource's assignment on the task. |
| Task Assignment Schedule | `Krow__Task_Assignment_Schedule__c` | `Krow__Task_Assignment_Schedule__c` | Parent (lookup) | The assignment schedule period the time is logged against. |
| Project Role | `Krow__Krow_Role__c` | `Krow__Project_Role__c` | Parent (lookup) | The role under which the time was logged. |
| Account | `Account` | `Krow__Account__c` | Parent (lookup) | The customer account for the logged time. |
| User | `User` | `Krow__User__c` | Parent (lookup) | The user whose time this is. |

---

# Object Details

## Field Dictionary

​ Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Timesheet_Split__c | ***Timesheet Split*** | ***a3...*** | ***41*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Core Information** |  |  |  |
| `Name` | Timesheet Split Name | Auto Number (TS-{0000}) | The unique reference number Salesforce gives each Timesheet Split when it is created (for example TS-0042). It cannot be edited. |
| `Krow__Timesheet__c` | Timesheet | Master-Detail(Timesheet) | The weekly Timesheet this Split belongs to; the Split inherits its sharing and its Date must fall within the Timesheet’s week. Left blank on create, it is found or created for you.<br>⚙ **Filled automatically when left blank on create** — [How it works](#calc-defaults) |
| `Krow__Date__c` | Date | Date | The day the time was worked; each Split covers one day and cannot be saved without a Date. It must fall within the parent Timesheet’s week and, for a Task Time entry, match that entry’s date. |
| `Krow__Hours__c` | Hours | Number(3, 2) | The hours worked on this Date. Copied from the timesheet row or Task Time; a Split whose hours go to zero is deleted. Changes update linked invoice and vendor lines and the task, project and assignment totals. |
| `Krow__User__c` | User | Lookup(User) | The Salesforce user whose time this is, not necessarily the person who entered it (an admin entering time for someone else does not become the User).<br>⚙ **Set from the Project Resource’s user, else the creating user** — [How it works](#calc-defaults) |
| `Krow__Account__c` | Account | Lookup(Account) | The customer account for this time. Set by Klient PSA from the project (or task), so a value typed here is replaced when the Klient Project changes.<br>⚙ **Copied from the Klient Project’s Account (or the Klient Task’s Account)** — [How it works](#calc-defaults) |
| `Krow__Krow_Project__c` | Klient Project | Lookup(Klient Project) | The project the time is charged to; it also sets the Split’s currency, Account and default rates. Mandatory when Project Required is on in Klient Timesheet Configuration.<br>⚙ **Filled from the Klient Task’s project when blank** — [How it works](#calc-defaults) |
| `Krow__Krow_Task__c` | Klient Task | Lookup(Klient Task) | The task the time is charged to. It must match the timesheet row’s task, and is mandatory when Task Required is on in Klient Timesheet Configuration. The first hours logged on a Not Started task set it to In Progress. |
| `Krow__Project_Resource__c` | Project Resource | Lookup(Project Resource) | The resource the time belongs to. It decides the User, the Timesheet the Split lands on and the assignment rates used.<br>⚙ **Filled from the User’s Project Resource when blank** — [How it works](#calc-defaults) |
| `Krow__Project_Role__c` | Project Role | Lookup(Project Role) | The role the time was worked in. Left blank, it is taken from the resource’s open Task Assignment; the save is refused if several roles are open or all are closed.<br>⚙ **Filled from the resource’s open Task Assignment when blank** — [How it works](#calc-assign) |
| **Hours & Financials** |  |  |  |
| `Krow__Billable__c` | Billable | Checkbox | Ticked when this time can be billed. Copied from the timesheet row or Task Time (which default from the task, else the project); approvers can change it in Mass Timesheet Approval. Effects:<br>- Billable Hours shows the Hours when ticked, Non-Billable Hours when not.<br>- Only ticked Splits are picked up by invoice generation.<br>- Decides which Project Assignment billable totals the hours count towards.<br>Default: not ticked.<br>⚙ **Setting: drives Billable/Non-Billable Hours, invoicing and Project Assignment totals** — [How it works](#calc-billing) |
| `Krow__Bill_Rate_New__c` | Bill Rate | Currency(16, 2) | The hourly rate charged to the customer, in the project’s currency. Normally copied from the timesheet row, so edit the rate there; changes flow to linked invoice and vendor lines.<br>⚙ **Copied from the timesheet row; filled from assignment/resource rates when blank** — [How it works](#calc-rates) |
| `Krow__Cost_Rate_New__c` | Cost Rate | Currency(16, 2) | The hourly internal cost of this time. Normally copied from the timesheet row, so edit the rate there; changes flow to linked vendor lines.<br>⚙ **Copied from the timesheet row; filled from assignment/resource rates when blank** — [How it works](#calc-rates) |
| `Krow__Bill_Amount__c` | Bill Amount | Formula (Currency) | The customer value of this time. Calculated whether or not the Split is Billable, so check Billable before treating it as revenue. Blanks count as 0.<br>⚙ **Formula: Bill Rate × Hours** |
| `Krow__Cost_Amount__c` | Cost Amount | Formula (Currency) | The internal cost of this time. A blank Cost Rate or Hours counts as 0.<br>⚙ **Formula: Cost Rate × Hours** |
| `Krow__Billable_Hours__c` | Billable Hours | Formula (Number) | The billable part of the Hours; one of the totals on the Mass Timesheet Approval page.<br>⚙ **Formula: Hours if Billable, else 0** |
| `Krow__Non_Billable_Hours__c` | Non-Billable Hours | Formula (Number) | The non-billable part of the Hours. Billable Hours plus Non-Billable Hours always equals Hours.<br>⚙ **Formula: Hours if not Billable, else 0** |
| **Approval & Billing Status** |  |  |  |
| `Krow__Approval_Status__c` | Approval Status | Picklist | Where this time is in approval; blank means not yet submitted. Values: Submitted, Approved, Rejected, Recalled, and Re-submitted (legacy, kept for older records). Kept in step with the Timesheet in both directions; approvers can also approve or reject single Splits. Approved time cannot be edited through the timesheet, is what invoicing picks up with the Approved filter, and is the only time counted in the Project Assignment’s approved totals.<br>⚙ **Setting: syncs with the Timesheet; Approved drives invoicing, locking and approved totals** — [How it works](#calc-approval) |
| `Krow__Approver_Comment__c` | Approver Comment | Long Text Area(32768) | The approver’s note, entered when approving or rejecting Splits on the approval page. The resource sees it next to rejected time on their timesheet, so they know what to correct. |
| `Krow__Hold_for_Billing__c` | Hold for Billing | Checkbox | Tick to keep this time off invoices for now. It only works when Enable Hold for Billing is ticked in the Klient Invoice settings; held Splits are then left out of invoice generation (time and expense and retainer). Untick it to release the time for the next invoice run. Copied from the timesheet row and editable on the approval page. Default: not ticked.<br>⚙ **Setting: excludes the Split from invoicing when Enable Hold for Billing is on** — [How it works](#calc-billing) |
| `Krow__Invoiced__c` | Invoiced | Checkbox | Ticked when this time is on an invoice; invoiced time cannot be edited or deleted unless Override Invoiced is on in Klient Timesheet Configuration. Do not change it by hand.<br>⚙ **Set by invoicing; locks the Split** — [How it works](#calc-billing) |
| `Krow__Vendor_Paid__c` | Vendor Paid | Checkbox | Ticked when this time is on a Vendor Invoice, so the same hours are never paid to the vendor twice. Ticking it by hand creates no Vendor Line Item.<br>⚙ **Calculated from Vendor Invoices (Vendor Line Items)** — [How it works](#calc-billing) |
| `Krow__Exclude_From_Calculation__c` | Exclude From Calculation | Checkbox | Tick only for a Split created by hand or by an import that is not tied to a Timesheet Detail or Task Time. Klient PSA’s timesheet processing then leaves it alone (never rebuilt, replaced or deleted), Project Required and Task Required are not enforced, and it is hidden from Mass Timesheet Approval and the rejected-time lists. It does NOT remove the hours from Timesheet totals or utilization. Default: not ticked.<br>⚙ **Setting: decides whether timesheet processing and approval screens use this Split** — [How it works](#calc-exclude) |
| **Time Entry Sources & Notes** |  |  |  |
| `Krow__Timesheet_Detail__c` | Timesheet Detail | Lookup(Timesheet Detail) | The timesheet row this Split was built from; Klient PSA keeps one Split per day with hours in step with the row. Project, Task and Timesheet must match the row. Cleared if the row is deleted.<br>⚙ **Set by Klient PSA when Splits are built from the timesheet** — [How it works](#calc-build) |
| `Krow__Task_Time__c` | Task Time | Lookup(Klient Task Time) | The Klient Task Time entry this Split was built from, when time was logged directly on a task. The Split’s Date must equal its date. Cleared if the entry is deleted.<br>⚙ **Set by Klient PSA when Splits are built from Task Time entries** — [How it works](#calc-build) |
| `Krow__Task_Assignment__c` | Task Assignment | Lookup(Task Assignment) | The resource’s Task Assignment on this task, matched automatically by Project Resource and Project Role. Blank if they are not assigned; a match with Close Time Entry ticked blocks the save.<br>⚙ **Calculated from the task’s assignments (Project Resource + Project Role)** — [How it works](#calc-assign) |
| `Krow__Task_Assignment_Schedule__c` | Task Assignment Schedule | Lookup(Task Assignment Schedule) | The schedule period of the linked Task Assignment that covers this Split’s Date, set automatically so time-entry screens can show planned against logged hours.<br>⚙ **Calculated: schedule of the Task Assignment covering the Split’s Date** — [How it works](#calc-assign) |
| `Krow__Project_Assignment__c` | Project Assignment | Lookup(Project Assignment) | The resource’s Project Assignment on this project. A Project Assignment with Splits linked to it cannot be deleted.<br>⚙ **Copied from the Timesheet Detail or matched from the resource’s Project Assignment** — [How it works](#calc-assign) |
| `Krow__Time_Comments__c` | Time Comments | Long Text Area(32768) | The resource’s comment for this day, copied from the timesheet row’s day note (or Weekly Note) or the Task Time Notes. Edit the source note: it overwrites this field.<br>⚙ **Copied from the timesheet day note / Weekly Note or Task Time Notes** — [How it works](#calc-build) |
| `Krow__Resource_Note__c` | Resource Note | Long Text Area(32768) | The resource’s note when correcting rejected time, shown next to the Approver Comment on the timesheet (only when Enable Split Approval Process is ticked in Klient Configuration). It becomes the Notes of the resubmitted Task Time. |
| `Krow__Time_Off_Type__c` | Time Off Type | Formula(Text) | The Type (for example Vacation or Sick) of the Time Off request behind this Split. Blank for project time and for time off not created from a Time Off request.<br>⚙ **Formula: Timesheet Detail > Time Off > Type** |
| **Jira Integration** |  |  |  |
| `Krow__Created_From_JIRA__c` | Created From JIRA | Checkbox | Legacy field from the retired Jira worklog sync. No longer used. |
| `Krow__JIRA_Wroklog_Id__c` | JIRA Worklog Id | Text(10) | Legacy field from the retired Jira worklog sync. No longer used. |
| `Krow__Jira_Issue_Key__c` | Jira Issue Key | Text(25) | The Jira issue key (for example PROJ-123) the time was logged against. Filled in when hours are logged through the Klient Jira app; editable in Mass Timesheet Approval. Stored on the Split only. |
| `Krow__Jira_Issue_Summary__c` | Jira Issue Summary | Text(255) | The title of the Jira issue the time was logged against. Filled in when hours are logged through the Klient Jira app; editable in Mass Timesheet Approval. Stored on the Split only. |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | Salesforce’s unique identifier for this Split. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | The currency of this Split’s rates and amounts in a multi-currency org. When a Split is created, Klient PSA sets it to the currency of the Split’s project. |
| `CreatedById` | Created By ID | Lookup(User) | User who created this record. |
| `CreatedDate` | Created Date | Date/Time | When this record was created. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | User who last modified this record. |
| `LastModifiedDate` | Last Modified Date | Date/Time | When a user last modified this record. |

## How Calculated Fields Work

Fields with a **⚙** line in the Field Dictionary are filled in or kept up to date by Klient PSA. Two rules apply throughout:

- **The timesheet row wins.** When a timesheet is saved, its Splits are rebuilt from their Timesheet Detail or Task Time, and Hours, Billable, Bill Rate, Cost Rate, Hold for Billing, Project Assignment and Time Comments are taken from the row. Change these on the timesheet, not on the Split. Approved and invoiced Splits keep their rates unless Override Invoiced is on.
- **Excluded Splits are left alone.** A Split with Exclude From Calculation ticked is never rebuilt, updated or deleted by this processing (topic 7).

### 1. How Splits are built from the timesheet

Resources do not normally create Splits themselves. Klient PSA builds them when time is saved:

| **Source** | **Splits created** | **Copied onto the Split** |
| --- | --- | --- |
| Timesheet Detail (weekly timesheet row) | One per day that has hours, linked through **Timesheet Detail** | Date, Hours, Klient Project, Klient Task, Billable, Account, Bill Rate, Cost Rate, Project Resource, Project Role, Hold for Billing, Project Assignment, and that day’s note (or the Weekly Note) as Time Comments |
| Klient Task Time | One per entry, linked through **Task Time** | Date, total hours, task, project, Billable, rates, Project Resource, Project Role, and Notes as Time Comments |

- An existing Split is matched by its Timesheet Detail and date and updated in place. Duplicates, Splits whose hours drop to zero, and Splits whose row now sits on another Timesheet are deleted.
- If a Task Time moves to another Timesheet or date, its old Split is deleted and rebuilt.

**Example.** A timesheet row has 8 hours on Monday and 4 on Tuesday, with Monday’s note "Workshop". Saving it creates two Splits: Monday, Hours **8**, Time Comments "Workshop"; Tuesday, Hours **4**. Changing Tuesday to 0 and saving deletes the Tuesday Split.

### 2. Filled in when a Split is created

| **Field** | **How it is filled** |
| --- | --- |
| Project Resource | When blank: the Project Resource whose user is the Split’s User. |
| User | When blank: the person creating the Split (not for excluded Splits). When a Project Resource with a user is set, that user always replaces it. |
| Klient Project | When blank: the Klient Task’s project. If a task moves to another project, all its Splits move with it. |
| Account | The Klient Project’s Account, replacing any value; with no project and Account blank, the Klient Task’s Account. Refreshed whenever Klient Project changes. |
| Currency ISO Code | In multi-currency orgs, the project’s currency. |
| Timesheet | When blank: the resource’s Timesheet whose Week Start Date to Week End Date covers the Split’s Date, or a new one for that week if none exists. |

Finding the Timesheet depends on Klient Timesheet Configuration and Klient Configuration:

- **Enable Project Based Timesheet** on: the Timesheet must be for the same Klient Project (or have no project when the Split has none). Off: only Timesheets with no project are used.
- **Allow New Time Entry After Submit** on: an Approved Timesheet is skipped, so a new one is found or created.
- **Enable Timesheet Split By Month** on: a week that crosses a month end has two Timesheets, and the Split goes to the one covering its Date.

**Example.** An admin creates a Split for resource Anna, Klient Task *Design* (project *Website*, account *Acme*), Date Wednesday 15 April, leaving Timesheet, Klient Project and Account blank. Klient PSA sets Klient Project = **Website**, Account = **Acme**, User = **Anna’s user** (not the admin), and links Anna’s Timesheet for 13–19 April, creating it if she has none.

### 3. Project Role and assignments

| **Field** | **How it is set** |
| --- | --- |
| Project Role | On create with a Klient Task and no role, Klient PSA looks at the resource’s Task Assignments on that task that are open for time entry (Close Time Entry not ticked). Exactly one: its role is copied. Several: the save is refused until a role is chosen. None open: the save is refused with "You cannot save this Timesheet Split because a related Task Assignment is closed for time entry." |
| Task Assignment | The task’s assignment with the same Project Resource and Project Role; blank if none. A match with Close Time Entry ticked blocks the save. Cleared and re-linked when Klient Project, Klient Task or Project Role changes. |
| Task Assignment Schedule | The linked Task Assignment’s schedule whose Start Date to End Date contains the Split’s Date; blank otherwise. Re-worked out when Date, Hours, Klient Project, Klient Task or Project Role changes. |
| Project Assignment | Copied from the Timesheet Detail (and pushed to its Splits when filled in later). For a Split created without a bill rate, filled from the resource’s assignment on the project when blank. A save is blocked when the resource’s matching Project Assignment has Close Time Entry ticked. |

The **Link Timesheet Split to TA/TAS** button on the Klient Project re-links all the project’s Splits in one go.

**Example.** Anna is assigned to task *Design* as Consultant (schedule 1–30 April) and as Architect, both open. A Split saved without a role is refused until she picks one. She picks Consultant: Task Assignment = her **Consultant** assignment, Task Assignment Schedule = the **1–30 April** period for a Split dated 15 April. If the Architect assignment had Close Time Entry ticked, Consultant would be used without asking.

### 4. Bill Rate and Cost Rate

- **Normal path:** both rates are copied from the Timesheet Detail or Task Time each time the Split is rebuilt. The row works out its rates from the task’s Task Rate, the resource’s Project Assignment (or its dated Assignment Rate), the project’s rate card or the resource’s own rates — see the Timesheet Detail article.
- **Split created directly with a blank rate** and a Klient Project: the resource’s Project Assignment on the project gives the rate — the Assignment Rate dated for the Split’s Date if one exists, else the assignment’s Bill Rate or Cost Rate. With no assignment on a Global Project, the Project Resource’s own rates are used, converted to the project’s currency.
- **Downstream:** a changed Bill Rate is pushed to the linked Invoice Line Item and Vendor Line Item; a changed Cost Rate to the Vendor Line Item. Mass Timesheet Approval can re-apply rates to Splits that are not invoiced.
- **Bill Amount** = Bill Rate × Hours and **Cost Amount** = Cost Rate × Hours, whether or not the Split is Billable.

**Example.** Anna’s assignment has a Bill Rate of 140 and a dated Assignment Rate of 150 from 1 April. A Split created directly for 7.5 hours on 15 April with no rate gets Bill Rate **150**, so Bill Amount = 150 × 7.5 = **1,125.00**. With Cost Rate 80, Cost Amount = **600.00**.

### 5. Approval Status and the Timesheet

| **Direction** | **What happens** |
| --- | --- |
| Timesheet to Splits | When the Timesheet’s Approval Status changes, every Split on it takes that status. |
| Splits to Timesheet | When a Split’s status changes and every Split with more than 0 hours on the Timesheet now has the same status, the Timesheet takes it. This runs in the background, except from My Timesheet. |
| Single Splits | Approvers can approve or reject individual Splits in Mass Timesheet Approval (invoiced Splits are skipped) or on the approval page, which also saves the Approver Comment. Resubmitted rejected time is marked Submitted. |

- When an Approved Timesheet is rebuilt, new Splits are created as Submitted; time-off and holiday Splits keep Approved.
- Only exactly "Approved" counts as approved. The picklist accepts other values from a data load without error, and billing ignores them.
- Approved hours feed the Project Assignment’s Billable Hours, Non-Billable Hours and Total Cost Amount; Billable Hours(Logged) counts every status.

**Example.** A Timesheet has three Splits of 8, 8 and 4 hours, all Submitted. The approver approves the two 8-hour Splits: the Timesheet stays Submitted. Approving the 4-hour Split makes all three Approved, so the Timesheet becomes **Approved**. Rejecting the whole Timesheet instead sets all three Splits to **Rejected**.

### 6. Billable, Hold for Billing, Invoiced and Vendor Paid

| **Field** | **Set by** | **Effect** |
| --- | --- | --- |
| Billable | Timesheet row or Task Time (default from the task, else milestone, else project); approvers can edit | Invoice generation picks up only Billable, not Invoiced Splits on billable projects. Decides Billable Hours / Non-Billable Hours. |
| Hold for Billing | Timesheet row; editable on the approval page | Left out of invoice generation, but only when **Enable Hold for Billing** is ticked in the Klient Invoice settings. With it off, held time is invoiced. |
| Invoiced | Ticked when an Invoice Line Item with Include ticked is created for the Split; unticked when Include is unticked or the line is deleted | Locks the Split: saving or deleting shows "Invoiced time cannot be updated/deleted." unless **Override Invoiced** is on in Klient Timesheet Configuration. Never picked up by another invoice run. |
| Vendor Paid | Ticked when a Vendor Invoice puts the Split on a Vendor Line Item; unticked when the line’s Include is unticked or the line is deleted | Only Splits with Vendor Paid unticked and hours above 0 are offered on the next Vendor Invoice (external resources only). |

**Example.** A Split of 6 hours, Billable ticked: Billable Hours = **6**, Non-Billable Hours = **0**, and the next invoice run includes it; Invoiced becomes ticked and the Split is locked. Unticking Billable instead gives Billable Hours = **0**, Non-Billable Hours = **6**, and the Split drops out of invoicing.

**Example.** An external consultant logs 8 hours on Monday. A Vendor Invoice creates an 8-hour Vendor Line Item and ticks Vendor Paid, so the next Vendor Invoice skips the Split. Unticking Include on that line clears Vendor Paid and the 8 hours are offered again.

### 7. Exclude From Calculation

Nothing in Klient PSA ticks this box; a user or an import does. When ticked:

- A new Split may be saved without a Timesheet Detail or Task Time, and Project Required and Task Required are not enforced.
- User is not filled with the current user when blank.
- Timesheet processing ignores the Split: it is not updated, merged or deleted when the timesheet is saved.
- It is left out of the Mass Timesheet Approval grid, the rejected-time lists on the timesheet and the missing-Split check in Klient Utilities.
- **Its hours and amounts still count** in the Timesheet’s Total Billable Hours, Total Non-Billable Hours, Total Bill Amount and Total Cost Amount, and in utilization.

**Example.** An admin imports a historic 5-hour Billable Split with no Timesheet Detail and ticks Exclude From Calculation so the import is accepted. The resource later saves that week’s timesheet: the Split is not deleted. It does not appear in Mass Timesheet Approval, but the Timesheet’s Total Billable Hours still includes the **5** hours.

​

## Buttons & Components

### Timesheet Split Record Page

Timesheet Splits open on the Timesheet Split Record Page in Lightning Experience, showing the highlights panel, a status path, the record details and related lists (Invoice Line Items and history). The compact layout highlights the Split name, Project Resource, Klient Project, Date, Hours and Approval Status. In Salesforce Classic, the New, Edit, Clone and Delete actions open a page stating that splits can't be created or edited manually; in Lightning Experience these actions use the standard Salesforce behaviour.

​

### Timesheet Approval Split Columns

The MassTimeSheetSplitFieldSet field set controls the extra Timesheet Split columns shown on the Timesheet Approval page. By default it displays Project Role, Account, Bill Amount and Hold for Billing. Administrators can add further fields from the field set, such as Bill Rate, Billable, Cost Amount, Cost Rate, Invoiced, Klient Task, Project Assignment, Resource Note, Time Comments, Time Off Type, User and Vendor Paid.

​

### Timesheet Approval Rollup

The Timesheet Approval rollup field set (MassTimeSheetSplitRollupFieldSet) determines the summary information displayed on the Timesheet Approval interface, totalling Hours, Billable Hours, Non-Billable Hours, Bill Amount, and Cost Amount across the splits being reviewed.

​

### Mass Timesheet Operations

The Mass Timesheet Operations tab opens a grid for mass timesheet approvals and bulk operations on Timesheet Splits. Its split editor columns come from the Mass Timesheet Operations Fieldset, which by default shows Time Comments (Notes), Date, Hours, Klient Task (From Task/Project), Project Resource (Resource), Approval Status (Status), Bill Rate and Bill Amount (Amount). Administrators can reorder these or add any other Timesheet Split field.

​

### Link Timesheet Split to TA/TAS

This button on the Klient Project page re-links the project's Timesheet Splits to the matching Task Assignment and Task Assignment Schedule records. Use it when splits are missing these links, for example after assignments were changed.

​

## Validation Rules

### Date Cannot Be Outside Timesheet Master Dates

The Split's Date must fall on or between the parent Timesheet's Week Start Date and Week End Date.

​

### Date Must Match Task Time Date

When a Split is linked to a Task Time, the Split's Date must equal the Task Time's date.

​

### Either Excluded or Must Have Source Record

On creation, a Split must either be marked Exclude From Calculation, or have a Timesheet Detail or Task Time record attached.

​

### Project Matching

When a Split is created from a Timesheet Detail, its Klient Project must match the project on that Timesheet Detail.

​

### Project Required

When Project Required is turned on in the Klient Timesheet Configuration custom setting, the Klient Project field must be filled to save the Split. Lines marked Exclude From Calculation and lines created from a Timesheet Detail (which includes time off and holiday lines) are not affected. Error message: "Project field is required to save the timesheet"

​

### Task Matching

When a Split is created from a Timesheet Detail, its Klient Task must match the task on that Timesheet Detail.

​

### Task Required

When Task Required is turned on in the Klient Timesheet Configuration custom setting, the Klient Task field must be filled to save the Split. Lines marked Exclude From Calculation and lines created from a Timesheet Detail (which includes time off and holiday lines) are not affected. Error message: "Task field is required to save the timesheet."

​

### Timesheet Matching

When a Split is created from a Timesheet Detail, its parent Timesheet must match the Timesheet on that Timesheet Detail.

---

## Exporting Timesheet Splits

Klient does not include a dedicated export button for Timesheet Splits. To export them, use standard Salesforce reporting:

- **Report:** build a report on the **Timesheet Split** object, group by Resource, Project, or Task, add the date and hours columns you need, then use the report’s **Export** action.
- **List view:** open a Timesheet Split list view and use the list view **Export** option.

Several ready-made reports are also available out of the box (see [Klient Reports and Dashboards](https://krowsoftware.my.site.com/featurehub/article?urlName=Klient-Reports-and-Dashboards)), such as **Klient - Resources Timesheet Splits**.

# Related Articles

[Timesheet](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=timesheet-object-reference&tab=helparticle)
[Klient Project](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-project-object-reference&tab=helparticle)
[Klient Task](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-task-object-reference&tab=helparticle)
[Account](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=account-object-reference&tab=helparticle)
[Project Resource](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-resource-object-reference&tab=helparticle)
[Project Role](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-roles-object-reference&tab=helparticle)
