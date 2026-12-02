---
title: "Work Schedule"
type: "Help Article"
feature: ""
category: ""
published: "2026-11-13"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AWpqKAG"
keywords: "resource weekly hours, planned hours per day, standard working week, set daily availability, hours monday to sunday for a resource, work schedule fields, target utilization percent, holiday schedule lookup, capacity per resource, default working pattern, work schedule not created, work schedule created by default, default work schedule, second work schedule, contractors different hours"
---

# Work Schedule

> Work Schedules are associated to Project Resources to define their weekly availability (planned hours per day).

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AWpqKAG)*

---

##### Table Of Contents

- [Description](#description)
- [Good to Know](#good-to-know)
- [Data Model](#data-model)
- [Buttons & Components](#buttons-components)
- [Field Dictionary](#fields)
- [Related Articles](#related-articles)

# Work Schedule

Work Schedules are associated to Project Resources to define their planned weekly availability — the hours a resource is expected to work each day.

The API name of this object is `Krow__Work_Schedule__c`.

---

# Good to Know

- The record Name (**Work Schedule Name**) is an auto-number in the format WS-0000, for example WS-0001.
- **One work schedule per resource.** When a Project Resource is first saved with its Organization filled in, Klient PSA creates its Work Schedule automatically, copying the Organization’s daily hours and Default Holiday Schedule. If Organization is blank at that point, no Work Schedule is created, and filling Organization in later does not create one: add it from the **Work Schedules** related list on the Project Resource. A resource has a single Work Schedule; there is no second schedule to choose between. If extra Work Schedules exist by mistake, Klient PSA uses the most recently created one, so keep only one. To change a resource’s hours for a period only, use a Resource Schedule.
- **Total Hours** adds up Mon to Sun; a blank day counts as 0 hours. **Example:** Mon to Thu 8, Fri 6, Sat and Sun blank gives 8+8+8+8+6+0+0 = **38**.
- **Target Utilization %** defaults to 100% on new records; blank or 0 is treated as 100%. A Resource Schedule changes a resource’s hours for its dates, never the target. **Example:** Mon to Fri 8 h (40 h a week) with Target Utilization % 80: with **Apply Target Utilization %** on, the Resource Planner shows 32 h weekly capacity; with 30 h already scheduled, 2 h remain available (10 h with the toggle off).
- **Holidays reduce planned hours.** When a Work Schedule linked to a Project Resource gets a Holiday Schedule, or its Holiday Schedule is changed, Klient PSA sets the holiday dates on that resource’s Project Assignment schedules to the Hours Worked of each Holiday Date and re-totals Project Hours on the affected Project Assignments. This runs in the background shortly after saving. **Example:** the Holiday Schedule has 25 Dec with Hours Worked 0 and the resource has 8 h planned on an assignment that day; selecting the Holiday Schedule sets 25 Dec to 0 h and the assignment’s Project Hours drop by 8.
- **Holidays on timesheets.** If **Include Holidays on Timesheets** is ticked in the Klient Timesheet Configuration settings, adding or changing the Holiday Schedule adds holiday lines (using each date’s Hours Worked) to the resource’s timesheets for dates between the resource’s start and end dates, for active timesheet users only. Lines from the previous Holiday Schedule are removed, except on Submitted or Approved timesheets for past and current weeks.
- **Changing the daily hours or the Holiday Schedule re-plans tasks.** Klient PSA recalculates, in the background, the resource’s task assignment schedules on open tasks that use the **% Actual Workday** scheduling mode, so planned hours reflect the new availability.
- Work Schedules can be entered in bulk from the Klient PSA onboarding wizard’s **Work Schedules** step, which lists each Project Resource with Mon to Sun hours, Total Hours, Target Utilization and Default Holiday Schedule.

---

# Data Model

Parent objects:

| **Object** | **Relationship** | **Notes** |
| --- | --- | --- |
| Project Resource (`Krow__Project_Resources__c`) | Lookup through the Project Resource field | Shown on the Project Resource as the Work Schedules related list. If the Project Resource is deleted, the field is cleared. |
| Holiday Schedule (`Krow__Holiday_Schedule__c`) | Lookup through the Holiday Schedule field | Shown on the Holiday Schedule as the Work Schedules related list. If the Holiday Schedule is deleted, the field is cleared. |

This object has no child objects.

---

# Buttons & Components

**Work Schedule Record Page**
The record page shows a highlights panel and a Details tab with the Information section (Work Schedule Name, Project Resource, Mon to Sun, Total Hours, Owner, Holiday Schedule, Target Utilization %) and System Information, plus a Field History related list, because changes to Work Schedules are tracked. The only button is the standard Edit.

**Advisory Bar**
The record page includes the Klient Advisory Bar, a panel that opens on its Help Articles tab and links to the Work Schedule help article, so users can get help without leaving the record.

---

# Field Dictionary

Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description.

| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| --- | --- | --- | --- |
| **Core Information** |  |  |  |
| `Name` | Work Schedule Name | Auto Number | Record number assigned automatically when the work schedule is saved, in the format WS-0000 (for example WS-0001). It cannot be edited. |
| `Krow__Fri__c` | Fri | Number(2, 2) | Hours the resource normally works on Friday (max 99.99; 0 = non-working day). Used as that day’s capacity in the Resource Planner, task scheduling, utilization and missing-timesheet reminders. A Resource Schedule for a date overrides it. |
| `Krow__Mon__c` | Mon | Number(2, 2) | Hours the resource normally works on Monday (max 99.99; 0 = non-working day). Used as that day’s capacity in the Resource Planner, task scheduling, utilization and missing-timesheet reminders. A Resource Schedule for a date overrides it. |
| `Krow__Sat__c` | Sat | Number(2, 2) | Hours the resource normally works on Saturday (max 99.99; 0 = non-working day). Used as that day’s capacity in the Resource Planner, task scheduling, utilization and missing-timesheet reminders. A Resource Schedule for a date overrides it. |
| `Krow__Sun__c` | Sun | Number(2, 2) | Hours the resource normally works on Sunday (max 99.99; 0 = non-working day). Used as that day’s capacity in the Resource Planner, task scheduling, utilization and missing-timesheet reminders. A Resource Schedule for a date overrides it. |
| `Krow__Thu__c` | Thu | Number(2, 2) | Hours the resource normally works on Thursday (max 99.99; 0 = non-working day). Used as that day’s capacity in the Resource Planner, task scheduling, utilization and missing-timesheet reminders. A Resource Schedule for a date overrides it. |
| `Krow__Tue__c` | Tue | Number(2, 2) | Hours the resource normally works on Tuesday (max 99.99; 0 = non-working day). Used as that day’s capacity in the Resource Planner, task scheduling, utilization and missing-timesheet reminders. A Resource Schedule for a date overrides it. |
| `Krow__Wed__c` | Wed | Number(2, 2) | Hours the resource normally works on Wednesday (max 99.99; 0 = non-working day). Used as that day’s capacity in the Resource Planner, task scheduling, utilization and missing-timesheet reminders. A Resource Schedule for a date overrides it. |
| **Assignment & Resource** |  |  |  |
| `Krow__Project_Resource__c` | Project Resource | Lookup(Project Resource) | The resource this work schedule belongs to. Created automatically when a new resource is first saved with an Organization (not when the Organization is added later). Keep one work schedule per resource: if there are several, Klient PSA uses the most recently created one. With no resource it has no effect. |
| **Relationships** |  |  |  |
| `Krow__Holiday_Schedule__c` | Holiday Schedule | Lookup(Holiday Schedule) | Holiday calendar for this resource; its dates reduce capacity. Pre-filled from the Organization’s Default Holiday Schedule. Setting or changing it (Project Resource must be filled):<br>- sets holiday days on the resource’s assignment schedules to the date’s Hours Worked<br>- re-spreads open % Actual Workday tasks<br>- with Include Holidays on Timesheets on, adds holiday timesheet lines and removes the old schedule’s (Submitted/Approved kept)<br>⚙ **Setting: Drives holiday hours on assignment schedules and timesheets** |
| **Hours & Capacity** |  |  |  |
| `Krow__Total_Hours__c` | Total Hours | Formula (Number) | Weekly hours. Also the expected hours for missing-timesheet reminders when there is no Resource Schedule and Total Weekly Expected Hours is blank.<br>⚙ **Formula: Mon + Tue + Wed + Thu + Fri + Sat + Sun (blank days count as 0)** |
| `Krow__Target_Utilization__c` | Target Utilization % | Percent(3, 0) | Share of scheduled hours the resource is expected to spend on project work. Defaults to 100%; blank or 0 counts as 100%.<br>- Copied onto the resource’s utilization records as their target.<br>- In the Resource Planner, with Apply Target Utilization % on, capacity = schedule hours × this %.<br>- My Tasks utilization and timesheet analytics measure logged hours against schedule hours × this %.<br>A Resource Schedule changes the hours, never the target.<br>⚙ **Setting: Reduces capacity when Apply Target Utilization % is on; blank or 0 = 100%** |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | Unique 18-character Salesforce identifier of the work schedule. Set by Salesforce and cannot be changed. |
| `OwnerId` | Owner ID | Lookup(User,Group) | The user or queue that owns the record; defaults to the creator. Work schedules are readable by all users (org-wide sharing is Read), so ownership mainly controls who can edit. |
| `IsDeleted` | Deleted | Checkbox | Ticked by Salesforce when the record is in the Recycle Bin. Not shown on page layouts. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | Record currency in multi-currency orgs. Work schedules hold hours, not amounts, so this has no effect in Klient PSA. |
| `CreatedDate` | Created Date | Date/Time | Date and time the record was created. Where a resource has more than one work schedule, Klient PSA uses the most recently created one. |
| `CreatedById` | Created By ID | Lookup(User) | User who created the record. |
| `LastModifiedDate` | Last Modified Date | Date/Time | Date and time the record was last changed by a user or automation. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | User who last changed the record. |
| `SystemModstamp` | System Modstamp | Date/Time | Date and time of the last change by a user or a Salesforce system process. Used by integrations and sync tools. |
| `LastActivityDate` | Last Activity Date | Date | Latest due date of a task or end date of an event logged against this record. Not used by Klient PSA. |
| `LastViewedDate` | Last Viewed Date | Date/Time | When the current user last opened this record. Blank if they only saw it in a list. |
| `LastReferencedDate` | Last Referenced Date | Date/Time | When the current user last opened this record or a record related to it. |

---

# Related Articles

[Project Resource](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-resource-object-reference&tab=helparticle)
[Holiday Schedule](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=holiday-schedule-object-reference&tab=helparticle)
