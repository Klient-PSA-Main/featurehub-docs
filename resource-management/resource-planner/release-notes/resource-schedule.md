---
title: "Resource Schedule"
type: "Release Notes"
feature: "Resource Planner"
category: "Resource Management"
published: "2026-09-29"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000Fhr3KAC"
keywords: "override work schedule for specific dates, dated hours per day, blank day means zero hours, non overlapping schedule ranges, record a temporary working pattern, range does not have to start monday, four day week fridays off, s-0000 auto number name, capacity resolved per day, start and end date inclusive, week start date is not a week boundary"
---

# Resource Schedule

> Resource Schedules are dated overrides on a Project Resource that replace the resource's Work Schedule for a specific date range, defining the hours worked on each day.

*Release Notes · [Resource Planner](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000Fhr3KAC)*

---

##### Table Of Contents

- [Description](#description)
- [Good to Know](#good-to-know)
- [Data Model](#data-model)
- [Field Dictionary](#fields)
- [How Calculated Fields Work](#calc)
- [Validation](#validation)
- [Buttons & Components](#buttons-components)
- [Related Articles](#related-articles)

# Resource Schedule

A Resource Schedule defines the hours a Project Resource works on each day of the week over a specific date range. For every calendar date between its Start Date and End Date — both inclusive — it **replaces** the resource's Work Schedule. On dates not covered by any Resource Schedule, the Work Schedule applies.

This is how a temporary change in working pattern is recorded — a four-day week for a quarter, reduced hours for a season, a phased return from leave — without editing the Work Schedule, which carries no dates and would therefore apply to every date it is read for.

A resource normally has one Work Schedule (if more than one exists, Klient uses the most recently created one), and may have any number of Resource Schedules, provided their date ranges do not overlap. Capacity, availability, utilization, assignment scheduling, timesheets and time off all resolve the effective hours one calendar date at a time.

The API name of this object is `Krow__Resource_Schedule__c`.

---

# Good to Know

- The record `Name` is system-generated (auto-number), in the form `S-0000`.
- **Start Date and End Date are required**, and both dates are inclusive. Any calendar dates are valid — a range does not have to begin on a Monday, end on a Sunday, or span a whole number of weeks. Despite their API names (`Krow__Week_Start_Date__c` and `Krow__Week_End_Date__c`), these are not week boundaries.
- **Inside its range, a Resource Schedule governs each day completely.** A day left blank is a non-working day — zero hours. The Work Schedule is not consulted to fill it in. This is how a four-day week is recorded: leave Friday blank.
- **Date ranges must not overlap** for the same Project Resource. Boundary days count, so two schedules cannot share a start or end date. Back-to-back ranges (one ending 13 September, the next starting 14 September) are valid.
- **`Krow__Total_Hours__c` describes one week, not the range.** It sums the seven day fields, so a two-week schedule of 8 hours Monday to Thursday reads 32 although the range carries 64 hours. It is deliberately excluded from the page layout and the related list. Never derive range capacity by multiplying it by a week count — capacity is always resolved day by day.
- The day fields are `Number(4, 2)`, so a single day holds at most 99.99 hours.
- The relationship to Project Resource is **master-detail and not reparentable**: a Resource Schedule cannot be moved to a different resource, it inherits its sharing from the parent Project Resource, and it is deleted automatically when the parent is deleted.
- Master-detail children have no owner, so this object has no `OwnerId` field.
- In multi-currency orgs a `CurrencyIsoCode` field is present on the record. It has no effect on capacity or scheduling.
- **Records can also be created and edited outside the Project Resource page.** When the Klient Timesheet Configuration setting **Enable Schedule On Timesheet** is switched on, the **My Schedule** section of My Timesheets writes to this object. A day edited there updates the Resource Schedule covering that date *in place*, without changing its date range — so on a schedule spanning more than one week, the change applies to every week that record covers. For days of the timesheet week that no Resource Schedule covers yet, saving My Schedule creates a new Resource Schedule covering only those days.
- **Changes are never recalculated automatically.** Creating, editing or deleting a Resource Schedule updates capacity and availability immediately, but does not rebuild Project Assignment Schedules or Task Assignment Schedules already generated. Use **Recalculate Resource Schedule (Project & Task Assignment Schedules)** on the Utilities page for that.
- **Target Utilization and Holiday Schedule are not on this object.** Both remain Work Schedule fields. The Work Schedule's Target Utilization percentage is applied to whatever hours govern each day, including Resource Schedule hours.
- **Access matters.** Users need read access to the Resource Schedule fields (granted by the Klient permission sets) to see Resource Schedule hours on screens such as the planners and timesheets; without it those screens quietly fall back to the Work Schedule. Saving a Resource Schedule also requires read access to its Start Date and End Date, otherwise the save is refused. Utilization calculations always take Resource Schedules into account, whatever the running user's access.
- **Not available for reports or global search.** The object ships with reporting and search switched off, and no report type is included for it.

---

# Data Model

This object has no child objects. It is a master-detail child of Project Resource.

| **Related Object** | **API Name** | **Relationship** | **Description** |
| --- | --- | --- | --- |
| **Parent** |  |  |  |
| Project Resource | `Krow__Project_Resources__c` | Master-Detail (not reparentable) | The resource whose working hours this schedule overrides. Exposed on the Project Resource record as the **Resource Schedules** related list. |
| **Related, but not linked by a field** |  |  |  |
| Work Schedule | `Krow__Work_Schedule__c` | None — resolved at runtime | The resource's standard week, used for every date no Resource Schedule covers. There is no lookup between the two objects; both belong to the same Project Resource, and Klient resolves which one governs each calendar date. If a resource has more than one Work Schedule, the most recently created one is used. |

---

# Field Dictionary

Fields that Klient PSA fills in or calculates, formula fields and settings that change how the record behaves carry a **⚙** line at the end of their description; follow its link to [How Calculated Fields Work](#calc) for the full explanation and worked examples.

| **Field API Name** | **Field Label** | **Data Type** | **Description** |
| --- | --- | --- | --- |
| **Core Information** |  |  |  |
| `Name` | Resource Schedule Name | Auto Number | Record name generated automatically when the schedule is saved, in the form S-0000 (for example S-0042). It cannot be edited. |
| `Krow__Week_Start_Date__c` | Start Date | Date (required) | First date this schedule applies to (inclusive). It can be any day of the week, not only a week start. From this date to the End Date, the resource’s capacity comes from this schedule’s day hours instead of their Work Schedule. Start Date cannot be after End Date, and the date range cannot overlap another Resource Schedule for the same resource.<br>⚙ **Setting: Sets when this schedule replaces the resource’s Work Schedule** — [How it works](#calc-range) |
| `Krow__Week_End_Date__c` | End Date | Date (required) | Last date this schedule applies to (inclusive). Must be on or after the Start Date. The range cannot overlap another Resource Schedule for the same resource, and a shared day counts as an overlap, so the next schedule must start the day after this one ends. After this date the resource’s Work Schedule applies again.<br>⚙ **Setting: Sets when this schedule stops replacing the resource’s Work Schedule** — [How it works](#calc-range) |
| **Daily Hours** |  |  |  |
| `Krow__Mon__c` | Mon | Number(4, 2) | Hours the resource works on Mondays between the Start Date and End Date. Blank or 0 means a non-working day. The Work Schedule is not used for that day, even if it has hours. At least one day on the schedule must have hours greater than 0, or the record cannot be saved.<br>⚙ **Setting: Replaces the Work Schedule’s Mon hours inside the date range** — [How it works](#calc-days) |
| `Krow__Tue__c` | Tue | Number(4, 2) | Hours the resource works on Tuesdays between the Start Date and End Date. Blank or 0 means a non-working day. The Work Schedule is not used for that day, even if it has hours. At least one day on the schedule must have hours greater than 0, or the record cannot be saved.<br>⚙ **Setting: Replaces the Work Schedule’s Tue hours inside the date range** — [How it works](#calc-days) |
| `Krow__Wed__c` | Wed | Number(4, 2) | Hours the resource works on Wednesdays between the Start Date and End Date. Blank or 0 means a non-working day. The Work Schedule is not used for that day, even if it has hours. At least one day on the schedule must have hours greater than 0, or the record cannot be saved.<br>⚙ **Setting: Replaces the Work Schedule’s Wed hours inside the date range** — [How it works](#calc-days) |
| `Krow__Thu__c` | Thu | Number(4, 2) | Hours the resource works on Thursdays between the Start Date and End Date. Blank or 0 means a non-working day. The Work Schedule is not used for that day, even if it has hours. At least one day on the schedule must have hours greater than 0, or the record cannot be saved.<br>⚙ **Setting: Replaces the Work Schedule’s Thu hours inside the date range** — [How it works](#calc-days) |
| `Krow__Fri__c` | Fri | Number(4, 2) | Hours the resource works on Fridays between the Start Date and End Date. Blank or 0 means a non-working day. The Work Schedule is not used for that day, even if it has hours. At least one day on the schedule must have hours greater than 0, or the record cannot be saved.<br>⚙ **Setting: Replaces the Work Schedule’s Fri hours inside the date range** — [How it works](#calc-days) |
| `Krow__Sat__c` | Sat | Number(4, 2) | Hours the resource works on Saturdays between the Start Date and End Date. Blank or 0 means a non-working day. The Work Schedule is not used for that day, even if it has hours. At least one day on the schedule must have hours greater than 0, or the record cannot be saved.<br>⚙ **Setting: Replaces the Work Schedule’s Sat hours inside the date range** — [How it works](#calc-days) |
| `Krow__Sun__c` | Sun | Number(4, 2) | Hours the resource works on Sundays between the Start Date and End Date. Blank or 0 means a non-working day. The Work Schedule is not used for that day, even if it has hours. At least one day on the schedule must have hours greater than 0, or the record cannot be saved.<br>⚙ **Setting: Replaces the Work Schedule’s Sun hours inside the date range** — [How it works](#calc-days) |
| **Hours & Capacity** |  |  |  |
| `Krow__Total_Hours__c` | Total Hours | Formula (Number) | Hours in one full week of this schedule; blank days count as 0. Not used in Klient PSA calculations, so it is not the total for the date range.<br>⚙ **Formula: Mon + Tue + Wed + Thu + Fri + Sat + Sun** |
| **Assignment & Resource** |  |  |  |
| `Krow__Project_Resource__c` | Project Resource | Master-Detail(Project Resource) | The resource whose Work Schedule this schedule replaces for the date range. Required, and cannot be changed after the record is created. Access to the schedule follows access to the resource, and deleting the resource deletes its Resource Schedules. |
| **Standard System Fields** |  |  |  |
| `Id` | Record ID | Text | Unique 18-character Salesforce identifier of the record, assigned automatically. |
| `IsDeleted` | Deleted | Checkbox | Salesforce sets this when the record is in the Recycle Bin. |
| `CurrencyIsoCode` | Currency ISO Code | Picklist | Present in multi-currency orgs only. Has no effect on capacity or scheduling. |
| `CreatedDate` | Created Date | Date/Time | Date and time the record was created. Set automatically. |
| `CreatedById` | Created By ID | Lookup(User) | User who created the record. Set automatically. |
| `LastModifiedDate` | Last Modified Date | Date/Time | Date and time the record was last changed by a user. Set automatically. |
| `LastModifiedById` | Last Modified By ID | Lookup(User) | User who last changed the record. Set automatically. |
| `SystemModstamp` | System Modstamp | Date/Time | Date and time the record was last changed by a user or by an automated system process. Set automatically. |

# How Calculated Fields Work

A Resource Schedule does not calculate values of its own; its **⚙** fields decide which hours Klient PSA uses for the resource on each calendar date. Capacity and availability in the Resource Planner and Compare Resources, how planned hours are spread across days, utilization capacity, the My Tasks utilization view and missing-timesheet reminders all read the result one date at a time.

### 1. Which schedule governs a date

- For every date from **Start Date** to **End Date**, both included, the Resource Schedule's day hours replace the Work Schedule. Outside every Resource Schedule range, the Work Schedule applies as before.
- A resource's Resource Schedules cannot overlap, and a shared first or last day counts as an overlap, so the next schedule starts the day after the previous one ends.
- The target utilization percentage still comes from the Work Schedule.

| **Week** | **Mon** | **Tue** | **Wed** | **Thu** | **Fri** | **Hours** |
| --- | --- | --- | --- | --- | --- | --- |
| 5 Oct (all from the Resource Schedule) | 8 | 8 | 8 | 8 | 0 | 32 |
| 12 Oct (Mon–Wed Resource Schedule, Thu–Fri Work Schedule) | 8 | 8 | 8 | 8 | 8 | 40 |

**Example.** Work Schedule: Mon–Fri 8 hours (40 per week). Resource Schedule: Start Date Mon 5 Oct, End Date Wed 14 Oct, Mon–Thu 8, Fri, Sat and Sun blank. Week of 5 Oct: 4 × 8 = **32** hours; Friday is 0 because it is blank on the Resource Schedule. Week of 12 Oct: Mon–Wed from the Resource Schedule = 24, Thu–Fri from the Work Schedule = 16, total **40**. The range itself (5–14 Oct) carries 32 + 24 = **56** hours.

### 2. Day hours and Total Hours

- Inside the range, each day field is the whole answer for that weekday. Blank or 0 means a non-working day; the Work Schedule is not used to fill it in, even if it has hours that day.
- At least one day (Mon to Sun) must have hours greater than 0, or the record cannot be saved.
- **Total Hours** adds up the seven day fields for one week. Klient PSA does not use it; capacity is always worked out day by day.

**Example.** Mon–Thu 8, Fri 4, Sat and Sun blank: Total Hours = 8 + 8 + 8 + 8 + 4 = **36**. For Mon 5 Oct to Wed 14 Oct the scheduled hours are 36 (first week) + 24 (Mon–Wed of the second week) = **60**, not 36 × 2 = 72.

### 3. Existing assignment schedules are not recalculated

Creating, editing or deleting a Resource Schedule changes capacity and availability straight away, but does not rebuild Project Assignment Schedules or Task Assignment Schedules that already exist. To apply the change to them, run **Recalculate Resource Schedule (Project & Task Assignment Schedules)** on the Klient PSA Utilities page for the resource and date range. It rebuilds the resource's Project Assignment Schedules and redistributes the Task Assignment Schedules that follow the work schedule.

**Example.** A resource on Mon–Fri 8 hours already has assignment schedules for October spread over five days, 40 hours a week. You add the Resource Schedule from topic 1 (Mon–Thu 8 from 5 Oct). Capacity for the week of 5 Oct shows **32** hours at once, but the existing assignment schedules still spread work over five days until you run the recalculation for that resource and 5–14 Oct.

---

# Validation

Three rules are enforced whenever a Resource Schedule is created or edited:

| **Rule** | **Message** |
| --- | --- |
| Date ranges must not overlap another Resource Schedule for the same Project Resource. Boundary days are inclusive, so two schedules cannot share a start or end date. | This resource schedule's date range overlaps another schedule for the same resource. Resource schedule date ranges must not overlap. |
| Start Date must be on or before End Date. | Resource schedule Start Date cannot be after its End Date. |
| At least one day (Mon–Sun) must have hours greater than zero. | A resource schedule must have hours on at least one day (Mon-Sun). |

Separately, **Start Date** and **End Date** are required fields on the object. On the record page the form will not submit until both are filled; through the API or Data Loader the save fails with `REQUIRED_FIELD_MISSING`.

**These are not Validation Rules.** They are enforced by packaged Apex on the Resource Schedule object, so **Object Manager → Resource Schedule → Validation Rules is empty** — that is expected, and the rules are still active. They cannot be deactivated or bypassed, and they apply wherever a record is saved: the record page, the API, Data Loader, and the **My Schedule** section of My Timesheets alike.

**Nothing is enforced on delete.** A Resource Schedule can always be deleted; those dates then revert to the Work Schedule immediately.

---

# Buttons & Components

Resource Schedule has no custom buttons, quick actions or custom Lightning record page; records use the standard New, Edit, Clone and Delete actions. They are normally created and managed from the **Resource Schedules** related list on the Project Resource record, which shows the name, Start Date, End Date and the seven day fields, newest first.

### Existing Resource Schedule for this period

When you create a new assignment schedule (**Create New Schedule**) or edit a task assignment schedule, a read-only panel titled **Existing Resource Schedule for this period** lists any Resource Schedules that cover the selected dates, with the hours for each day, so you can see which working pattern will apply. The panel is hidden when no Resource Schedule covers the period, and nothing can be edited from it.

### Recalculate Resource Schedule (Project & Task Assignment Schedules)

On the Utilities page, choose a Resource, a Start date and an End date and click **Run now**. Klient rebuilds the Project Assignment Schedules and redistributes the schedule-driven Task Assignment Schedules for that resource over that period, applying any Resource Schedules. Run it after creating, editing or deleting a Resource Schedule, since those changes are never recalculated automatically.

---

# Related Articles

[Project Resource](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=project-resource-object-reference&tab=helparticle)
[Work Schedule](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=work-schedule-object-reference&tab=helparticle)
[Holiday Schedule](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=holiday-schedule-object-reference&tab=helparticle)
[Time Off](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=time-off-object-reference&tab=helparticle)
