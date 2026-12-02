---
title: "Resource Utilization - Feature Reference"
type: "Feature Reference"
feature: "Resource Utilization"
category: "Resource Management"
published: "2026-10-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009McPKAU"
keywords: "resource utilization reference, utilization calculations, billable utilization formula, resource utilization object, utilization scheduler, klient utilities recalculate"
---

# Resource Utilization - Feature Reference

*Feature Reference · [Resource Utilization](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009McPKAU)*

---

Feature Reference

# Resource Utilization

Comprehensive documentation for all Resource Utilization capabilities in Klient PSA, organized by category — from data model and calculations to configuration, scheduling, and reporting views.

Utilization Data Model & Calculations

[1.1 Resource Utilization Object](#feature-1-1) [1.2 Project Assignment Utilization Object](#feature-1-2) [1.3 Billable Utilization %](#feature-1-3) [1.4 Non-Billable Utilization %](#feature-1-4) [1.5 Billable Utilization Including PTO](#feature-1-5) [1.6 Planned Utilization %](#feature-1-6) [1.7 Planned Utilization % - Hard](#feature-1-7) [1.8 Planned Utilization % - w/o Pipeline](#feature-1-8) [1.9 Scheduled Utilization %](#feature-1-9) [1.10 Schedule & Planned Availability](#feature-1-10) [1.11 Weekly vs Monthly Granularity](#feature-1-11) [1.12 By-Resource vs By-Project Mode](#feature-1-12)

Data Inputs & Sources

[2.1 Work Schedule Integration](#feature-2-1) [2.2 Timesheet Actuals](#feature-2-2) [2.3 Project Assignment Schedules](#feature-2-3) [2.4 Task Assignment Schedules](#feature-2-4) [2.5 Time Off Integration](#feature-2-5) [2.6 Holiday Hours](#feature-2-6) [2.7 Soft Booked Hours](#feature-2-7) [2.8 Pipeline Hours](#feature-2-8)

Configuration & Admin Setup

[3.1 Klient Configuration Custom Settings](#feature-3-1) [3.2 Disable Resource Utilization Trigger](#feature-3-2) [3.3 Disable Utilization Display On Timesheet](#feature-3-3) [3.4 Disable Planner Utilization View](#feature-3-4) [3.5 Include PTO in Utilization](#feature-3-5) [3.6 Project-Level Include in Utilization](#feature-3-6) [3.7 Resource-Level Exclude from Utilization](#feature-3-7) [3.8 Utilization Start/End Dates on Project Resource](#feature-3-8)

Scheduling & Batch Processing

[4.1 ResourceUtilizationScheduler (Partial)](#feature-4-1) [4.2 ResourceUtilizationSchedulerFull (Full)](#feature-4-2) [4.3 ProjectAssignmentUtilizationScheduler](#feature-4-3) [4.4 Delete All RU Records](#feature-4-4) [4.5 Recalculate Utilization for All Resources](#feature-4-5) [4.6 Recalculate PA Utilization for All Projects](#feature-4-6) [4.7 Run Utilization Button](#feature-4-7)

Utilization Views & Reporting

[5.1 My Timesheets Utilization Widget](#feature-5-1) [5.2 Resource Planner Utilization View](#feature-5-2) [5.3 Snap Dashboard Utilization View](#feature-5-3) [5.4 Snap Dashboard Heatmap Metric](#feature-5-4) [5.5 Resource Utilization Reports](#feature-5-5) [5.6 Resource Utilization Record Page](#feature-5-6)

Onboarding Wizard Integration

[6.1 Time Off Types — Include in Utilization](#feature-6-1) [6.2 Work Schedule — Target Utilization](#feature-6-2)

---

## 1. Utilization Data Model & Calculations

### 1.1 Resource Utilization Object (Krow__Resource_Utilization__c)

The core Salesforce custom object that stores pre-calculated utilization metrics for each resource, aggregated by week or month.

#### What it does

Stores one record per resource per time period (week or month) containing all utilization percentages, hours (billable, non-billable, planned, scheduled, holiday, time-off), capacity hours, and target utilization. Records are recalculated automatically when timesheets, time off or assignment schedules change, by the scheduled Apex jobs, and on demand via Klient Utilities.

#### Who it's for

Administrators managing utilization data integrity; report builders building utilization dashboards; anyone using pre-built Resource Utilization reports.

#### Why use it

Provides a queryable, reportable snapshot of utilization history and forecasts. Because it is pre-calculated, reports run quickly even across large resource sets and long date ranges.

![Screenshot of a Resource Utilization record displaying billable utilization, planned utilization, work week hours, and target utilization fields](https://klient.com/wp-content/uploads/2026/07/resource-utilization-record-detail-fields.png)

#### Key Fields

- **Project Resource** (`Krow__Project_Resource__c`) — Master-detail to the Project Resource (`Krow__Project_Resources__c`) this record belongs to.
- **Start Date** (`Krow__Start_Date__c`) — First day of the period: the first day of the week (set by Week Start Day in Klient Configuration) for weekly records, the 1st of the month for monthly records, or the resource's Utilization Start Date if that falls later.
- **End Date** (`Krow__End_Date__c`) — Last day of the period, or the resource's Utilization End Date if that falls earlier.
- **Krow__Billable_Hours__c** — Billable hours logged on timesheets in the period (Timesheet Split records marked Billable).
- **Krow__Non_Billable_Hours__c** — Total non-billable timesheet hours logged.
- **Krow__Planned_Hours__c** — Hours from project assignment schedules on projects included in utilization (every assignment status).
- **Krow__Scheduled_Hours__c** — Hours from task assignment schedules.
- **Krow__Holiday_Hours__c** — Holiday hours on the resource's timesheets (timesheet lines created from holidays).
- **Time-off Hours** (`Krow__Time_off_Hours__c`) — Approved time-off hours for the period, for Time Off Types with Include in Utilization checked.
- **Krow__Work_Week_Hours__c** — Working hours in the period from the resource's work schedule (or a Resource Schedule, where one applies); 40 when the resource has no work schedule.
- **Krow__Target_Utilization__c** — Target utilization percentage copied from the resource's work schedule; 100% when the resource has no work schedule or the target is blank.

#### How to Access

1. Open the **App Launcher** and search for **Resource Utilization**.
2. Select a record to view the detail page with all calculated fields.
3. Use list views or reports to review records across multiple resources and periods.

#### Tips

- Records are recalculated automatically when timesheets, time off or schedules change (unless Disable Resource Utilization is checked, see 3.2), and by the scheduled jobs. If data looks stale, run a recalculation (see section 4).
- Do not manually edit field values on RU records; they will be overwritten on the next calculation run.

### 1.2 Project Assignment Utilization Object (Krow__Project_Assignment_Utilization__c)

A companion object to `Krow__Resource_Utilization__c` that stores utilization data broken down by individual project assignment, enabling per-project utilization analysis.

#### What it does

Stores one record per project assignment per calendar month, capturing the planned, scheduled, billable and non-billable hours for that specific assignment. This allows users to see how a resource's utilization is distributed across multiple concurrent projects.

#### Who it's for

Project Managers and Resource Managers who need to analyze utilization at the project level, not just by resource.

#### Why use it

Enables "by project" reporting mode — answering questions like "How much of resource X's time is allocated to Project Y this month?" Complements the resource-level RU records.

#### Key Fields

- **Project Assignment** (`Krow__Project_Assignment__c`) — Master-detail to the Project Assignment this record belongs to.
- **Project Resource** (`Krow__Project_Resource__c`) — Lookup to the assigned Project Resource (`Krow__Project_Resources__c`).
- **Krow__Project__c** — Lookup to the project.
- **Krow__Start_Date__c** / **Krow__End_Date__c** — Period boundaries.
- **Krow__Planned_Hours__c** — Planned hours from this assignment in the period.

#### How to Access

1. Open a Resource Utilization record and use the **Project Assignment Utilizations** related list.
2. Or query/report on `Krow__Project_Assignment_Utilization__c` directly from the App Launcher.

#### Tips

- PAU records are refreshed by **ProjectAssignmentUtilizationScheduler** (see 4.3) or via Klient Utilities (see 4.6).
- Only assignments with **Krow__Include_In_Utilization__c** = true on the parent project contribute to PAU records.

### 1.3 Billable Utilization %

Billable hours logged on timesheets as a percentage of the resource's target hours (Work Week Hours × Target Utilization %).

#### What it does

Calculates billable utilization as: *Billable Hours ÷ (Work Week Hours × Target Utilization %)*. Stored in **Billable Utilization** (`Krow__Billable_Utilization__c`) on the RU record. Shows 0% when Work Week Hours is 0 or blank.

#### Who it's for

Finance teams, Resource Managers, and executives tracking billable efficiency and revenue-generating capacity.

#### Why use it

The primary KPI for consulting and professional services organizations — answers "What percentage of our resources' time is being billed to clients?"

#### Formula Logic

In plain English:

- Numerator: Billable hours logged on timesheets in the period (Timesheet Split records marked Billable) on projects included in utilization or with no project. The calculation does not filter on timesheet approval status.
- Denominator: Work Week Hours (from the work schedule) multiplied by the Target Utilization %. Holiday and time-off hours are not subtracted.
- Result: Shown as a whole-number percentage. A resource who logs exactly their target hours as billable shows 100%.

#### Tips

- This metric only reflects *actual* logged hours — it is backward-looking. For forward-looking, use Planned Utilization % (1.6).
- A resource with no billable timesheet hours logged for a period shows 0% billable utilization even if they worked.

### 1.4 Non-Billable Utilization %

The percentage of available working hours spent on non-billable work, based on timesheet actuals.

#### What it does

Calculates non-billable utilization as: *Non-Billable Hours ÷ (Work Week Hours × Target Utilization %)*. Stored in **Non Billable Utilization** (`Krow__Non_Billable_Utilization__c`).

#### Who it's for

Resource Managers analyzing internal overhead, bench time, or investment in non-client work.

#### Why use it

Helps identify resources spending significant time on internal activities vs. client-billable projects. Useful for bench management and capacity planning.

#### Formula Logic

- Numerator: Timesheet hours not marked Billable (Timesheet Split records) on projects included in utilization or with no project.
- Denominator: Same as Billable Utilization — Work Week Hours × Target Utilization %.

#### Tips

- Billable + Non-Billable utilization together equal **Utilization %** (`Krow__Utilization__c`), which is Total Hours ÷ (Work Week Hours × Target Utilization %). Under 100% means the resource logged fewer hours than their target hours, not necessarily that hours are unlogged.

### 1.5 Billable Utilization Including PTO

A variant of Billable Utilization that counts approved time off and holiday hours as utilized time, so leave does not lower the resource's utilization.

#### What it does

Calculates as: *(Billable Hours + Time-off Hours + Holiday Hours) ÷ (Work Week Hours × Target Utilization %)*. Stored in **Billable Utilization Including PTO** (`Krow__Billable_Utilization_Inclusive__c`). It is a formula field, so it is filled on every RU record; the Include PTO in Utilization setting (3.5) does not affect it.

#### Who it's for

Organizations that want to measure billable performance only against days a resource was present and available — not penalizing resources for approved leave.

#### Why use it

Provides a fairer utilization picture for resources with significant vacation or sick leave, preventing artificially low utilization scores during leave periods.

#### Formula Logic

- Numerator: Billable Hours plus Time-off Hours (`Krow__Time_off_Hours__c`) plus Holiday Hours (`Krow__Holiday_Hours__c`).
- Denominator: Same as Billable Utilization — Work Week Hours × Target Utilization %.

#### Tips

- No setting is needed — the field is calculated on every RU record. The Include PTO in Utilization setting (3.5) only affects the Resource Planner.
- Time Off Types must be flagged to include in utilization (see 6.1) for PTO hours to be counted.

### 1.6 Planned Utilization %

A forward-looking utilization metric based on project assignment planned hours, indicating how much of a resource's future capacity is already booked.

#### What it does

Calculates as: *Planned Hours ÷ (Work Week Hours × Target Utilization %)*. Planned hours come from the project assignment schedules of every assignment status (including Soft Booked and Pipeline) on projects included in utilization. Stored in **Planned Utilization %** (`Krow__Forecast_Utilization__c`) on the RU record.

#### Who it's for

Resource Managers and Project Managers doing capacity planning — "How booked are my resources over the next 3 months?"

#### Why use it

The primary forward-looking utilization metric. Helps prevent over-booking resources by showing what percentage of their time is already committed.

#### Formula Logic

- Numerator: Sum of planned hours from project assignment schedules in the period, on projects with Include in Utilization checked (template projects are skipped).
- Denominator: Work Week Hours × Target Utilization % for the period.
- Includes both hard-booked and soft-booked hours by default (see 1.7 and 2.7 for variants).

#### Tips

- Projects must have **Krow__Include_In_Utilization__c** = true to contribute planned hours.
- Above 100% means the resource is planned for more than their target hours (Work Week Hours × Target Utilization %) in that period.

### 1.7 Planned Utilization % - Hard

A variant of Planned Utilization that leaves out soft-booked hours.

#### What it does

Same formula as Planned Utilization % but the numerator excludes hours from soft-booked assignments. Stored in **Krow__Planned_Utilization_Hard__c**. This gives the "firm commitment" utilization picture.

#### Who it's for

Resource Managers who want to see confirmed bookings separately from tentative or pipeline allocations.

#### Why use it

Distinguishes between definite workload and tentative bookings. Useful for communicating committed capacity vs. available capacity for new work.

#### Formula Logic

- Numerator: Planned Hours minus Soft Booked Hours (Planned) (`Krow__Soft_Booked_Hours_Planned__c`). Pipeline hours are not removed.
- Denominator: Work Week Hours × Target Utilization %.

### 1.8 Planned Utilization % - w/o Pipeline

Planned Utilization excluding the planned hours of project assignments with a pipeline status.

#### What it does

Same formula as Planned Utilization % but subtracts Pipeline Hours (Planned) (`Krow__Pipeline_Hours_Planned__c`) — the planned hours of project assignments whose status counts as pipeline (see 2.8). Stored in **Planned Utilization % - w/o Pipeline** (`Krow__Planned_Utilization_Inc_Pipeline__c`; despite the API name, this field excludes pipeline hours).

#### Who it's for

Resource Managers who want to separate speculative pipeline allocations from confirmed project work.

#### Why use it

Pipeline hours may or may not materialize. This metric shows planned utilization assuming no pipeline deals close, giving a conservative view of workload.

#### Formula Logic

- Numerator: Planned Hours minus Pipeline Hours (Planned). Soft-booked hours are not removed.
- Denominator: Work Week Hours × Target Utilization %.

### 1.9 Scheduled Utilization %

Utilization based on task assignment scheduled hours rather than project-level planned hours — a more granular, task-driven view.

#### What it does

Calculates as: *Scheduled Hours ÷ (Work Week Hours × Target Utilization %)*. Scheduled hours come from task assignment schedules (not project assignment-level). For a placeholder resource, the full Work Week Hours are added to Scheduled Hours. Stored in **Scheduled Utilization %** (`Krow__Scheduled_Utilization__c`).

#### Who it's for

Project Managers and organizations that schedule work primarily at the task level and want utilization to reflect task-level commitments.

#### Why use it

Provides a task-granularity utilization view. Useful when project managers control resource time at the task level and planned assignment hours are not maintained.

#### Formula Logic

- Numerator: Sum of scheduled hours from task assignment schedules in the period, on projects included in utilization or on tasks with no project (plus Work Week Hours for placeholder resources).
- Denominator: Work Week Hours × Target Utilization %.

### 1.10 Schedule & Planned Availability

Derived availability fields that show how many hours remain unbooked in a period — the inverse of utilization.

#### What it does

Stores **Schedule Availability** (`Krow__Schedule_Availability__c`, Work Week Hours minus Scheduled Hours) and **Planned Availability** (`Krow__Planned_Availability__c`, Work Week Hours minus Planned Hours). Negative values indicate over-allocation.

#### Who it's for

Resource Managers identifying capacity gaps and available bandwidth for additional project assignments.

#### Why use it

Availability in hours is often more actionable than utilization percentage — knowing a resource has 8 hours available next week is more useful than knowing they are at 80%.

#### Formula Logic

- **Planned Availability**: Work Week Hours − Planned Hours.
- **Schedule Availability**: Work Week Hours − Scheduled Hours.
- Target utilization, holiday hours and time off are not taken into account.

### 1.11 Weekly vs Monthly Granularity

Resource Utilization records can be generated at weekly granularity, monthly granularity, or both, controlled by org-wide configuration.

#### What it does

When set to **Weekly**, each RU record spans seven days starting on the **Week Start Day** (`Krow__Week_Start_Day__c`) in Klient Configuration — Monday when the field is blank (new installs set it to Sunday). If neither granularity box is checked, weekly records are created. When set to **Monthly**, each record spans the first to last day of a calendar month. The granularity setting affects schedulers and Klient Utilities recalculation.

#### Who it's for

Administrators choosing the appropriate reporting resolution for their organization's needs.

#### Why use it

Weekly granularity gives finer resolution for operational decisions; monthly granularity is better for executive summary reporting and reduces record volume.

#### How to Configure

1. Navigate to **Setup > Custom Settings > Klient Configuration**.
2. Check **Create Resource Utilization by Month** (`Krow__Create_Resource_Utilization_by_Month__c`, checked by default) for monthly records, **Create Resource Utilization by Week** (`Krow__Create_Resource_Utilization_by_Week__c`) for weekly records, or both. When both are checked, every utilization job calculates each resource twice, once per granularity, so it takes about twice as long.
3. Run a full recalculation after changing granularity to regenerate all records at the new granularity.

#### Tips

- Changing granularity does not automatically delete old records of the previous granularity — use Klient Utilities to delete and regenerate (see 4.4, 4.5).

### 1.12 By-Resource vs By-Project Mode

Two complementary data perspectives: resource-centric RU records and project-centric PAU records, enabling utilization analysis from either angle.

#### What it does

**By-Resource mode** uses `Krow__Resource_Utilization__c` records — one record per resource per period, aggregating all projects. If **Create Resource Utilization by Project** (`Krow__Create_Resource_Utilization_by_Project__c`, Klient Configuration, unchecked by default) is checked, Resource Utilization records are instead created per resource, per project, per period, with the Project field filled. **By-Project mode** uses `Krow__Project_Assignment_Utilization__c` records — one record per project assignment per month, enabling project-level breakdown of the same resource's time.

#### Who it's for

By-Resource: Resource Managers and HR. By-Project: Project Managers tracking how resources are spread across their projects.

#### Why use it

Together these two objects allow you to answer both "How busy is this resource?" and "How is this resource's time split across projects?" with pre-calculated data.

---

## 2. Data Inputs & Sources

### 2.1 Work Schedule Integration

The resource's assigned Work Schedule determines their total available working hours per period, forming the denominator for all utilization percentage calculations.

#### What it does

For each RU record period, the utilization engine reads the resource's Work Schedule (the `Krow__Work_Schedule__c` record linked to the Project Resource; the most recently created one if there are several) and adds up its daily hours for the days in the period. Where a Resource Schedule covers a date, it takes priority over the work schedule for that date. It also reads **Target Utilization %** (`Krow__Target_Utilization__c`) from the work schedule to populate the target on the RU record.

#### Who it's for

Administrators ensuring every resource has an appropriate work schedule assigned for accurate capacity calculations.

#### Why use it

Without a work schedule, the engine falls back to 40 Work Week Hours per period and a 100% target, which is rarely right — especially for monthly records. Accurate work schedules are foundational to all utilization metrics.

#### How to Configure

1. Navigate to **App Launcher > Work Schedules** and confirm schedules exist with correct daily hours.
2. Make sure each resource has a Work Schedule whose **Project Resource** field points to that resource's Project Resource record.
3. Ensure each work schedule has **Krow__Target_Utilization__c** populated if targets are required.

### 2.2 Timesheet Actuals

Hours logged on timesheets drive the billable and non-billable actual utilization metrics stored on RU records.

#### What it does

The utilization engine aggregates hours from Timesheet Split (`Krow__Timesheet_Split__c`) records — the daily split of each timesheet entry — within each period for a given resource, splitting totals by the split's Billable flag. Hours on projects with Include in Utilization unchecked, or on template projects, are left out. These populate **Krow__Billable_Hours__c** and **Krow__Non_Billable_Hours__c** on the RU record.

#### Who it's for

Resources and managers who rely on utilization reports to reflect actual time worked and billed.

#### Why use it

Timesheets are the source of truth for actual (historical) utilization. Accurate and timely timesheet submission directly impacts the reliability of billable and non-billable utilization metrics.

#### Tips

- RU records are recalculated in the background when a timesheet changes (unless Disable Resource Utilization is checked, see 3.2), so new hours may not appear instantly. Use the My Timesheets Utilization Widget (5.1) for real-time actuals.
- The calculation does not filter on timesheet approval status — every Timesheet Split with hours counts.

### 2.3 Project Assignment Schedules (Planned Hours)

Project Assignment schedules define the hours a resource is planned to work on a project, powering Planned Utilization metrics.

#### What it does

The hours on the Project Assignment Schedule (`Krow__Project_Assignment_Schedule__c`) records of each Project Assignment (`Krow__Project_Assignment__c`) are aggregated by period and stored as **Krow__Planned_Hours__c** on RU records. Only assignments where the parent project has **Krow__Include_In_Utilization__c** = true contribute.

#### Who it's for

Project Managers maintaining assignment schedules; Resource Managers doing capacity planning.

#### Why use it

Planned hours are the foundation of forward-looking utilization. Keeping assignment schedules accurate ensures Planned Utilization % reflects real workload commitments.

#### Tips

- Assignments on projects marked **Krow__Include_In_Utilization__c** = false are excluded from planned hours.
- The Utilization Start Date and Utilization End Date on the resource's Project Resource record limit the periods that are calculated (see 3.8).

### 2.4 Task Assignment Schedules (Scheduled Hours)

Task-level assignment schedules provide a more granular source of hours for Scheduled Utilization metrics.

#### What it does

Hours assigned to resources at the task level are aggregated per period and stored as **Krow__Scheduled_Hours__c** on RU records, powering Scheduled Utilization % (1.9) and Schedule Availability (1.10).

#### Who it's for

Organizations using task-level scheduling to manage resource time; teams running task-based project plans.

#### Why use it

When project managers schedule at the task level, task assignment hours provide a more precise view of committed time than project-level planned hours alone.

### 2.5 Time Off Integration

Approved time-off hours are stored on RU records and counted as utilized time in Billable Utilization Including PTO.

#### What it does

Hours from `Krow__Time_Off__c` records with Approval Status = Approved are aggregated per period and stored in **Time-off Hours** (`Krow__Time_off_Hours__c`) on RU records. These hours are added to the numerator of Billable Utilization Including PTO (1.5); they do not reduce Work Week Hours. The *Include PTO in Utilization* setting does not change RU records (see 3.5).

#### Who it's for

Organizations that want utilization calculations to account for approved leave, preventing unfair comparisons between resources who took different amounts of time off.

#### Why use it

Adjusting for PTO gives a more accurate measure of billable efficiency during periods when resources were not fully available.

#### Tips

- Only Time Off Types with the **Include in Utilization** flag enabled contribute to this calculation (see 6.1).
- Only time off with Approval Status = Approved in Klient PSA is counted — submitted time off and external calendar entries are not.

### 2.6 Holiday Hours

Holiday hours on a resource's timesheets are stored on RU records and counted as utilized time in Billable Utilization Including PTO.

#### What it does

For each period, the utilization engine adds up the holiday hours on the resource's timesheets (timesheet lines created from holidays) and stores the total in **Krow__Holiday_Hours__c** on the RU record. Holiday hours are added to the numerator of Billable Utilization Including PTO (1.5); they are not subtracted from Work Week Hours or from any utilization denominator.

#### Who it's for

Administrators managing multi-region teams with different holiday calendars; anyone using utilization reports that should reflect true available days.

#### Why use it

Counting holiday hours in Billable Utilization Including PTO keeps that metric from dropping in weeks with public holidays. The other utilization percentages are not adjusted for holidays.

#### Tips

- Holiday Hours only reflect holidays that appear on the resource's timesheets. Keep the Holiday Schedule on each work schedule up to date.

### 2.7 Soft Booked Hours

Soft bookings represent tentative or reserved project time that is included in total Planned Utilization but excluded from Planned Utilization - Hard.

#### What it does

Project assignments whose **Status** counts as soft-booked (by default *Soft Booked*) are soft bookings. Their planned hours are included in **Krow__Planned_Hours__c** (and thus Planned Utilization %), stored separately in Soft Booked Hours (Planned) (`Krow__Soft_Booked_Hours_Planned__c`), and excluded from **Krow__Planned_Utilization_Hard__c**. This allows both metrics to coexist on the same RU record.

#### Who it's for

Resource Managers who need to distinguish between confirmed workload and tentative bookings in capacity planning.

#### Why use it

Soft bookings are useful for "what if" planning — reserving resource time for a likely project without creating a hard commitment. The separation in utilization metrics lets managers see both scenarios.

#### Tips

- Set an assignment as soft-booked by setting **Status** (`Krow__Status__c`) on the Project Assignment (`Krow__Project_Assignment__c`) to *Soft Booked*. The statuses that count as soft-booked are chosen on the **Color Mapping** tab under **Resource Utilization Fields Status > Soft Booked Hours** (stored in RU Soft Booked Hours Status, `Krow__RU_Soft_Booked_Hours_Status__c`, in Klient Configuration). Only assignments with a Role are counted as soft-booked.

### 2.8 Pipeline Hours

Pipeline assignments are project assignments with a pipeline status (by default *Pipeline*), included in Planned Utilization % but excluded from Planned Utilization % - w/o Pipeline.

#### What it does

Project assignments whose Status counts as pipeline are included in total **Krow__Planned_Hours__c**, stored separately in Pipeline Hours (Planned) (`Krow__Pipeline_Hours_Planned__c`), and excluded from **Planned Utilization % - w/o Pipeline** (`Krow__Planned_Utilization_Inc_Pipeline__c`). This enables a side-by-side view of "total demand including pipeline" vs. "confirmed demand only."

#### Who it's for

Sales and Resource Management teams who pre-allocate resources to deals in the pipeline stage before a project is won.

#### Why use it

Pipeline visibility in utilization helps resource managers proactively identify future capacity constraints before deals close, enabling earlier staffing decisions.

#### Tips

- Pipeline is decided per assignment, not per project: it is the Project Assignment **Status**. The statuses that count as pipeline are chosen on the **Color Mapping** tab under **Resource Utilization Fields Status > Pipeline Hours** (stored in RU Pipeline Hours Status, `Krow__RU_Pipeline_Hours_Status__c`, in Klient Configuration; *Pipeline* by default). Only assignments with a Role are counted as pipeline.

---

## 3. Configuration & Admin Setup

### 3.1 Klient Configuration Custom Settings

Org-wide utilization behavior is controlled through Klient custom settings in Salesforce Setup: **Klient Configuration**, **Klient Trigger Settings** and **Klient Timesheet Configuration**.

#### What it does

Provides a central location for administrators to configure utilization-related toggles and parameters that apply across the entire org, including granularity, trigger behavior, and display settings.

#### Who it's for

System Administrators performing initial setup or adjusting utilization behavior for the organization.

#### Why use it

A single configuration point reduces the risk of inconsistent settings and makes it easy to understand and adjust how utilization functions org-wide.

#### How to Access

1. Navigate to **Setup > Custom Code > Custom Settings**.
2. Find the custom setting that holds the field (listed below) and click **Manage**.
3. Edit the existing record (for Klient Trigger Settings, the record named **Default**).

#### Key Utilization-Related Fields

- **Disable Resource Utilization** (`Krow__Disable_Resource_Utilization__c`) in Klient Trigger Settings — See 3.2.
- **Disable Utilization Display On Timesheet** (`Krow__Disable_Utilization_Display_On_Timesheet__c`) in Klient Timesheet Configuration — See 3.3.
- **Create Resource Utilization by Month** (`Krow__Create_Resource_Utilization_by_Month__c`) and **Create Resource Utilization by Week** (`Krow__Create_Resource_Utilization_by_Week__c`) in Klient Configuration — See 1.11.

### 3.2 Disable Resource Utilization Trigger

A custom settings flag that disables the Apex trigger responsible for real-time RU record updates, used during bulk data operations or troubleshooting.

#### What it does

When **Disable Resource Utilization** (`Krow__Disable_Resource_Utilization__c`) is checked in Klient Trigger Settings, Resource Utilization records are no longer recalculated in real time when timesheets, time off or assignment schedules change. The scheduled jobs (see 4.1 and 4.2) still run.

#### Who it's for

Administrators performing large data migrations, bulk imports, or troubleshooting trigger-related errors.

#### Why use it

During bulk data operations, the trigger can cause governor limit issues or slow down imports. Temporarily disabling it and running a full recalculation afterward is the recommended pattern for large data changes.

#### How to Use

1. Go to **Setup > Custom Settings > Klient Trigger Settings > Manage** and edit the record named **Default**.
2. Check **Disable Resource Utilization**.
3. Perform your bulk operation.
4. Uncheck the setting and run a full recalculation via Klient Utilities (see 4.5).

#### Tips

- Always re-enable the trigger and recalculate after bulk operations. Leaving the trigger disabled will cause RU records to become stale.

### 3.3 Disable Utilization Display On Timesheet

Hides the utilization percentages on the My Timesheets page when performance or relevance concerns arise.

#### What it does

When **Disable Utilization Display On Timesheet** (`Krow__Disable_Utilization_Display_On_Timesheet__c`) is checked in Klient Timesheet Configuration, My Timesheets shows hours only and hides the utilization % fields. Klient Timesheet Configuration is a hierarchy setting, so this can apply to the whole org, a profile or a single user.

#### Who it's for

Administrators in orgs where utilization display is not desired on the timesheet view, or where the real-time calculation causes performance concerns.

#### Why use it

The My Timesheets widget calculates utilization in real time (not from RU records), which can add load time. Disabling it improves timesheet page performance when the widget is not needed.

#### How to Configure

1. Go to **Setup > Custom Settings > Klient Timesheet Configuration > Manage**.
2. Edit the org default (or create a profile or user record) and check **Disable Utilization Display On Timesheet**.

### 3.4 Disable Planner Utilization View

Hides the Utilization view in the resource planners for a user, a profile or the whole org.

#### What it does

When **Disable Planner Utilization View** (`Krow__Disable_Planner_Utilization_View__c`) is checked in the Klient User Configuration custom setting (`Krow__Krow_User_Configuration__c`), the **Utilization** option is removed from the planner view picker in the Resource Planner and the project-level resource planners. Klient User Configuration is a hierarchy setting, so this can apply to the whole org, a profile or a single user.

#### Who it's for

Individual users who find the planner utilization view slow to load or prefer a cleaner planner layout without utilization overlays.

#### Why use it

The Resource Planner calculates utilization in real time (not from RU records). For users managing large resource sets, disabling the utilization view can significantly improve planner responsiveness.

#### How to Configure

1. Go to **Setup > Custom Settings > Klient User Configuration > Manage**.
2. Edit the org default, or click **New** to create a record for a profile or user, and check **Disable Planner Utilization View**.

### 3.5 Include PTO in Utilization

A setting that controls whether time off is counted in the Resource Planner's Utilization view.

#### What it does

When **Include PTO in Utilization** (`Krow__Include_PTO_in_Utilization__c`) is checked in the Klient User Configuration custom setting for the person viewing the planner, the Resource Planner's **Utilization** view adds each resource's time-off hours to their hours. When it is unchecked (the default), time off is left out of the Utilization view. It does not change Resource Utilization records or Billable Utilization Including PTO (1.5), which always counts approved time off.

#### Who it's for

Organizations that want PTO-adjusted utilization for specific roles or all resources, typically professional services firms tracking consultant efficiency.

#### Why use it

Lets planners see resources on leave as occupied in the Utilization view instead of under-utilized.

#### How to Configure

1. Go to **Setup > Custom Settings > Klient User Configuration > Manage**.
2. Edit the org default, or create a record for a profile or user (the person viewing the planner), and check **Include PTO in Utilization**.

### 3.6 Project-Level Include in Utilization

A project-level flag that controls whether a project's assignment hours are included in utilization calculations.

#### What it does

The **Include in Utilization** (`Krow__Include_in_Utilization__c`) checkbox on `Krow__Project__c` (checked by default) determines whether the project's planned hours, task scheduled hours and timesheet hours are counted in Resource Utilization and Project Assignment Utilization records. When unchecked, the project is left out of these calculations. Template projects are always left out.

#### Who it's for

Project Managers and administrators who want to exclude certain project types (e.g., internal training, bench projects, template projects) from utilization calculations.

#### Why use it

Keeps utilization metrics focused on billable or significant project work, preventing administrative or internal projects from inflating apparent utilization.

#### How to Configure

1. Open the **Project** record in Klient PSA.
2. Check or uncheck **Include in Utilization**, then recalculate utilization for the affected resources (see 4.5) so existing records reflect the change.

### 3.7 Resource-Level Exclude from Utilization

A flag on the Project Resource record that skips a resource in org-wide utilization runs.

#### What it does

When **Exclude from Utilization** (`Krow__Exclude_from_Utilization__c`) is checked on a Project Resource (`Krow__Project_Resources__c`) record, the scheduled jobs (4.1, 4.2) and the all-resources Klient Utilities actions (4.4, 4.5) skip that resource. Records can still be created by real-time recalculation when the resource's timesheets, time off or schedules change, or by a recalculation run for that resource, and existing records are not deleted.

#### Who it's for

Administrators managing contractor accounts, shared service accounts, system users, or part-time staff who should not appear in utilization reporting.

#### Why use it

Prevents non-billable or non-tracked users from skewing org-wide utilization averages and cluttering utilization reports.

#### How to Configure

1. Open the resource's **Project Resource** record.
2. Check **Exclude from Utilization**.
3. Existing RU records for the resource are not removed by a recalculation or by Delete all Resource Utilization records; delete them manually if they should not appear in reports.

### 3.8 Utilization Start/End Dates on Project Resource

Date boundaries on a Project Resource record that limit the periods for which the resource's utilization is calculated.

#### What it does

**Utilization Start Date** (`Krow__Start_Date__c`) and **Utilization End Date** (`Krow__End_Date__c`) on the Project Resource (`Krow__Project_Resources__c`) record — typically the resource's employment start and end dates — limit the utilization calculation to that range. No RU records are created before the start date or after the end date, and in the first and last period only the working days inside the range count toward Work Week Hours.

#### Who it's for

Administrators onboarding new hires or offboarding leavers, so utilization is not calculated for periods before they joined or after they left.

#### Why use it

Keeps partial first and last periods from showing artificially low utilization, and stops empty records being created outside the resource's employment.

#### Tips

- If these fields are blank, utilization is calculated for the full range of the resource's schedules, time off and timesheets.
- These dates apply to the resource as a whole, not to a single project assignment.

---

## 4. Scheduling & Batch Processing

### 4.1 ResourceUtilizationScheduler (Partial Mode)

A scheduled Apex job that incrementally recalculates Resource Utilization records for a rolling window around the current date.

#### What it does

Runs in **partial mode** — recalculating RU records only for a rolling window, from the first day of the previous month through 12 months ahead, rather than the full historical and future range. Records outside that window are left as they are. Designed to run frequently (e.g., nightly or multiple times per day) to keep near-term utilization current.

#### Who it's for

Administrators scheduling regular, lightweight utilization refresh jobs that minimize processing load while keeping current data fresh.

#### Why use it

Provides current utilization data without the overhead of recalculating all historical records on every run. Ideal for keeping operational utilization views current in near-real time.

#### How to Schedule

1. Navigate to **Setup > Apex Classes** and click **Schedule Apex**.
2. Enter a job name (e.g., *RU Partial Nightly*) and select **ResourceUtilizationScheduler**.
3. Set the desired frequency (e.g., daily at midnight).

### 4.2 ResourceUtilizationSchedulerFull (Full Mode)

A scheduled Apex job that deletes all Resource Utilization records and rebuilds them from scratch, across each resource's full date range.

#### What it does

Runs in **full mode**: deletes every existing RU record for all resources not marked Exclude from Utilization, then recalculates them from each resource's earliest to latest assignment schedule, time off or timesheet date. It has no rolling window, so it takes much longer than partial mode. Schedule it monthly, or run it on demand after configuration changes or data corrections.

#### Who it's for

Administrators ensuring complete utilization data accuracy across all periods, especially after configuration changes or data corrections.

#### Why use it

Ensures that any changes to historical data, configuration, or work schedules are fully reflected across all RU records. Acts as a "catch-all" to correct any drift introduced by partial runs.

#### How to Schedule

1. Navigate to **Setup > Apex Classes** and click **Schedule Apex**.
2. Enter a job name (e.g., *RU Full Monthly*) and select **ResourceUtilizationSchedulerFull**.
3. Set the frequency (e.g., monthly, on a weekend night).

#### Tips

- Run both schedulers: partial daily or weekly for fresh near-term data, full monthly or after configuration changes.
- A full run can take many hours on large orgs, and utilization reports are incomplete while it rebuilds. Schedule it during off-peak hours and don't schedule it more often than you need.

### 4.3 ProjectAssignmentUtilizationScheduler

A dedicated scheduled Apex job that recalculates Project Assignment Utilization (PAU) records, keeping by-project utilization data current.

#### What it does

Recalculates `Krow__Project_Assignment_Utilization__c` records per assignment per month, for a window from the first day of the previous month through 12 months ahead. It covers assignments of active resources on projects that are not archived, not Canceled, not templates and have Include in Utilization checked. Runs separately from the resource-level RU schedulers so the two can be tuned independently.

#### Who it's for

Administrators who use by-project utilization views or reports and need them to stay current alongside the resource-level RU records.

#### Why use it

Keeping PAU records fresh is essential for accurate project-level utilization reporting. Scheduling this job ensures the data is available for project managers without manual intervention.

#### How to Schedule

1. Navigate to **Setup > Apex Classes > Schedule Apex**.
2. Select **ProjectAssignmentUtilizationScheduler** and set the desired frequency.

### 4.4 Klient Utilities — Delete All RU Records

A Klient Utilities action that deletes the Resource Utilization records of every resource not marked Exclude from Utilization, preparing for a clean full recalculation.

#### What it does

Deletes the `Krow__Resource_Utilization__c` records of every Project Resource that does not have Exclude from Utilization checked (records of excluded resources are kept). This is a bulk delete — use with caution. Typically performed before a full recalculation when granularity has changed or data integrity issues exist.

#### Who it's for

Administrators performing a clean rebuild of utilization data, such as after a granularity change (weekly to monthly) or after resolving data integrity issues.

#### Why use it

When changing granularity or after major data corrections, old RU records at the previous granularity must be removed before generating new ones. This action ensures a clean starting point.

#### How to Use

1. Navigate to the **Klient Utilities** tab in Klient PSA.
2. Under **Utilization**, locate **Delete all Resource Utilization records** and click **Run now**.
3. Confirm the deletion — the records are permanently removed.
4. Follow immediately with a full recalculation (see 4.5) to regenerate records.

#### Tips

- This action is irreversible. Always follow it with a recalculation run.
- Do not delete RU records while scheduled jobs are running — pause schedulers first.

### 4.5 Klient Utilities — Recalculate Utilization for All Resources

An on-demand Klient Utilities action to regenerate Resource Utilization records for all or selected resources across a configurable date range.

#### What it does

Triggers a full or filtered recalculation of `Krow__Resource_Utilization__c` records. Administrators can optionally pick a **Resource**, specify **Start** and **End** dates, and check **Delete outer range records** to clean up records outside the specified window. When no dates are entered, each resource is recalculated from its earliest to its latest project schedule, task schedule, time off or timesheet date. Without a resource, it runs for every resource not marked Exclude from Utilization.

#### Who it's for

Administrators refreshing utilization data after configuration changes, data imports, or resolving stale records.

#### Why use it

Provides a flexible, on-demand alternative to waiting for the next scheduled job run. The filter options allow targeted recalculation for a single resource or specific date range without processing the entire org.

#### Options

- **Resource** (optional): Limit recalculation to one Project Resource.
- **Start** (optional): Override the default start of the calculation window.
- **End** (optional): Override the default end of the calculation window.
- **Delete outer range records** (optional): Removes the resource's RU records outside the specified date range as part of the run.

#### How to Use

1. Navigate to the **Klient Utilities** tab.
2. Under **Utilization**, locate **Recalculate Utilization for all resources**.
3. Configure the optional filters as needed.
4. Click **Run now**, confirm, and monitor the async job in Setup > Apex Jobs.

### 4.6 Klient Utilities — Recalculate PA Utilization for All Projects

An on-demand Klient Utilities action to regenerate Project Assignment Utilization (PAU) records for all or a specific project.

#### What it does

Triggers recalculation of `Krow__Project_Assignment_Utilization__c` records for assignments on all included projects, or for one **Project**. You can also set a date range or use each assignment's own dates. Useful after assignment schedule changes or data imports affecting project resources.

#### Who it's for

Administrators or Project Managers who need to refresh PAU records after changes to project assignment schedules.

#### Why use it

Provides targeted PAU recalculation without triggering a full resource-level recalculation, saving processing time when changes are project-scoped.

#### Options

- **Project** (optional): Filter to regenerate PAU records for a specific project only.
- **Use project assignment dates** (optional): Use each assignment's own dates instead of a date range.
- **Start** / **End** (optional): Date range to recalculate, rounded out to whole months.
- **Delete outer range records** (optional): Removes PAU records outside the date range.

#### How to Use

1. Navigate to the **Klient Utilities** tab.
2. Under **Utilization**, locate **Recalculate Project Assignment Utilization**.
3. Optionally select a project and dates to scope the run.
4. Click **Run now**.

### 4.7 Run Utilization Button (List View)

A list view button on Resource Utilization that opens the Recalculate resource utilization page.

#### What it does

**Run Utilization** is a list button on Resource Utilization list views. It opens the **Recalculate resource utilization** page, which offers the same options as the Klient Utilities action in 4.5: an optional resource, start date, end date and Delete Outer range records. With no resource or dates it recalculates every resource not marked Exclude from Utilization.

#### Who it's for

Project Managers and Resource Managers who want to immediately refresh utilization for a specific resource after making assignment changes.

#### Why use it

Lets users who work from Resource Utilization list views start a recalculation without opening Klient Utilities.

#### How to Use

1. Open a **Resource Utilization** list view (an administrator may need to add the button to the list view button layout).
2. Select a record and click **Run Utilization**.
3. Optionally pick a resource and dates, start the job, then refresh the RU records once the async job completes.

---

## 5. Utilization Views & Reporting

### 5.1 My Timesheets Utilization Widget

A real-time utilization summary displayed on the My Timesheets page — calculated live, not from pre-built RU records.

#### What it does

Displays the current user's utilization percentage for the selected timesheet week or period, calculated in real time from the user's current timesheet entries and work schedule. **Data source: live calculation — NOT from Krow__Resource_Utilization__c records.**

#### Who it's for

Individual contributors who want to see their own utilization while entering timesheets, without waiting for a scheduled job to refresh RU records.

#### Why use it

Provides immediate feedback to resources as they log time — helping them track whether they are on target for the week without needing to navigate to a separate utilization report.

#### How to Access

1. Navigate to **App Launcher > My Timesheets**.
2. The utilization widget appears on the timesheet page (if not disabled — see 3.3).

#### Tips

- This widget reflects real-time data, so it updates immediately as timesheet lines are added or edited.
- The utilization percentages can be hidden with **Disable Utilization Display On Timesheet** in Klient Timesheet Configuration (see 3.3).

### 5.2 Resource Planner Utilization View

An utilization overlay within the Resource Planner that shows resource utilization percentages directly alongside assignment blocks — calculated in real time, not from RU records.

#### What it does

Displays per-resource utilization bars or percentage indicators within the Resource Planner view, calculated live from current assignment data and work schedules. **Data source: live calculation — NOT from Krow__Resource_Utilization__c records.**

#### Who it's for

Resource Managers using the Resource Planner to make assignment decisions who need to see utilization impact immediately when adding or adjusting assignments.

#### Why use it

Provides real-time utilization feedback within the planning tool itself, enabling managers to spot over- or under-allocation as they plan without needing to switch to a separate report.

#### How to Access

1. Navigate to **App Launcher > Resource Planner**.
2. The utilization view is displayed within the planner (if not disabled for your user — see 3.4).

#### Tips

- The view can be hidden for a user, profile or the whole org with **Disable Planner Utilization View** in Klient User Configuration (see 3.4).
- Because this uses real-time calculation, it reflects the latest assignment changes immediately — unlike RU records, which are recalculated in the background or by the scheduled jobs.

### 5.3 Snap Dashboard Utilization View (Coming Soon)

A planned utilization view within the Snap Dashboard — currently exists in code but is disabled with a "Coming Soon" indicator.

#### What it does

Will display resource utilization data within the Snap Dashboard interface. Currently the feature is present in the product code but is disabled and shows a **"Coming Soon"** tooltip when accessed.

#### Who it's for

Resource Managers and executives who want utilization surfaced directly within the Snap Dashboard executive summary views.

#### Why use it

Will bring utilization insights into the same dashboard experience as other key project metrics, reducing the need to navigate to separate utilization reports.

#### Current Status

This feature is **not yet available**. The UI entry point exists but is marked "Coming Soon." Check Klient PSA release notes for availability updates.

### 5.4 Snap Dashboard Heatmap Utilization Metric (Coming Soon)

A Utilization % metric for the Snap Dashboard's Resource Heatmap — not offered yet.

#### What it does

The Resource Heatmap's **Metric** picker currently offers **Logged Hours**, **Revenue** and **Schedule Variance**. A **Utilization %** metric is not offered yet.

#### Who it's for

Resource Managers and executives who want a visual, color-coded overview of utilization patterns across the resource pool over time.

#### Why use it

Heatmaps make it easy to quickly identify over-utilized or under-utilized resources and periods at a glance, without reading tabular data.

#### Current Status

This metric is **not yet available** and does not appear in the Metric picker. Check Klient PSA release notes for availability updates.

### 5.5 Resource Utilization Reports (Pre-built)

Pre-built Salesforce reports included with Klient PSA that query Resource Utilization records for out-of-the-box utilization analysis.

#### What it does

Provides a set of standard reports (in the Klient PSA report folder) that surface utilization metrics from `Krow__Resource_Utilization__c` records — covering billable utilization, planned utilization, utilization by resource, utilization by period, and more.

#### Who it's for

Managers and executives who need utilization reporting without building custom reports from scratch.

#### Why use it

Pre-built reports provide immediate value and can be cloned and customized as a starting point for org-specific reporting needs.

#### How to Access

1. Navigate to the **Reports** tab in Salesforce.
2. Browse the **Klient PSA** report folders for pre-built Resource Utilization reports.
3. Run, clone, or customize as needed.

#### Tips

- Reports depend on RU records being current — run a recalculation if data looks stale.
- Clone pre-built reports before customizing to preserve the originals.

### 5.6 Resource Utilization Record Page

The standard Salesforce record detail page for individual Krow__Resource_Utilization__c records, showing all calculated utilization fields for a specific resource and period.

#### What it does

Displays all fields on a single RU record — billable hours, non-billable hours, planned hours, scheduled hours, time-off hours, holiday hours, work week hours, all utilization percentages, and target utilization — for a single resource and time period.

#### Who it's for

Administrators auditing utilization calculations for a specific resource and period; support troubleshooting unexpected utilization values.

#### Why use it

The record page is the most detailed view of utilization data for a single period, useful for diagnosing calculation discrepancies or verifying that configuration changes had the expected effect.

#### How to Access

1. Navigate to **App Launcher > Resource Utilization**.
2. Select a record from the list view to open the detail page.
3. Review all field values on the **Detail** tab.

---

## 6. Onboarding Wizard Integration

### 6.1 Time Off Types — Include in Utilization

A flag on each Time Off Type record that controls whether time off of that type is counted in utilization calculations.

#### What it does

Each `Krow__Time_Off_Type__c` record has an **Include in Utilization** checkbox. When checked (the default), approved time-off records of this type contribute to **Time-off Hours** (`Krow__Time_off_Hours__c`) on RU records, which is counted in Billable Utilization Including PTO (see 1.5).

#### Who it's for

Administrators configuring which categories of leave (vacation, sick leave, personal days, etc.) should count in Time-off Hours vs. those that should not (e.g., jury duty, bereavement).

#### Why use it

Enables granular control over PTO adjustment — for example, including vacation and sick time in the utilization adjustment while excluding short-term special leave types.

#### How to Configure

1. Navigate to the **Onboarding Wizard** in Klient PSA and proceed to the **Time Off Types** step, or go to **App Launcher > Time Off Types** directly.
2. Open the relevant Time Off Type record.
3. Enable the **Include in Utilization** checkbox for types that should count in Time-off Hours.

### 6.2 Work Schedule — Target Utilization

A target utilization percentage defined on the Work Schedule record that is copied to RU records, providing a benchmark for comparing actual vs. target utilization.

#### What it does

The **Krow__Target_Utilization__c** field on `Krow__Work_Schedule__c` is read during RU record generation and copied to **Krow__Target_Utilization__c** on each RU record. This enables reports and views to display an actual vs. target utilization comparison.

#### Who it's for

Organizations that set utilization targets per role or team (via differentiated work schedules) and want performance tracked against those targets.

#### Why use it

Target utilization provides meaningful context for actual and planned utilization percentages — 75% billable utilization means very different things if the target is 70% vs. 90%.

#### How to Configure

1. Navigate to the **Onboarding Wizard** and proceed to the **Work Schedules** step, or go to **App Launcher > Work Schedules**.
2. Open the relevant Work Schedule record.
3. Set the **Krow__Target_Utilization__c** field to the desired target percentage (e.g., `75` for 75%).
4. Run a recalculation to propagate the updated target to all RU records using this work schedule.

#### Tips

- Different work schedules can have different target utilization values, allowing role-based benchmarks (e.g., senior consultants at 80%, junior consultants at 70%).
- The target is snapshotted at recalculation time — changing the work schedule target does not retroactively update historical RU records unless you run a recalculation.

---

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Resource Utilization Object | Data Model & Calculations | Core pre-calculated utilization record per resource per period |
| 1.2 | Project Assignment Utilization Object | Data Model & Calculations | Per-project breakdown of utilization by assignment |
| 1.3 | Billable Utilization % | Data Model & Calculations | Actual billable hours vs. target hours |
| 1.4 | Non-Billable Utilization % | Data Model & Calculations | Actual non-billable hours vs. target hours |
| 1.5 | Billable Utilization Including PTO | Data Model & Calculations | Billable hours plus time off and holidays vs. target hours |
| 1.6 | Planned Utilization % | Data Model & Calculations | Forward-looking: planned hours vs. target hours |
| 1.7 | Planned Utilization % - Hard | Data Model & Calculations | Planned utilization excluding soft-booked hours |
| 1.8 | Planned Utilization % - w/o Pipeline | Data Model & Calculations | Planned utilization excluding pipeline assignments |
| 1.9 | Scheduled Utilization % | Data Model & Calculations | Task-level scheduled hours vs. target hours |
| 1.10 | Schedule & Planned Availability | Data Model & Calculations | Remaining unbooked hours in a period |
| 1.11 | Weekly vs Monthly Granularity | Data Model & Calculations | Configure RU record time period resolution |
| 1.12 | By-Resource vs By-Project Mode | Data Model & Calculations | Choose resource-centric or project-centric utilization view |
| 2.1 | Work Schedule Integration | Data Inputs & Sources | Work Week Hours and target used in all utilization % |
| 2.2 | Timesheet Actuals | Data Inputs & Sources | Source of billable and non-billable actual hours |
| 2.3 | Project Assignment Schedules | Data Inputs & Sources | Source of planned hours for Planned Utilization |
| 2.4 | Task Assignment Schedules | Data Inputs & Sources | Source of scheduled hours for Scheduled Utilization |
| 2.5 | Time Off Integration | Data Inputs & Sources | Approved time-off hours stored on RU records |
| 2.6 | Holiday Hours | Data Inputs & Sources | Holiday hours from timesheets stored on RU records |
| 2.7 | Soft Booked Hours | Data Inputs & Sources | Tentative assignments included in Planned, excluded from Hard |
| 2.8 | Pipeline Hours | Data Inputs & Sources | Pre-sales assignments included in Planned, excluded from w/o Pipeline |
| 3.1 | Klient Configuration Custom Settings | Configuration & Admin Setup | Central org-wide utilization configuration |
| 3.2 | Disable Resource Utilization Trigger | Configuration & Admin Setup | Pause RU trigger during bulk operations |
| 3.3 | Disable Utilization Display On Timesheet | Configuration & Admin Setup | Hide utilization widget from My Timesheets |
| 3.4 | Disable Planner Utilization View | Configuration & Admin Setup | Hide the planner Utilization view (org, profile or user) |
| 3.5 | Include PTO in Utilization | Configuration & Admin Setup | Count time off in the Resource Planner Utilization view |
| 3.6 | Project-Level Include in Utilization | Configuration & Admin Setup | Control which projects count in utilization |
| 3.7 | Resource-Level Exclude from Utilization | Configuration & Admin Setup | Skip specific resources in org-wide utilization runs |
| 3.8 | Utilization Start/End Dates on Project Resource | Configuration & Admin Setup | Limit the dates a resource's utilization is calculated for |
| 4.1 | ResourceUtilizationScheduler (Partial) | Scheduling & Batch Processing | Daily incremental RU record refresh |
| 4.2 | ResourceUtilizationSchedulerFull (Full) | Scheduling & Batch Processing | Monthly or on-demand delete-and-rebuild of all RU records |
| 4.3 | ProjectAssignmentUtilizationScheduler | Scheduling & Batch Processing | Scheduled PAU record refresh |
| 4.4 | Delete All RU Records | Scheduling & Batch Processing | Delete RU records of non-excluded resources before a clean rebuild |
| 4.5 | Recalculate Utilization for All Resources | Scheduling & Batch Processing | On-demand filtered RU recalculation |
| 4.6 | Recalculate PA Utilization for All Projects | Scheduling & Batch Processing | On-demand PAU recalculation |
| 4.7 | Run Utilization Button | Scheduling & Batch Processing | Recalculate from a Resource Utilization list view |
| 5.1 | My Timesheets Utilization Widget | Views & Reporting | Real-time utilization display on timesheet page |
| 5.2 | Resource Planner Utilization View | Views & Reporting | Real-time utilization overlay in Resource Planner |
| 5.3 | Snap Dashboard Utilization View | Views & Reporting | Coming Soon — utilization in Snap Dashboard |
| 5.4 | Snap Dashboard Heatmap Metric | Views & Reporting | Not yet available — Utilization % metric in the Resource Heatmap |
| 5.5 | Resource Utilization Reports (Pre-built) | Views & Reporting | Out-of-the-box utilization reports from RU records |
| 5.6 | Resource Utilization Record Page | Views & Reporting | Detailed field-level view of a single RU record |
| 6.1 | Time Off Types — Include in Utilization | Onboarding Wizard Integration | Flag which leave types count in Time-off Hours |
| 6.2 | Work Schedule — Target Utilization | Onboarding Wizard Integration | Set utilization targets per work schedule/role |

**Total Sub-features: 43**
