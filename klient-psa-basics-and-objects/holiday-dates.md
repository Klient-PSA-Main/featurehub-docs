---
title: "Holiday Dates"
type: "Help Article"
feature: ""
category: ""
published: "2026-09-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXfRKAW"
keywords: "individual holiday, specific holiday, add a holiday, holiday entry, single non-working date, day off entry, holiday date in a schedule"
---

# Holiday Dates

> Holiday Dates are used within Holiday Schedules to specify the individual holidays observed by your organization.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AXfRKAW)*

---

##### Table Of Contents

- [Description](#description)
- [Good to Know](#good-to-know)
- [Data Model](#data-model)
- [Field Dictionary](#fields)
- [Related Articles](#related-articles)

# Holiday Dates

Holiday Dates are the individual holidays that make up a Holiday Schedule, each marking a specific non-working date for the organization.

The API name of this object is `Krow__Holiday_Dates__c`.

---

# Good to Know

- This is a detail record in a master-detail relationship with **Holiday Schedule**; it inherits sharing and ownership from its parent and is deleted with it.
- It is the parent of 1 related child object: Timesheet Detail.
- Once saved, a Holiday Date cannot be moved to a different Holiday Schedule. To move a holiday, delete it and create it again on the other schedule.
- When **Include Holidays on Timesheets** is checked in Klient Timesheet Configuration (checked by default), adding a Holiday Date adds a read-only holiday line, with the Hours Worked on that day, to the timesheet of every active timesheet resource whose Work Schedule uses this Holiday Schedule. Placeholder resources, resources with an inactive user and dates outside the resource’s utilization start and end dates are skipped. Changing the date, hours or schedule replaces those lines on the same timesheet, even an approved one; deleting the Holiday Date removes them.
- Adding, changing or deleting a Holiday Date also starts a background recalculation of the task assignment schedules of the resources on this Holiday Schedule for the affected dates. Add Holiday Dates well in advance: work already planned on a day that later becomes a holiday can leave resources over-allocated.
- To create many Holiday Dates at once, use the **Holiday Schedules & Dates (optional)** step on the Holidays tab of the Klient onboarding wizard: download the CSV template, fill it in for several years ahead and upload it.

---

# Data Model

The following objects are related to this object:

| **Related Object** | **API Name** | **Relationship** |
| --- | --- | --- |
| Holiday Schedule | `Krow__Holiday_Schedule__c` | Parent (master-detail, through the Holiday Schedule field). Holiday Dates appear in the Holiday Dates related list on the Holiday Schedule, newest date first. |
| Timesheet Detail | `Krow__Timesheet_Detail__c` | Child (lookup). The holiday lines Klient PSA adds to timesheets point back to the Holiday Date that created them. |

---

# Field Dictionary

Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description.

| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| --- | --- | --- | --- |
| **Core Information** |  |  |  |
| `Name` | Holiday Name | Text(80) | The name of the holiday, for example "Christmas Day". It is what people see on the holiday line of their timesheet and on the Planner and My Tasks wherever the holiday blocks out time. Required. |
| **Relationships** |  |  |  |
| `Krow__Holiday_Schedule__c` | Holiday Schedule | Master-Detail(Holiday Schedule) | The Holiday Schedule this date belongs to. Required and can’t be changed after saving. The holiday applies to every resource whose Work Schedule uses this Holiday Schedule; deleting the schedule deletes its dates. |
| **Scheduling & Dates** |  |  |  |
| `Krow__Date__c` | Date | Date | The calendar date of the holiday. It decides which day and timesheet week the holiday lands on, which day is taken out of resource capacity in the Planner and task scheduling, and how time off on that day is counted. Adding, changing or deleting a date recalculates holiday timesheet lines and task assignment schedules for the affected resources. Salesforce does not require it, but always fill it in.<br>⚙ **Setting: Drives holiday timesheet lines and capacity for resources on this Holiday Schedule** |
| **Hours & Capacity** |  |  |  |
| `Krow__Hours_Worked__c` | Hours Worked | Number(2, 2) | The hours the holiday takes off its Date. Despite the label, NOT hours worked: usually a full day (for example 8), less for a half-day. These hours go on the holiday timesheet line and are removed from availability in the Planner and task scheduling; time off booked that day only covers the rest of the scheduled day. Maximum 99.99.<br>⚙ **Setting: Hours taken out of capacity on the holiday Date and shown on the holiday timesheet line** |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | ID | The unique 18-character Salesforce ID of this Holiday Date. Salesforce sets it automatically. Timesheet holiday lines use it to link back to the holiday that created them. |
| `IsDeleted` | Deleted | Checkbox | Salesforce ticks this when the record is in the Recycle Bin. When a Holiday Date is deleted, Klient PSA removes its timesheet holiday lines. Restoring it from the Recycle Bin does not put them back. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | Only appears in orgs with multiple currencies enabled. Because the record sits under its Holiday Schedule, it takes the Holiday Schedule’s currency. There are no money fields on this object, so it has no effect. |
| `CreatedDate` | Created Date | Date/Time | The date and time the record was created. Salesforce sets it automatically. |
| `CreatedById` | Created By ID | Lookup(User) | The user who created the record. Salesforce sets it automatically. |
| `LastModifiedDate` | Last Modified Date | Date/Time | The date and time the record was last changed. Salesforce sets it automatically. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | The user who last changed the record. Salesforce sets it automatically. |
| `SystemModstamp` | System Modstamp | Date/Time | The date and time the record was last changed by a user or by an automated process. Salesforce sets it automatically. |

---

# Related Articles

[Holiday Schedule](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=holiday-schedule-object-reference&tab=helparticle)
[Timesheet Detail](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=timesheet-detail-object-reference&tab=helparticle)
