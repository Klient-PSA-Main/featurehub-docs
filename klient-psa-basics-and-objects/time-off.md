---
title: "Time Off"
type: "Help Article"
feature: ""
category: ""
published: "2026-11-27"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXabKAG"
keywords: "vacation or leave record, resource away for a period, time off fields, approval status on time off, total absence days and hours, start and end date of leave, time off type record type, notes on an absence, book leave object, request time away, change time off, cancel time off, delete approved time off, time off still on timesheet, pto line, auto-submit not working, full PTO week not submitted, time off from HR integration, auto approve time off timesheet"
---

# Time Off

> The Time Off object represents a period during which a Project Resource is normally scheduled to be available but is not working.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXabKAG)*

---

##### Table Of Contents

- [Description](#description)
- [Good to Know](#good-to-know)
- [Data Model](#data-model)
- [Field Dictionary](#fields)
- [How Calculated Fields Work](#calc)
- [Buttons & Components](#buttons)
- [Validation Rules](#validation)
- [Related Articles](#related-articles)

# Time Off

The Time Off object represents a period during which a Project Resource is normally scheduled to be available but is not working, such as vacation or sick leave. A Time Off can cover full days, or part of a single day when a Start Time and End Time are set.

The API name of this object is `Krow__Time_Off__c`.

---

# Good to Know

- The record Name (Time Off Name) is system-generated as an auto-number in the format TO-1, TO-2 and so on.
- Each Time Off belongs to a Project Resource. It is the parent of 2 related child objects: Time-Off Split (master-detail, created automatically) and Timesheet Detail (lookup).
- When a Time Off is saved, Klient PSA automatically creates one Time-Off Split per working day in the date range, using the resource's schedule and holidays. If the dates, hours or resource change, the splits are rebuilt; deleting a Time Off deletes its splits.
- Only Approved time off reduces the resource's capacity and counts in utilization. When a Time Off is Approved, Klient PSA creates matching PTO Timesheet Detail entries for its days (when **Include PTO on Timesheets** is ticked in Klient Timesheet Configuration, the default). If the approval is withdrawn or the Time Off is deleted, those timesheet entries are removed.
- The record owner is set to the Project Resource's user when the Time Off is created and whenever the resource changes.
- Time Off records are private. When the **Share Time-Off with Manager** setting is enabled in Klient User Configuration, a Submitted Time Off is shared (edit access) with the resource's manager and delegated approver.

---

# Data Model

The following objects are related to this object:

| **Object** | **API Name** | **Relationship** |
| --- | --- | --- |
| Project Resource | `Krow__Project_Resources__c` | Parent. Lookup through the Project Resource field (related list Time Off). The Resource Is Required rule makes it mandatory. |
| Time-Off Split | `Krow__Time_Off_Split__c` | Child. Master-detail through its Time Off field (related list Time-Off Splits). Created automatically, one per day. |
| Timesheet Detail | `Krow__Timesheet_Detail__c` | Child. Lookup through its Time Off field (related list Timesheet Details); cleared if the Time Off is deleted. |

---

# Field Dictionary

Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| --- | --- | --- | --- |
| **Core Information** |  |  |  |
| `Name` | Time Off Name | Auto Number | Reference number Salesforce gives each Time Off request automatically when it is saved, in the format TO-1, TO-2 and so on. It cannot be edited. |
| `Krow__Notes__c` | Notes | Long Text Area(32768) | Free-text comments about the absence, such as the reason or hand-over details for the approver. The notes are copied into the calendar event created from the time off and shown on approved time off in the Resource Planner. |
| `Krow__Type__c` | Type | Picklist | The kind of absence. Delivered values: Vacation and Sick (admins can add more). The Type is the title of the calendar event created from the time off and the label shown on timesheets and in the Resource Planner. It also decides utilization: once any Time Off Type records exist, only time off whose Type matches a Time Off Type with Include in Utilization ticked counts. With no Time Off Type records, all time off counts. Locked once Approved.<br>⚙ **Setting: Decides whether the absence counts in utilization, through matching Time Off Type records** — [How it works](#calc-type) |
| `Krow__Total_Absence_Days__c` | Total Absence (Days) | Roll-Up Summary (COUNT Time-Off Split) | Number of days that actually carry absence hours. Weekends, non-working days and holidays are not counted, so it can be lower than the calendar days from Start Date to End Date.<br>⚙ **Roll-up: count of daily Time-Off Splits with Hours greater than 0** — [How it works](#calc-splits) |
| **Status & Approval** |  |  |  |
| `Krow__Approval_Status__c` | Approval Status | Picklist | Approval stage: Submitted, Rejected, Recalled or Approved (blank until submitted), usually set by your approval process. Only Approved time off reduces capacity in the Resource Planner and task scheduling, counts in utilization, adds PTO timesheet lines and can create a calendar event. Leaving Approved, or deleting approved time off, removes those timesheet lines. Once Approved, Project Resource, Start Date, End Date, Hours and Type are locked.<br>⚙ **Setting: Approved drives capacity, utilization, timesheet PTO lines and calendar events** — [How it works](#calc-approval) |
| **Assignment & Resource** |  |  |  |
| `Krow__Project_Resource__c` | Project Resource | Lookup(Project Resources) | The resource who is absent. Required; if blank on create, it is filled with the record owner’s resource. The owner is then set to the resource’s user, and the resource’s schedule and holidays drive the hours. Locked once Approved. |
| **Scheduling & Dates** |  |  |  |
| `Krow__Start_Date__c` | Start Date | Date | First day of the absence. Required. Changing it re-spreads the hours over the new date range and recalculates Hours from the resource’s schedule. Cannot be changed once the time off is Approved. |
| `Krow__End_Date__c` | End Date | Date | Last day of the absence (inclusive). Required, and cannot be earlier than Start Date. Changing it re-spreads the hours over the new date range and recalculates Hours from the resource’s schedule. Cannot be changed once the time off is Approved. |
| `Krow__Start_Time__c` | Start Time | Time | Start time for a partial-day absence; leave blank for a full day. If set, End Time must be set too and be later. It only changes the display in the hourly Resource Planner and Tasks Home calendar, not Hours, so enter Hours to match. |
| `Krow__End_Time__c` | End Time | Time | End time for a partial-day absence; leave blank for a full day. If set, Start Time must be set too and End Time must be later. It only changes the display in the hourly Resource Planner and Tasks Home calendar, not Hours. |
| **Hours & Capacity** |  |  |  |
| `Krow__Hours__c` | Hours | Number(16, 2) | Total hours of absence. Filled from the resource’s schedule when left blank or 0 on create. Changing Start Date, End Date or Project Resource recalculates it and replaces any typed value.<br>⚙ **From the resource’s schedule when blank on create, or when dates or resource change** — [How it works](#calc-hours) |
| `Krow__Total_Absence_Hours__c` | Total Absence (Hours) | Roll-Up Summary (SUM Time-Off Split) | Hours actually placed on the resource’s calendar, day by day. Normally equals Hours; it is the absence figure shown in the Tasks Home calendar.<br>⚙ **Roll-up: sum of Hours on the daily Time-Off Splits** — [How it works](#calc-splits) |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | Unique 18-character Salesforce identifier of the record, created automatically. |
| `OwnerId` | Owner ID | Lookup(User,Group) | Owner of the time off. Klient PSA sets it to the Project Resource’s user, on create and whenever the resource changes. Time Off is private: the owner, their role hierarchy and, after submission, their manager and delegated approver can see it. |
| `IsDeleted` | Deleted | Checkbox | Ticked by Salesforce when the record is in the Recycle Bin. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | Record currency, present only in orgs with multiple currencies enabled. Time Off has no money fields, so Klient PSA does not use it. |
| `RecordTypeId` | Record Type ID | Lookup(RecordType) | Record type of the time off. Klient PSA does not ship record types for Time Off; this field only appears if your org adds them. |
| `CreatedDate` | Created Date | Date/Time | Date and time the record was created. Set by Salesforce. |
| `CreatedById` | Created By ID | Lookup(User) | User who created the record. Set by Salesforce. This can differ from the owner, because Klient PSA makes the resource’s user the owner. |
| `LastModifiedDate` | Last Modified Date | Date/Time | Date and time the record was last changed by a user or automation. Set by Salesforce. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | User who last changed the record. Set by Salesforce. |
| `SystemModstamp` | System Modstamp | Date/Time | Date and time of the last change by a user or by Salesforce itself. Used by integrations and reports to find changed records. |
| `LastActivityDate` | Last Activity Date | Date | Latest date of a closed task or an event related to this time off. Set by Salesforce. If Create Event from Time-Off is on, the calendar events Klient PSA creates for approved time off are related to the record and count here. |
| `LastViewedDate` | Last Viewed Date | Date/Time | When the current user last opened the record. Set by Salesforce. |
| `LastReferencedDate` | Last Referenced Date | Date/Time | When the current user last opened the record or a record related to it. Set by Salesforce. |

# How Calculated Fields Work

Fields with a **⚙** line in the Field Dictionary are filled in by Klient PSA or change how the time off behaves. Two rules apply throughout:

- **Only Approved time off affects planning.** Capacity in the Resource Planner and task scheduling, utilization and timesheet PTO lines use Approved time off only. Total Absence (Days) and Total Absence (Hours) count the time off whatever its Approval Status.
- **Approved time off is locked.** Once Approved, Project Resource, Start Date, End Date, Hours and Type can no longer be changed.

### 1. How Hours is filled in

- **On create, when Hours is blank or 0:** Klient PSA adds up the resource's scheduled hours for each day from Start Date to End Date, using the Resource Schedule that applies on that day, otherwise the resource's latest Work Schedule.
- **On create, when you enter Hours:** your value is kept.
- **When Start Date, End Date or Project Resource changes later:** Hours is recalculated from the resource's Work Schedule and any value you typed is replaced. Changing only Hours keeps your value.
- Start Time and End Time are not used: for a partial day, enter Hours yourself.

**Example.** Work Schedule: 8 hours Monday to Friday. A request from Monday to Friday with Hours blank gets Hours = 5 × 8 = **40**. You then type 36 and save: 36 is kept. You later change the End Date to Thursday: Hours is recalculated to 4 × 8 = **32**, and the 36 you typed is gone.

### 2. Daily Time-Off Splits and the Total Absence fields

When a Time Off is saved, Klient PSA spreads its Hours across the days from Start Date to End Date and creates one Time-Off Split per day:

- Each day gets up to the resource's scheduled hours for that day (Resource Schedule if one applies, otherwise the latest Work Schedule) until Hours is used up. Days with 0 scheduled hours are skipped, and a holiday in the resource's Holiday Schedule reduces what can go on that day.
- Hours left over at the end are added to the last day that received hours.
- The splits are rebuilt whenever Start Date, End Date, Hours or Project Resource changes, and deleted with the Time Off.
- **Total Absence (Days)** counts the splits with more than 0 hours. **Total Absence (Hours)** adds up their hours.

| **Hours** | **Fri** | **Sat** | **Sun** | **Mon** | **Tue** | **Total Absence (Days)** | **Total Absence (Hours)** |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 24 | 8 | skipped | skipped | 8 | 8 | 3 | 24 |
| 20 | 8 | skipped | skipped | 8 | 4 | 3 | 20 |

**Example.** The resource works 8 hours Monday to Friday and takes time off from Friday to the following Tuesday: 5 calendar days. With Hours = 24 the splits are Fri 8, Mon 8, Tue 8, so Total Absence (Days) = **3**, not 5, and Total Absence (Hours) = **24**. With Hours = 20 the splits are Fri 8, Mon 8, Tue 4: still **3** days.

### 3. What Approval Status does

| **Approval Status** | **What Klient PSA does** |
| --- | --- |
| Submitted | If **Share Time-Off with Manager** is ticked in Klient User Configuration (default ticked), the record is shared with edit access with the resource's manager and delegated approver. |
| Approved | The time off is subtracted from the resource's available capacity in the Resource Planner, task scheduling and utilization, and task and assignment hours are recalculated for those dates. If **Include PTO on Timesheets** is ticked in Klient Timesheet Configuration (default ticked), PTO timesheet lines are created for each week covered, from the daily split hours; lines that cross a month end are split. If **Create Event from Time-Off** is ticked in the owner's Klient User Configuration (default unticked), an all-day calendar event is created with the Type as title and the Notes as description. |
| Moved away from Approved | The PTO timesheet lines for this time off are deleted and task and assignment hours are recalculated. Deleting approved time off also deletes its PTO timesheet lines and its events. |
| Rejected, Recalled | No other automatic effect. |

**Auto-submit.** If **Auto-submit TS on TO Approval** is also ticked (default ticked) and the week's PTO hours equal the resource's weekly Work Schedule total, with no other hours that week, the timesheet is sent for approval automatically.

**Whose setting applies.** Klient reads **Auto-submit TS on TO Approval** for the user who approves the time off, not for the resource. It uses that user’s own Klient Timesheet Configuration entry if one exists, otherwise the entry for their profile, otherwise the organization default. If time off is approved by an integration user or by a manager whose profile or user entry has the box unticked, the week is not submitted, even when the organization default is ticked.

**Submit only.** Auto-submit sends the timesheet into your Timesheet approval process. It does not approve it. Whether it is then approved depends on that process.

**Checked once.** The check runs when the time off becomes Approved. Weeks that were skipped are not picked up later and must be submitted manually.

**Example.** A resource on 8 hours Monday to Friday (40 a week) has 16 hours of time off on Monday and Tuesday. While it is Submitted, the Resource Planner still shows **40** hours available. Once Approved, it shows **24**, and the timesheet gets PTO lines of 8 on Monday and 8 on Tuesday. If the time off is later Recalled, those two lines are deleted. A full week off (40 hours approved, nothing else logged) is submitted for approval automatically.

### 4. How Type decides utilization

- Klient PSA matches the Type to the Time Off Type Name of your Time Off Type records (set up in the onboarding wizard or on the Time Off Type tab).
- Once any Time Off Type record exists, only time off whose Type matches a Time Off Type with **Include in Utilization** ticked (default ticked) counts toward utilization. A Type with no matching record is left out, and if no record is ticked, no time off counts.
- With no Time Off Type records at all, every time off counts.

**Example.** Time Off Types: Vacation (Include in Utilization ticked) and Sick (unticked). A resource has 8 hours of approved Vacation and 8 hours of approved Sick in the same week: only the **8** Vacation hours are used in utilization. If you delete both Time Off Type records, all **16** hours count.

---

# Buttons & Components

| **Button / Link** | **Description** |
| --- | --- |
| Manage Sharing | Re-applies the Time Off's manager sharing: shares the record with edit access to the resource's manager and delegated approver (when the Share Time-Off with Manager setting is enabled), then returns to the record. It is not on the default page layout; an admin can add it. |
| Submit for Approval | Standard button on the Time Off layout that sends the request into the org's approval process. Approval steps are shown in the Approval History related list. |
| Time Off Record Page | The Lightning record page for Time Off shows a highlights panel, the record details and the related lists (Time-Off Splits and Approval History). |

---

# Validation Rules

| **Rule** | **Error Message** |
| --- | --- |
| End Date smaller then Start Date | End date cannot be less than the start date |
| Prevent Edit Approved Time Off | Approved Time-off won't be edited. |
| Resource Is Required | Specify Project Resource for whom time-off is entered. |
| Partial Day Time Range Valid | For a partial-day Time Off, set both Start Time and End Time, with End Time after Start Time. |

---

# Related Articles

[Project Resource](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-resource-object-reference&tab=helparticle)
[Time-Off Split](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=time-off-split-object-reference&tab=helparticle)
[Timesheet Detail](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=timesheet-detail-object-reference&tab=helparticle)
[How do I change or cancel an approved Time Off in Klient PSA?](https://krowsoftware.my.site.com/featurehub/article?urlName=change-or-cancel-approved-time-off)
