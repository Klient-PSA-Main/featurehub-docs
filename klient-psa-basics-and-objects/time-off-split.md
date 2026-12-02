---
title: "Time-Off Split"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXcDKAW"
keywords: "a single day of time off, hours per day of leave, time off split fields, daily absence record, one day within a time off record, child of time off"
---

# Time-Off Split

> The Time-Off Split object represents a single day within a Time Off record.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXcDKAW)*

---

##### Table Of Contents

- [Description](#description)
- [Good to Know](#good-to-know)
- [Data Model](#data-model)
- [Field Dictionary](#fields)
- [How Calculated Fields Work](#calc)
- [Related Articles](#related-articles)

# Time-Off Split

The Time-Off Split object represents a single day within a Time Off record, capturing the hours of time off taken on that date.

The API name of this object is `Krow__Time_Off_Split__c`.

---

# Good to Know

- This is a detail record in a master-detail relationship with **Time Off**; it inherits sharing and ownership from its parent and is deleted with it.
- The record `Name` is system-generated (auto-number, in the format TOS-0000).
- Time-Off Splits are created automatically when a Time Off record is saved: the Time Off hours are spread day by day from the Start Date to the End Date, following the resource’s schedule (Resource Schedule, otherwise Work Schedule) and holiday schedule. If the Start Date, End Date, Hours or Project Resource of the Time Off change, its splits are deleted and rebuilt. Adding, changing or deleting a split recalculates the resource’s utilization. There is normally no need to create or edit splits by hand.
- The split hours roll up to the parent Time Off: Total Absence (Hours) sums the Hours of all splits, and Total Absence (Days) counts the splits with more than 0 hours.

---

# Data Model

This object is a child of Time Off (`Krow__Time_Off__c`) through the Time Off (`Krow__Time_Off__c`) master-detail field; the splits appear on the Time Off record in the Time-Off Splits related list. Time-Off Split has no child objects of its own.

---

# Field Dictionary

Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| --- | --- | --- | --- |
| **Core Information** |  |  |  |
| `Name` | Time-Off Split Name | Auto Number | Reference number Salesforce gives each Time-Off Split automatically, in the format TOS-0001. You cannot edit it. |
| `Krow__Resource__c` | Resource | Formula(Text) | Name of the resource taking the time off, read from the parent Time Off’s Project Resource. Read-only; blank if the Time Off has none.<br>⚙ **Formula: Name of the Time Off’s Project Resource** |
| **Relationships** |  |  |  |
| `Krow__Time_Off__c` | Time Off | Master-Detail(Time Off) | The Time Off request this split belongs to. Klient PSA creates and rebuilds the splits itself; only splits under an Approved Time Off count. Deleting the Time Off deletes its splits.<br>⚙ **Set automatically when Klient PSA creates the splits for a Time Off** — [How it works](#calc-create) |
| **Scheduling & Dates** |  |  |  |
| `Krow__Date__c` | Date | Date | The day this part of the time off falls on: one split per scheduled working day that gets hours. Do not edit by hand; the next change to the Time Off rebuilds its splits.<br>⚙ **Calculated from the Time Off dates and the resource’s work schedule** — [How it works](#calc-spread) |
| **Hours & Capacity** |  |  |  |
| `Krow__Hours__c` | Hours | Number(2, 2) | Hours of time off booked on this split’s Date. Once the Time Off is Approved, they show as PTO on timesheets and reduce the resource’s capacity. Default 0.<br>⚙ **Calculated by spreading the Time Off’s Hours over scheduled working days** — [How it works](#calc-spread) |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | Unique 18-character Salesforce ID of the record, set automatically. |
| `IsDeleted` | Deleted | Checkbox | Ticked by Salesforce when the record is in the Recycle Bin. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | Currency of the record in multi-currency orgs. On a detail record like this one, Salesforce takes it from the parent Time Off. Klient PSA does not use it for time-off hours. |
| `CreatedDate` | Created Date | Date/Time | Date and time the split was created. Because splits are rebuilt when the Time Off’s dates, hours or resource change, this shows the last rebuild, not when the time off was first requested. |
| `CreatedById` | Created By ID | Lookup(User) | User who created the split. This is normally the person who saved the Time Off, because the splits are created automatically at that point. |
| `LastModifiedDate` | Last Modified Date | Date/Time | Date and time the split was last changed. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | User who last changed the split. |
| `SystemModstamp` | System Modstamp | Date/Time | Date and time the record was last changed by a user or by an automated system process. Salesforce uses it for data syncs. |
| `LastActivityDate` | Last Activity Date | Date | Date of the latest task or event logged against the split. Activities are switched on for this object, but Klient PSA does not log any here, so this is normally blank. |

# How Calculated Fields Work

Fields with a **⚙** line in the Field Dictionary are filled in by Klient PSA. Two rules apply throughout:

- **Typed values are replaced.** Any change to the Time Off’s Start Date, End Date, Hours or Project Resource deletes its splits and builds them again, so manual edits to a split are lost.
- **Only Approved time off counts.** Splits exist whatever the Time Off’s Approval Status, but timesheet PTO lines, planned-hours spreading, the Planner, capacity and utilization only use splits whose Time Off has Approval Status = Approved.

### 1. When splits are created and rebuilt

Time-Off Splits are the day-by-day breakdown of a Time Off request. You do not create them yourself.

| **Change on the Time Off** | **What happens to its splits** |
| --- | --- |
| Time Off created | Splits created |
| Start Date, End Date, Hours or Project Resource changed | All splits deleted and rebuilt |
| Only Approval Status changed | Splits kept as they are |
| Time Off deleted | All splits deleted |

Creating, changing or deleting a split recalculates the resource’s utilization, unless resource utilization is switched off. The parent Time Off’s Total Absence (Hours) adds up the split Hours, and Total Absence (Days) counts the splits with more than 0 hours.

**Example.** A 16 h Time Off for Mon 3 - Tue 4 is saved while Pending: two splits of 8 h are created, but nothing appears on the timesheet or in capacity yet. When it is Approved, the same two splits start to count; they are not rebuilt. If the End Date is then moved to Wed 5, both splits are deleted and new ones are built.

### 2. How the hours are spread over the days

Klient PSA walks through each day from the Start Date to the End Date and books on each day the smaller of:

- the Time Off hours not yet placed, and
- that day’s scheduled hours, from the Resource Schedule covering the date or else the resource’s Work Schedule, less the Hours Worked of any Holiday Date on that day in the resource’s holiday schedule.

Days with no scheduled hours, such as weekends, get no split. Once the hours run out, the remaining days get no split. If hours are still left at the End Date, they are added to the last split, so that split can go above a normal day. If the resource has no Work Schedule, all the hours go on one split dated on the Start Date. The splits under one Time Off always add up to its Hours.

| **Time Off (Work Schedule 8 h Mon-Fri)** | **Splits created** |
| --- | --- |
| 20 h, Mon - Wed | Mon 8 h, Tue 8 h, Wed 4 h |
| 16 h, Mon 3 - Wed 5 | Mon 3: 8 h, Tue 4: 8 h (no split on Wed 5: the hours have run out) |
| 20 h, Mon - Tue | Mon 8 h, Tue 12 h (the leftover 4 h goes on the last day) |

**Example.** Jane Smith books 20 h of time off from Monday to Wednesday. Her Time Off shows Total Absence (Hours) = **20** and Total Absence (Days) = **3**. Once it is Approved, her timesheet shows 8, 8 and 4 hours of PTO on those days (when Include PTO on Timesheets is ticked in Klient Timesheet Configuration).

---

# Related Articles

[Time Off](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=time-off-object-reference&tab=helparticle)
