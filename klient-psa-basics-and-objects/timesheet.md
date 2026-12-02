---
title: "Timesheet"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AWwHKAW"
keywords: "weekly time container, timesheet fields reference, approval status submitted approved rejected, roll up of billable hours, utilization on a timesheet, week start and end date, project resource and user on timesheet, total bill and cost amount, private sharing, one week for one resource"
---

# Timesheet

> Reference for the Timesheet object (Krow__Timesheet__c): weekly time container per resource driving approval, utilization, billing, and cost.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AWwHKAW)*

---

##### Table Of Contents

- [Description](#description)

  - [Good to know](#good-to-know)
  - [Data Model](#data-model)

- [Object Details](#object-details)

  - [Field Dictionary](#field-dictionary)
  - [How Calculated Fields Work](#calc)
  - [Buttons & Components](#buttons-components)

    - [Time Entry](#comp-time-entry)
    - [Approval](#comp-approval)
    - [Manage Sharing](#btn-manage-sharing)
    - [Related Lists](#comp-related-lists)

  - [Field Sets](#field-sets)
  - [Validation Rules](#validation-rules)

- [Related Articles](#related-articles)

---

# Timesheet - Klient PSA Basics

The Timesheet groups the hours a single resource logs against a project for one week. It is the container that drives time approval, utilization, billing, and cost reporting in Klient PSA.

---

# Description

The **Timesheet** object (`Krow__Timesheet__c`) represents the time entered for a project and tasks by a single user over a defined week. Each Timesheet is identified by an auto-number name (format `T{00000000}`) and ties together a Klient Project, a Project Resource, and the User whose hours it records, bounded by a Week Start Date and Week End Date.

Hours flow up to the Timesheet from its child Timesheet Split and Timesheet Detail records through roll-up summary and formula fields, producing totals for billable hours, non-billable hours, bill amount, and cost amount. Klient Task Time records are linked to the Timesheet by a lookup and do not roll up; their total is kept in the Task Time Hours field. The Timesheet also carries an Approval Status that moves through the time-approval lifecycle (Submitted, Recalled, Approved, Rejected), along with an Approver Comment captured during that process.

​

## Good to know

- A Timesheet is scoped to one **week** for one resource, delimited by the **Week Start Date** (`Krow__Week_Start_Date__c`) and **Week End Date** (`Krow__Week_End_Date__c`).
- The **User** (`Krow__User__c`) field records the user the Timesheet is filled for, while the **Project Resource** (`Krow__Project_Resource__c`) links the Timesheet to the corresponding Project Resource record.
- Hour and amount totals are not entered directly on the Timesheet. **Total Billable Hours** (`Krow__Total_Billable_Hours_New__c`), **Total Non-Billable Hours** (`Krow__Total_Non_Billable_Hours__c`), **Total Bill Amount** (`Krow__Total_Bill_Amount__c`), and **Total Cost Amount** (`Krow__Total_Cost_Amount__c`) are roll-up summaries from child Timesheet Split records.
- **Total Hours** (`Krow__Total_Hours__c`) is a formula that adds Total Billable Hours and Total Non-Billable Hours together.
- **Utilization** (`Krow__Utilization__c`) is calculated as Total Billable Hours divided by scheduled hours, and is blank when no scheduled hours are present.
- The **Approval Status** (`Krow__Approval_Status__c`) field has field history tracking enabled, so changes through the approval lifecycle are recorded.
- The object's organization-wide default sharing is **Private**. When a Timesheet is submitted, Klient PSA automatically shares it (with edit access) with the timesheet user's manager and that manager's delegated approver (sharing reason Manager Sharing) and with the Project Owner (sharing reason Project Manager Sharing), depending on the **Share Timesheet with Manager** and **Share Timesheet with Project Manager** settings in Klient Timesheet Configuration. The **Manage Sharing** button re-applies this sharing on demand.
- **Account** (`Krow__Account__c`) is a text formula that pulls the account name from the related Klient Project, so the customer is visible without opening the project.

​

## Data Model

The Timesheet is the weekly container for logged time. It looks up to Klient Project (`Krow__Project__c`), Project Resource (`Krow__Project_Resource__c`), User (`Krow__User__c`) and Project Owner (`Krow__Project_Owner__c`, a User); all four are lookups, not master-detail. Below are its key child objects:

| **Child Object** | **API Name** | **Description** |
| --- | --- | --- |
| Timesheet Split | `Krow__Timesheet_Split__c` | Individual time allocations that roll up to the Timesheet's billable hours, non-billable hours, bill amount, and cost amount totals. |
| Timesheet Detail | `Krow__Timesheet_Detail__c` | One weekly timesheet line (per task) holding the hours for each day of the week, Sunday to Saturday, plus daily notes; its Total Hours roll up to the Timesheet Hours field. |
| Klient Task Time | `Krow__Task_Time__c` | Time logged against tasks, linked to the Timesheet by a lookup (related list Klient Task Times). If the Timesheet is deleted the link is cleared and the Task Time is kept. Its hours do not roll up; the Task Time Hours field holds their total. |

---

# Object Details

## Field Dictionary

​ Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| ***OBJECT API NAME*** | ***OBJECT LABEL*** | ***OBJECT PREFIX*** | ***No. Fields*** |
| --- | --- | --- | --- |
| Krow__Timesheet__c | ***Timesheet*** | ***a2x*** | ***27*** |
| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| **Fields** |  |  |  |
| `Name` | Timesheet Name | Auto Number (T{00000000}) | The unique reference Salesforce generates for each Timesheet, for example T00001234. It cannot be edited. |
| `Krow__User__c` | User | Lookup(User) | The person whose time this Timesheet holds, filled in on create from the Project Resource’s user (or the creator). It becomes the record owner and sets who it is shared with when submitted.<br>⚙ **Set on create from the Project Resource’s user (or the creating user)** — [How it works](#calc-approval) |
| `Krow__Project_Resource__c` | Project Resource | Lookup(Project Resource) | The Project Resource whose time this Timesheet holds. Filled in from the User’s resource if left blank on create. Saving is blocked when that resource’s Project Assignment is closed for time entry.<br>⚙ **Filled from the User’s resource when left blank on create** |
| `Krow__Project__c` | Klient Project | Lookup(Klient Project) | The Klient Project this Timesheet records time against. It is set when the Timesheet is created and cannot be changed afterwards. In multi-currency orgs the Timesheet takes the project’s currency. |
| `Krow__Project_Owner__c` | Project Owner | Lookup(User) | The Klient Project’s owner, copied when the Timesheet is created (blank if a queue owns the project) and not updated later. On submission the Timesheet is shared with this user if Share Timesheet with Project Manager is ticked. |
| `Krow__Account__c` | Account | Formula (Text) | The name of the Account on the Timesheet’s Klient Project. Blank when the project has no Account.<br>⚙ **Formula: Klient Project > Account > Account Name** |
| **Period** |  |  |  |
| `Krow__Week_Start_Date__c` | Week Start Date | Date | The first day of the period this Timesheet covers, set on create from the Week Start Day in Klient Configuration. With the month split, a Timesheet can start on the 1st, mid-week.<br>⚙ **Set on create from the Week Start Day setting** — [How it works](#calc-period) |
| `Krow__Week_End_Date__c` | Week End Date | Date | The last day of the period, normally Week Start Date + 6 days. With the month split, a Timesheet can end on the last day of the month and a second one covers the rest of the week.<br>⚙ **Week Start Date + 6 days; cut at month end when Enable Timesheet Split By Month is ticked** — [How it works](#calc-period) |
| **Approval** |  |  |  |
| `Krow__Approval_Status__c` | Approval Status | Picklist | Where the Timesheet is in approval. Values: Submitted, Rejected, Recalled, Approved; blank means saved but not yet submitted. Submitting sets Submitted, recalling clears it, and approving or rejecting sets Approved or Rejected. It stays in step with its time lines (Timesheet Splits): a change here is copied to every line, and when every line with hours has the same status, the Timesheet takes that status. Field history is tracked.<br>⚙ **Setting: Managed by submit, recall and approval; kept in step with the Timesheet’s time lines** — [How it works](#calc-approval) |
| `Krow__Approver_Comment__c` | Approver Comment | Long Text Area(32768) | The comment the approver gives when approving or rejecting the whole Timesheet, for example from Mass Timesheet Approval. Comments on individual time lines are stored on the Timesheet Split records instead. |
| **Hours & Utilization** |  |  |  |
| `Krow__Total_Billable_Hours_New__c` | Total Billable Hours | Roll-Up Summary (SUM Timesheet Split) | Billable hours on this Timesheet, whatever their approval status. A change triggers a recalculation of the resource’s utilization.<br>⚙ **Roll-up: SUM of Timesheet Split Hours where Billable = true** — [How it works](#calc-hours) |
| `Krow__Total_Non_Billable_Hours__c` | Total Non-Billable Hours | Roll-Up Summary (SUM Timesheet Split) | Non-billable hours on this Timesheet, whatever their approval status. A change triggers a recalculation of the resource’s utilization.<br>⚙ **Roll-up: SUM of Timesheet Split Hours where Billable = false** — [How it works](#calc-hours) |
| `Krow__Total_Hours__c` | Total Hours | Formula (Number) | All hours on this Timesheet, blanks counted as zero. The Approval Status is only taken from the time lines when Total Hours is above zero.<br>⚙ **Formula: Total Billable Hours + Total Non-Billable Hours** |
| `Krow__Task_Timesheet_Hours__c` | Timesheet Hours | Roll-Up Summary (SUM Timesheet Detail) | Hours from this Timesheet’s weekly Timesheet Detail rows (one per task). It normally equals Total Hours, which is built from the daily Timesheet Splits instead.<br>⚙ **Roll-up: SUM of Timesheet Detail Total Hours** — [How it works](#calc-hours) |
| `Krow__Total_Task_Time_Hours__c` | Task Time Hours | Number(16, 2) | Hours from the Klient Task Time records linked to this Timesheet, with Minutes counted as a fraction of an hour. Hours on Timesheet Detail rows are not included; see Timesheet Hours.<br>⚙ **Calculated: sum of Total Hours on linked Klient Task Time records** — [How it works](#calc-hours) |
| `Krow__Utilization__c` | Utilization | Formula (Number) | A ratio (0.75 means 75%). Scheduled hours are no longer stored on Timesheets, so it is blank on newer ones; use utilization on resources and projects instead.<br>⚙ **Formula: Total Billable Hours / stored scheduled hours (blank when those are blank or 0)** |
| **Billing & Cost** |  |  |  |
| `Krow__Total_Bill_Amount__c` | Total Bill Amount | Roll-Up Summary (SUM Timesheet Split) | The billable value of this Timesheet, whatever the approval status. Non-billable time adds nothing here.<br>⚙ **Roll-up: SUM of Timesheet Split Bill Amount where Billable = true** — [How it works](#calc-amounts) |
| `Krow__Total_Cost_Amount__c` | Total Cost Amount | Roll-Up Summary (SUM Timesheet Split) | The cost of this Timesheet, billable and non-billable time together, whatever the approval status.<br>⚙ **Roll-up: SUM of Timesheet Split Cost Amount (all splits)** — [How it works](#calc-amounts) |
| **Integration Fields** |  |  |  |
| `Krow__Intacct_Timesheet_Id__c` | Intacct Timesheet Id | Text(30) | Legacy field from the retired Sage Intacct timesheet sync. No longer used. |
| `Krow__Sync_Result__c` | Sync Result | Long Text Area(32768) | Legacy field from the retired Sage Intacct timesheet sync. No longer used. |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | Salesforce’s unique identifier for this Timesheet, set automatically when the record is created. |
| `OwnerId` | Owner ID | Lookup(User,Group) | The user or queue that owns this Timesheet. On create, Klient PSA sets it to the Timesheet’s User (or the person creating it if User is blank), so each person owns their own Timesheets. Changing User later does not change the owner. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | The currency of this Timesheet in multi-currency orgs. When a Timesheet with a Klient Project is created, Klient PSA sets it to that project’s currency. Total Bill Amount and Total Cost Amount are shown in this currency. |
| `CreatedById` | Created By ID | Lookup(User) | The user who created this Timesheet. Because Klient PSA often creates Timesheets automatically when time is logged, this may be the person logging time rather than an administrator. |
| `CreatedDate` | Created Date | Date/Time | When this Timesheet was created. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | The user who last modified this Timesheet. This includes changes Klient PSA makes automatically, such as refreshing Task Time Hours. |
| `LastModifiedDate` | Last Modified Date | Date/Time | When this Timesheet was last modified, by a user or by Klient PSA automation. |

## How Calculated Fields Work

Fields with a **⚙** line in the Field Dictionary are filled in by Klient PSA or by Salesforce. Two rules apply throughout:

- **Every saved time line counts.** The hour and amount totals add up the Timesheet’s time lines whatever their approval status: saved, submitted, rejected and approved time all count.
- **Set once, on create.** Week Start Date, Week End Date, User and Project Resource are filled in when the Timesheet is created and are not recalculated on later edits.

### 1. Week dates and the month split

When a Timesheet is created, Week Start Date is moved back to the most recent **Week Start Day** in Klient Configuration (Monday if not set), and Week End Date is six days later. When **Enable Timesheet Split By Month** is ticked in Klient Configuration and the week crosses a month end, Klient PSA ends this Timesheet on the last day of the month and creates a second Timesheet for the same Klient Project and Project Resource, from the 1st of the next month to the original end date. Timesheets created already Submitted or Approved are not split.

| **Enable Timesheet Split By Month** | **Timesheets for the week** | **Period covered** |
| --- | --- | --- |
| Not ticked | One | Week Start Date to Week Start Date + 6 days |
| Ticked, week crosses a month end | Two | Week Start Date to the month end; then the 1st of the next month to the original end date |

**Example.** Week Start Day = Monday; time is entered on Thursday 30 October 2025. Week Start Date = **27 October 2025**, Week End Date = **2 November 2025**. With Enable Timesheet Split By Month ticked, this Timesheet ends on **31 October 2025** and a second Timesheet covers **1 to 2 November 2025**.

### 2. Approval Status, time lines and sharing

| **Approval Status** | **How it is set** |
| --- | --- |
| Blank | Saved but not yet submitted. Recalling a Timesheet also clears the status back to blank and withdraws the pending approval request |
| Submitted | When the resource submits (unless already Submitted or Approved). An approval request is started unless **Disable Timesheet Approval Submission** is ticked in Klient Configuration |
| Approved, Rejected | By the org’s own approval process or by Mass Timesheet Approval (Klient PSA does not ship an approval process) |

- **Two-way sync with the time lines.** A change to the Timesheet’s status is copied to all its Timesheet Splits. When a split’s status changes, the Timesheet takes that status only if every split with hours has the same status and Total Hours is above zero; otherwise it keeps its current status.
- **Sharing on submission.** A submitted Timesheet is shared, with edit access, with the User’s active manager and that manager’s delegated approver (when **Share Timesheet with Manager** is ticked) and with the Project Owner (when **Share Timesheet with Project Manager** is ticked), both in Klient Timesheet Configuration. Changing the User removes the old manager’s share. The Manage Sharing button re-applies this sharing.
- **Re-edits are re-checked.** When a Recalled or Rejected Timesheet is edited, saving is blocked if none of the resource’s Project Assignments on the Klient Project is open for time entry.

**Example.** A Timesheet has three splits with hours. The approver rejects one: the splits read Approved, Approved, Rejected, so the Timesheet keeps its previous status. When the resource re-submits the rejected line and all three read Submitted, the Timesheet becomes **Submitted**.

**Example.** A Timesheet whose only split has 0 hours has Total Hours = 0, so a status change on that split does not change the Timesheet’s Approval Status.

### 3. Hour totals

| **Field** | **Adds up** | **From** |
| --- | --- | --- |
| Total Billable Hours | Hours where Billable is ticked | Timesheet Splits (roll-up) |
| Total Non-Billable Hours | Hours where Billable is not ticked | Timesheet Splits (roll-up) |
| Total Hours | Total Billable Hours + Total Non-Billable Hours | Formula |
| Timesheet Hours | Total Hours (the seven day fields, Sunday to Saturday) | Timesheet Details (roll-up) |
| Task Time Hours | Total Hours (Hours + Minutes / 60) | Klient Task Time records linked to the Timesheet |
| Utilization | Total Billable Hours ÷ scheduled hours stored on the Timesheet | Formula |

- **Roll-ups update straight away** when a Timesheet Split or Timesheet Detail is saved. When Total Billable Hours or Total Non-Billable Hours changes, or a Timesheet is created or deleted, Klient PSA recalculates the Project Resource’s utilization for the Timesheet’s dates, unless resource utilization is disabled.
- **Task Time Hours** is refreshed by Klient PSA when a linked Klient Task Time is created, deleted, moved to another Timesheet or has its Total Hours changed. Edits made while **Disable Timesheet Trigger** is ticked in Klient Trigger Settings do not refresh it (creating and deleting records still do).
- **Utilization** is a ratio, not a percentage, and is blank when scheduled hours are blank or 0. Klient PSA no longer stores scheduled hours on Timesheets, so newer Timesheets show no Utilization; older ones may keep a value.

**Example.** Splits: 8 h billable, 6 h billable, 2 h non-billable. Total Billable Hours = **14**, Total Non-Billable Hours = **2**, Total Hours = **16**. Two Timesheet Detail rows of 10 h and 6 h give Timesheet Hours = **16**.

**Example.** Two linked Klient Task Time records: 3 Hours 30 Minutes (3.5) and 4 Hours 15 Minutes (4.25). Task Time Hours = **7.75**.

**Example.** An older Timesheet with 40 stored scheduled hours and 30 Total Billable Hours: Utilization = 30 / 40 = **0.75**. A new Timesheet with no stored scheduled hours: Utilization is **blank**, whatever its billable hours.

### 4. Bill and cost amounts

| **Field** | **Adds up (per Timesheet Split)** | **Splits included** |
| --- | --- | --- |
| Total Bill Amount | Bill Amount = Bill Rate × Hours | Billable only |
| Total Cost Amount | Cost Amount = Cost Rate × Hours | All, billable and non-billable |

Both are Salesforce roll-up summaries: they recalculate straight away when a Timesheet Split is created, edited or deleted, with no filter on approval status. In multi-currency orgs each split’s amount is converted into the Timesheet’s currency, which Klient PSA sets to the Klient Project’s currency when the Timesheet is created.

**Example.** Splits: 5 billable hours at a Bill Rate of 150 (750), 3 billable hours at 120 (360), 2 non-billable hours at 150 (300, excluded). Total Bill Amount = **1,110**.

**Example.** Splits: 5 billable hours at a Cost Rate of 80 (400) and 2 non-billable hours at 80 (160). Total Cost Amount = **560**.

​

## Buttons & Components

### Time Entry

The Timesheet record page embeds the Klient weekly timesheet grid (the same screen as My Timesheets) directly below the header, so the week's hours can be viewed and entered without leaving the record. Hours are saved to the Timesheet's child Timesheet Detail and Timesheet Split records rather than on the Timesheet header, and the Timesheet's hour and amount totals (billable hours, non-billable hours, bill amount, and cost amount) roll up automatically.

​

### Approval

The Timesheet record page shows a Timesheet Approval path across the top that tracks the Approval Status (`Krow__Approval_Status__c`) through Submitted, Rejected, Recalled and Approved. The page layout includes the Submit for Approval action and an Approval History related list. An approver can record a note in the Approver Comment field, and changes to Approval Status are captured by field history tracking.

​

### Manage Sharing

A button on the Timesheet that re-applies Klient PSA's automatic sharing for the record and then returns you to it. It shares the Timesheet (with edit access) with the timesheet user's manager and that manager's delegated approver, and with the Project Owner, according to the Share Timesheet with Manager and Share Timesheet with Project Manager settings in Klient Timesheet Configuration. It does not open a page for choosing who to share with.

​

### Related Lists

The Timesheet page layout shows related lists for Timesheet Details, Timesheet Splits, Approval History and Timesheet History.

​

## Field Sets

- **MassTimeSheetFieldSet**: used on the mass timesheet page. Displays Account, Total Bill Amount and Total Cost Amount; Project Owner, Total Billable Hours, Total Hours, Total Non-Billable Hours, Utilization, Week End Date and Week Start Date are available to add.
- **MassTimeSheetRollupFieldSet**: determines the summary information displayed on the Timesheet Approval interface: Total Hours, Total Billable Hours, Total Non-Billable Hours, Total Bill Amount and Total Cost Amount.

​

## Validation Rules

There are no active validation rules defined on the Timesheet object.

---

# Related Articles

[Klient Project](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=klient-project-object-reference&tab=helparticle)
[Project Resource](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-resource-object-reference&tab=helparticle)
[Timesheet Detail](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=timesheet-detail-object-reference&tab=helparticle)
[Timesheet Split](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=timesheet-split-object-reference&tab=helparticle)
