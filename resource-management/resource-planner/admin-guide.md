---
title: "Resource Planner - Admin Guide"
type: "Admin Guide"
feature: "Resource Planner"
category: "Resource Management"
published: "2026-10-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008xvlKAA"
keywords: "resource planner admin guide, permission sets, klient configuration, user configuration, colour mapping, color coding, field sets, tooltips, read only mode, date reside, holiday schedules, troubleshooting, tooltip field order, field set order, empty field not shown"
---

# Resource Planner - Admin Guide

> Setup, configuration, and troubleshooting guide for Salesforce administrators. Covers permission sets, Klient Configuration settings, user configuration, status color mapping, field set tooltips, and common issues.

*Admin Guide · [Resource Planner](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008xvlKAA)*

---

Admin Guide

# Resource Planner

Setup, configuration, and troubleshooting guide for Salesforce administrators.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Troubleshooting](#troubleshooting)

---

## 1. Setup Steps

Step 1: Assign Permission Sets▼

**Why:** Grants users access to the Resource Planner tab, Visualforce pages, and Apex classes.

All OOTB Klient Permission Set Groups include Resource Planner access: **Klient Admin** and **Klient User**.

#### Read-Only Mode

Check **Enable Read Only Mode Resource Planner** in Klient User Configuration, or assign the **Klient User Read Only** permission set.

#### Post-Upgrade Note

After upgrading, verify Read access on: `Krow__Project_Resources__c.Krow__Placeholder__c` and `Krow__Time_Off__c.Krow__Project_Resource__c`.

![Screenshot of the Setup Permission Set Groups page showing the Klient User permission set group with assigned users](https://klient.com/wp-content/uploads/2026/07/resource-planner-a1-permission-set-group-klient-user.png)

Step 2: Configure Klient Configuration Settings (Org-Wide)▼

**Why:** Controls org-wide Resource Planner behavior.

#### Data Loading

- **Resource Planner Data Load Batch Size** — Default: 50
- **Display Decimals On Planner** — Show decimal values

#### Date Filtering

- **Enable Project Assignment Dates Reside** — Filters Project Assignments outside the visible timeline
- **Enable Task Scheduled Dates Reside** — Filters Task Assignment Schedules outside the visible timeline

*These are the most common cause of "missing assignments" on the planner.*

#### Export

- **Allow Export** — Enable Export button

#### Color Thresholds

- **Planner Availability Above Range Color** — Default: #e98c8c (red)
- **Planner Schedule Above Range Color** — Default: #e98c8c (red)
- **Planner Schedule Below Range Color** — Default: #ffedb3 (yellow)
- **Planner Availability Equal Range Color** — Default: #9ad59d (green)
- **Planner Schedule Equal Range Color** — Default: #9ad59d (green)

![Screenshot of the Klient Configuration custom settings edit page showing fields for batch size, date reside, export, and color hex values](https://klient.com/wp-content/uploads/2026/07/resource-planner-a2-klient-configuration-settings.png)

Step 3: Configure User Settings (Per-User)▼

**Why:** Controls individual user preferences.

#### View Defaults

- **Default Planners to User** — Show only logged-in user

#### Display Options

- Show Archived Projects, Display Billable Tasks Only, Planner Column Width (default 390px)

#### View Restrictions

- Disable individual views (Planned, Scheduled, Utilization, Availability)

Step 4: Configure Status Color Mapping▼

**Why:** Customizes visual color coding for statuses on the grid.

Open **App Launcher → Color Mapping**. Configure colors for Project Status, Task Status, Task Priority, Project Assignment Status, Task Assignment Status, Planner Summary Row, Planner Availability View, Planner Actual Hours, Timesheet Daily Total Cells, and Timesheet Utilization. Additionally, configure Invoice Payment Schedule due days and Resource Utilization field status mappings (Pipeline and Soft Booked hours).

![Screenshot of the Colour Mapping page displaying color configuration sections for Project Status, PA Status, TAS Status, and Summary Row](https://klient.com/wp-content/uploads/2026/07/resource-planner-a3-colour-mapping-status-colors.png)

Step 5: Configure Field Sets for Tooltips▼

**Why:** Controls which fields display on hover over assignment blocks.

- **Resource Planner PA Tooltip Fields** — on Project Assignment
- **Resource Planner TA Tooltip Fields** — on Task Assignment

Keep tooltip field sets concise (5-8 fields). Include role, hours, dates, and status.

Fields with no value are not shown in the tooltip. To always show a number, for example a task's estimated hours, add a formula field on the assignment that returns the value, and set its blank field handling to **Treat blank fields as zeroes**.

**Known issue:** fields from a related record (shown as **Klient Task > …** or **Project > …** in the field set) currently appear after the assignment's own fields, whatever their position in the field set. To place one exactly, use a formula field on the assignment that returns the related value. A formula field keeps the position you give it.

Step 6: Enable Partial-Day Time Off▼

**Why:** Lets a Time Off request cover part of a day and appear at its actual hours on the hourly planner instead of blocking the whole day.

#### Fields

- **Start Time** (`Krow__Time_Off__c.Krow__Start_Time__c`) — optional Time field
- **End Time** (`Krow__Time_Off__c.Krow__End_Time__c`) — optional Time field

Both fields are on the packaged **Time Off Layout**. If your org uses a custom Time Off page layout, add the two fields to it so users can enter them.

#### Validation

The **Partial Day Time Range Valid** validation rule on Time Off requires Start Time and End Time to be either both set or both blank, with End Time later than Start Time. Leaving both blank keeps the Time Off as a full day.

#### Field-Level Security

Read and edit access is granted in the packaged permission sets (Klient Admin, Klient User, Klient Mini Permission, and the Klient PS1–PS4 Admin, User, User No Currency, and Read-Only sets). If your org uses custom permission sets for Time Off, grant access to both fields there as well — without it the Resource Planner cannot read Time Off for those resources, and time off stops appearing on the grid.

Step 7: Set Up Resource Schedules (Date-Ranged Overrides)▼

**Why:** Lets a resource work different hours for a defined period — a four-day week for a quarter, reduced hours for a season — without changing their standard Work Schedule. Inside the range the Resource Schedule replaces the Work Schedule; outside it, the Work Schedule governs.

Resource Schedules live on the **Resource Schedules** related list of the Project Resource record:

![Resource Schedules related list on a Project Resource showing three date-ranged schedules with Start Date, End Date and daily hours, and the New button](https://klient.com/wp-content/uploads/2026/08/resource-planner-rs1-project-resource-related-list.png)

#### Fields

- **Start Date** (`Resource_Schedule__c.Week_Start_Date__c`) — **now required**, relabeled from "Week Start Date". Any calendar date is valid; the range need not align to week boundaries.
- **End Date** (`Resource_Schedule__c.Week_End_Date__c`) — **now required**, relabeled from "Week End Date".
- **Mon** through **Sun** — hours for each day of the week.
- **Total Hours** (`Resource_Schedule__c.Total_Hours__c`) — new formula field, the sum of the seven day fields. **Deliberately not on the page layout.** Because it sums one week of day values it describes a single week, not the schedule's date range: a two-week schedule of 8 hours Monday to Thursday reads 32 although the range carries 64 hours. Leave it off the layout so it is not misread as a schedule total, and never derive range capacity by multiplying it by a week count — capacity is resolved day by day. It stays available for reports and formulas where a single week is guaranteed.

![New Resource Schedule modal with required Project Resource, Start Date and End Date fields and Monday to Sunday hour fields](https://klient.com/wp-content/uploads/2026/08/resource-planner-rs2-new-resource-schedule-form.png)

A **Resource Schedules** related list is on the packaged **Project Resource** layout. If your org uses a custom Project Resource layout, add the related list so Resource Managers can create and review schedules.

#### Validation

These three rules are enforced by packaged Apex on the Resource Schedule object, **not by Validation Rules**. Object Manager → Resource Schedule → Validation Rules is empty, and that is expected — the rules are still active, cannot be deactivated or bypassed, and apply wherever a record is saved: the record page, the API, Data Loader, and the My Schedule section of My Timesheets. Nothing is enforced on delete.

- Start Date cannot be after End Date.
- At least one day (Mon–Sun) must have hours greater than zero — an all-zero schedule is rejected.
- A date range must not overlap another Resource Schedule for the same resource. Boundary days are inclusive, so two schedules cannot share a start or end date.

![Error shown when a Resource Schedule date range overlaps another schedule for the same resource](https://klient.com/wp-content/uploads/2026/08/resource-planner-rs8-overlap-validation-error.png)

#### Recalculation — Manual Only

Creating, editing, or deleting a Resource Schedule does **not** recalculate existing schedules, and changing a Work Schedule does not regenerate Resource Schedules. To bring already-generated schedules in line with a Resource Schedule change, open the **Utilities** page and run **Recalculate Resource Schedule (Project & Task Assignment Schedules)**: select the resource, enter a start and end date, then click **Run now**. This re-seeds Project Assignment Schedules and redistributes schedule-driven Task Assignment Schedules for that resource and range. It runs asynchronously, one assignment per execution, so it is safe on resources with many assignments.

![Utilities page showing the Recalculate Resource Schedule job with resource lookup, start date, end date and Run now button](https://klient.com/wp-content/uploads/2026/08/resource-planner-rs7-recalculate-resource-schedule.png)

**Resource Utilization is not in this utility’s scope.** Utilization records stay accurate through the existing Resource Utilization batch, whose capacity denominator now reads Resource Schedules.

#### Existing Resource Schedule panel

When a scheduler creates a schedule from the Resource Planner, the **New Schedule** modal shows a read-only **Existing Resource Schedule for this period** panel listing every Resource Schedule that overlaps the chosen dates, with its date range and Monday to Sunday hours. It appears on both the **Standard Scheduling** and **Time Based Scheduling** tabs, refreshes when the resource or dates change, and is hidden entirely when nothing overlaps. It is display-only and never writes. A user who lacks field-level read access to Resource Schedule simply sees no panel — so if schedulers report the panel missing, check field-level security before assuming no schedule exists.

![Standard Scheduling tab of the New Schedule modal showing the read-only Existing Resource Schedule for this period panel](https://klient.com/wp-content/uploads/2026/08/resource-planner-rs4-existing-rs-panel-standard.png)

#### Field-Level Security

Read and edit access to the Resource Schedule fields is granted in the packaged permission sets (Krow Admin, Krow User, Klient Mini Permission, and the Klient PS1–PS4 Admin, User, User No Currency, and Read-Only sets). Two behaviors depend on this access: a user without it simply falls back to the Work Schedule when the planner reads capacity, but **saving** a Resource Schedule fails outright without field access. Grant access in any custom permission sets you use.

#### Scope Notes

- Task Assignment distribution honours Resource Schedules in all scheduling modes except **Manual**.
- **Distribute Evenly** now honours Resource Schedules when deciding *which days* count as workable: a day counts when the schedule governing it shows hours above zero, and holidays and Time Off are excluded. The total is then split *equally* across the days that remain, so a 3-hour day and an 8-hour day still receive the same amount. A day a Resource Schedule sets to zero receives nothing.
- The Mon–Sun pattern stored *on the Project Assignment record* is still seeded from the Work Schedule only. The Project Assignment *Schedules* generated from it do follow Resource Schedules, falling back to the assignment pattern for dates no Resource Schedule covers.
- **Target Utilization** and **Holiday Schedule** remain Work Schedule fields. A Resource Schedule has no Target Utilization of its own; the Work Schedule's percentage is applied to whatever hours govern each day, including Resource Schedule hours. A 30-hour Resource Schedule week at 80% target gives 24 hours of target capacity.
- The mobile timesheet is not yet Resource Schedule aware; that change is deferred to a later release.

## 2. Troubleshooting

#### Planner not loading after upgrade

Check FLS on custom permission sets. Add Read access to Krow__Placeholder__c and Krow__Project_Resource__c fields.

#### Holidays not showing

Holiday Schedule records have date ranges that expire. Renew annually.

#### Assignments invisible but hours count

Check Enable Project Assignment Dates Reside and Enable Task Scheduled Dates Reside custom settings.

#### Utilization batch unexpected values

Verify Holiday Schedules, Work Schedules, and Time Off records for accuracy. Next batch run recalculates.

#### Capacity or utilization wrong for one period only

Look for a Resource Schedule on the Project Resource whose date range covers those dates. Inside its range it replaces the Work Schedule completely, and a day left blank counts as a non-working day. Remember a Resource Schedule change does not recalculate existing schedules — run **Recalculate Resource Schedule** on the Utilities page for that resource and range.

#### Cannot save a Resource Schedule

Three validations apply: Start Date must be on or before End Date, at least one day (Mon–Sun) must have hours above zero, and the range must not overlap another Resource Schedule for the same resource (boundary days included). A save also fails when the user lacks field-level access to the Resource Schedule date fields.

#### Resource Schedule saved but the planner did not change

Capacity and availability reflect Resource Schedules immediately, but Project and Task Assignment Schedules that were already generated keep their stored hours until recalculated. Run **Recalculate Resource Schedule (Project & Task Assignment Schedules)** on the Utilities page for that resource and date range.

#### Schedulers cannot see the Existing Resource Schedule panel

The panel is hidden when no Resource Schedule overlaps the dates being scheduled — confirm a schedule actually covers that range. If one does, check the user has field-level read access to the Resource Schedule date and day fields; without it the planner falls back to the Work Schedule and the panel never renders.

#### Part-day time off spans the whole day

The timed block is drawn only when both Start Time and End Time are set on the Time Off record, and only in the Day timeline view. Check both fields are populated and that the user has field access to them.

#### Excluding Time Off did not change Utilization numbers

The **Exclude Time Off from Totals** planner toggle applies only to the **Planned** and **Scheduled** views. Time Off in **Utilization View** is governed by the **Include PTO in Utilization** custom setting, and **Availability** is unaffected. The toggle needs no setup — each user sets it for their own view, and it is off by default. To remove Time Off rows from the grid altogether instead, users turn on **Hide Holiday/PTO**.
