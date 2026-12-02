---
title: "Snap Workspace - Feature Reference"
type: "Feature Reference"
feature: "Snap Workspace"
category: "Reports & Analytics"
published: "2026-11-23"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008WXNKA2"
keywords: ""
---

# Snap Workspace - Feature Reference

> Complete documentation of Snap Workspace capabilities for project analytics in Klient PSA. Covers all features, controls, KPIs, and data structures.

*Feature Reference · [Snap Workspace](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008WXNKA2)*

---

Feature Reference

# Snap Workspace

Comprehensive documentation for all Snap Workspace capabilities organized by category.

Snap Management

[1.1 Project Snaps](#feature-1-1) [1.2 Resource Snaps](#feature-1-2) [1.3 Baseline Management](#feature-1-3) [1.4 Snap Protection](#feature-1-4) [1.5 Snap Deletion](#feature-1-5) [1.6 Storage Monitoring](#feature-1-6) [1.7 Project Record Page](#feature-1-7) [1.8 Snap Access by Project](#feature-1-8)

Dashboard Views

[2.1 Multi-Layer View](#feature-2-1) [2.2 Resource Heatmap](#feature-2-2) [2.3 Scheduled vs Logged](#feature-2-3) [2.4 Variance Analysis](#feature-2-4) [2.5 Burndown View](#feature-2-5) [2.6 Prepayment Balance](#feature-2-6)

KPI Dashboard

[3.1 KPI View Modes](#feature-3-1) [3.2 Project Health Score](#feature-3-2) [3.3 SPI](#feature-3-3) [3.4 CPI](#feature-3-4) [3.5 Progress %](#feature-3-5) [3.6 EAC](#feature-3-6) [3.7 ETC](#feature-3-7)

Selection Modes

[4.1 Primary Selection](#feature-4-1) [4.2 Comparison Selection](#feature-4-2) [4.3 Project Aggregation](#feature-4-3) [4.4 Resource Aggregation](#feature-4-4)

Data Filtering

[5.1 Task Filter](#feature-5-1) [5.2 Resource Filter](#feature-5-2) [5.3 Role Filter](#feature-5-3) [5.4 Date Range Filter](#feature-5-4) [5.5 Aggregation](#feature-5-5) [5.6 Practice Filter](#feature-5-6) [5.7 Region Filter](#feature-5-7)

Automation

[6.1 Flow Action](#feature-6-1) [6.2 Apex](#feature-6-2)

Guidance & Onboarding

[7.1 Guided Tour](#feature-7-1) [7.2 Info Hover Tooltips](#feature-7-2) [7.3 Preset Discovery Hint](#feature-7-3)

Presets

[8.1 Saving and Applying](#feature-8-1) [8.2 Remember Project/Resource](#feature-8-2) [8.3 Shared Presets](#feature-8-3)

---

## 1. Snap Management

### 1.1 Project Snaps

![Snap Workspace left panel showing project snaps with radio buttons for primary selection, checkboxes for comparison, baseline indicators and protected snap badges](https://klient.com/wp-content/uploads/2026/08/snap-workspace-snap-list-panel.png)

Capture point-in-time data from a project's task assignments including scheduled and logged hours.

#### What it does

Creates a snapshot of project data by processing task assignments and storing metrics in Daily_Snap__c records for each date in the specified range.

#### Who it's for

Project Managers, PMO Directors, Resource Managers tracking project performance over time.

#### Why use it

Preserve historical project data for trend analysis, variance tracking, and baseline comparisons without affecting live project records.

#### How to Use It

1. Click **New Snap** in the snap list panel
2. Select **Project** as the snap type
3. Search for and select the target project
4. Optionally specify a date range (defaults to project duration)
5. Optionally enter a **Batch ID** for organization
6. Optionally check **Set as Baseline** and enter a name
7. Click **Create** to queue the background job

#### Tips

- The system processes task assignments in the background—large projects may take several minutes
- Use Batch IDs to group related snaps (e.g., "Q4-2025-Review")

### 1.2 Resource Snaps

Capture data for specific project resources across their assignments.

#### What it does

Creates snapshots for one or more resources, capturing their hours, revenue, and cost data across all their project assignments.

#### Who it's for

Resource Managers, Team Leads analyzing individual or team performance metrics.

#### Why use it

Track resource utilization and performance trends independent of specific projects.

#### How to Use It

1. Click **New Snap** in the snap list panel
2. Select **Resource** as the snap type
3. Use the dual listbox to select one or more resources
4. Enter the required **Start Date** and **End Date**
5. Complete optional fields as needed
6. Click **Create**

#### Tips

- Resource snaps require a date range—default is 2 months past to 3 months future
- Select multiple resources to create individual snaps for each in one operation

### 1.3 Baseline Management

Mark reference snapshots for comparison purposes.

#### What it does

Designates a snap as a baseline reference point, enabling variance analysis against the baselined values.

#### Who it's for

Project Managers establishing performance benchmarks at project milestones.

#### Why use it

Track how actual performance deviates from planned values at key project stages.

#### How to Use It

1. Check **Set as Baseline** during snap creation
2. Enter a descriptive **Baseline Name** (required when checkbox is checked)
3. Click **Create** to save the baseline snap

#### Tips

- Baseline snaps display with an indicator in the snap list
- In compact view, baseline snaps are always shown (up to 3 per project)
- You can have multiple baselines per project to mark different milestones

### 1.4 Snap Protection

Prevent accidental deletion of important snapshots.

#### What it does

Applies a protection flag that prevents the snap from being deleted until explicitly removed.

#### Who it's for

Project Managers, Administrators preserving audit records and important baselines.

#### Why use it

Ensure critical historical data is not accidentally removed during cleanup operations.

#### How to Use It

1. Check **Don't Delete** during snap creation, OR
2. Edit an existing snap and enable the protection flag

#### Tips

- Protected snaps display a "Protected" indicator in the snap list
- Clear the flag before attempting deletion if protection is no longer needed

### 1.5 Snap Deletion

Remove snapshots and their associated daily records.

#### What it does

Permanently deletes the Snap__c record and all associated Daily_Snap__c records.

#### Who it's for

Project Managers, Administrators managing storage and removing outdated snapshots.

#### Why use it

Reclaim storage space by removing snapshots that are no longer needed for analysis.

#### How to Use It

1. Click the **trash icon** on the snap card
2. Review the confirmation modal showing the Batch ID
3. Click **Delete** to confirm

#### Tips

- Snap Users can delete only the Snaps they created. Snap Admins can delete any Snap (see 1.8)
- Protected snaps cannot be deleted until protection is removed
- Deletion is synchronous and updates the list immediately

### 1.6 Storage Monitoring

![Snap Workspace Salesforce Data Storage modal showing the usage bar, Org Storage totals for total, used and remaining megabytes, and Snap Records counts with estimated storage](https://klient.com/wp-content/uploads/2026/08/snap-workspace-storage-monitor.png)

Monitor org storage usage with visual indicators.

#### What it does

Displays a battery-style indicator showing remaining org storage with color-coded alerts.

#### Who it's for

Administrators, PMO Directors monitoring storage consumption.

#### Why use it

Proactively manage storage before hitting limits that could prevent snap creation.

#### How to Use It

1. View the **storage indicator** in the top-right corner of the snap list panel
2. Click the indicator to open the **storage details modal**
3. Review total, used, and remaining storage along with snap record counts

#### Tips

- Blue = more than 40% remaining, Yellow = 20-40%, Red = less than 20% (critical)
- The modal shows estimated snap storage usage for capacity planning

### 1.7 Snap Workspace on the Project Record Page

![A Klient Project record page with a Snap Workspace tab selected alongside Details, Project Status, Time and Effort, Financials and Configuration. The panel shows a Project Snaps list scoped to that project with its two Snaps, one selected, and a KPI dashboard showing health, schedule performance, cost performance, progress, and Hours and Revenue cards. No New Snap or delete controls are present.](https://klient.com/wp-content/uploads/2026/09/project-snap-workspace-51-12.png)

View a project's Snap dashboard directly on its record page, without opening the full-screen workspace.

#### What it does

The Snap Workspace component can be placed on the Klient Project record page, typically on its own tab. It shows the Snap dashboard for the project you are viewing, scoped to that project's Snaps only.

#### Who it's for

Project managers, delivery leads and anyone reviewing a single project's progress without needing to manage Snaps.

#### Why use it

Keeps the review in context on the project record, and because the panel cannot delete anything it is safe to open in front of executives or client-facing colleagues.

#### How to Use It

1. An administrator adds the component first: in **Lightning App Builder**, open the Project record page, add a new tab, drag the **Snap Workspace** component onto it, then save and activate the page.
2. Open any Klient Project and select that tab to see the Snap dashboard for that project.
3. If the project has several Snaps, pick one from the list panel. If it has exactly one, it loads on its own and the list panel folds away so the chart uses the full width.

#### Tips

- Snap Admins and Snap Users see **New Snap** on the panel, so they can capture a Snap of the project without leaving the record. The panel has no delete, no storage indicator, no saved views, no guided tour and no Resource tab. Use the full-screen Snap Workspace tab (see 1.1) to manage Snaps.
- A project with no Snaps shows a short "No Project Snaps found" message rather than an empty panel.
- Users without access to Snaps see a short note asking them to contact their administrator, instead of a blank or broken panel.
- Which Snaps each person sees here follows Snap Access by Project (see 1.8). The panel appears only on record pages where it has been added.
- Existing Snaps appear automatically. Nothing needs to be re-created, migrated or re-captured, and no new fields or data are introduced.

### 1.8 Snap Access by Project

Show each person only the Snaps of the projects they work on, and share a project's Snaps with its team in one click.

#### What it does

Once an admin sets Snap sharing to Private, each Project Snap is shared with its project's team: the project owner, the active users on the project's Project Assignments that are not Closed, and the users and groups the project is shared with. Each Resource Snap is shared only with its own resource. The person who created a Snap, and Snap Admins, always see it.

#### Who it's for

Organizations whose Snaps carry hours, revenue and cost that only each project's team should see, and project managers who need a new team member to see the project's Snaps straight away.

#### Why use it

Keeps Snap figures with the people working on each project, in the Snaps tab, reports and the project page, without anyone maintaining sharing by hand.

#### Access levels

- **Klient PSA - Snap Admin** (Klient_PSA_Snap): sees every Snap, creates Snaps and deletes any Snap.
- **Klient PSA - Snap User** (Klient_PSA_Snap_User): sees the Snaps of their own projects on the Snaps tab and the project page, creates Snaps and deletes the ones they created.
- **Klient PSA - Snap Read-Only** (Klient_PSA_Snap_Read_Only): views the Snaps of their own projects on the project page.

#### How access follows the team

- Adding someone to the project with a Project Assignment gives them the project's Snaps within about a minute.
- Setting the assignment's **Status** to **Closed**, or deleting the assignment, removes their access. Inactive users never get access.
- Changing the project owner gives the new owner access.
- Access granted through sharing rules or manual sharing on the project, and a change to a resource's user, is picked up the next time the **Snap Sharing** scheduled job runs.

#### How to Use It

1. Open the Klient Project whose Snaps you want to share with its team.
2. Click **Create Snap Sharing** in the project's actions. Your admin adds this action to the Project page layout.
3. Read the message: "Creating sharing on related Snaps has started. It runs in the background and can take a few minutes." When it finishes, the team can open the project's Snaps.

#### Tips

- While Snap sharing is Public Read/Write, everyone with a Snap permission set sees every Snap, and **Create Snap Sharing** shows "Snap sharing is Public Read/Write, so there is nothing to share."
- "This project has no Snaps." means there is nothing to share yet.
- **Create Snap Sharing** covers the project's Snaps only. Resource Snaps have no project, so they are shared by the scheduled job or by **Recalculate Snap Sharing** in Klient Utilities with no project selected.
- Picking several resources for a Resource Snap creates one Snap per resource, each shared only with its own resource. A Resource Snap that lists several resources is seen only by its creator and Snap Admins.
- Creating a Project Snap needs access to the project; otherwise you see "You do not have access to this project."
- Running it again is safe: nothing changes when access is already right.

## 2. Dashboard Views

### 2.1 Multi-Layer View

Display stacked or layered visualization of hours, revenue, and cost data.

#### What it does

Shows multiple data layers (Estimated, Planned, Scheduled, Logged, Billable, Invoiced) on a single time-series chart with variance and forecast options.

#### Who it's for

Project Managers, Finance Teams analyzing project metrics and trends.

#### Why use it

Visualize relationships between planned vs actual values and identify variances at a glance.

#### How to Use It

1. Click the **Graph icon** (utility:graph) in the dashboard header
2. Toggle individual layers on/off in the Graph Controls panel
3. Use **Line Type** toggle to switch between Line and Area/Smooth rendering
4. Use **Variance** toggle to cycle through Off, Area fill, or Bar chart

#### Tips

- Enable the "Today Line" for a vertical marker at the current date
- Use Forecast layer to see projected future values
- The Milestones layer shows milestone markers on the timeline

### 2.2 Resource Heatmap View

![Snap Workspace resource heatmap showing a colour-coded grid with resources as rows and time periods as columns, alongside the metric and aggregation controls](https://klient.com/wp-content/uploads/2026/08/snap-workspace-resource-heatmap.png)

Display resource allocation as a color-coded grid.

#### What it does

Shows a grid where rows represent resources/tasks/roles and columns represent time periods, with color intensity indicating metric values.

#### Who it's for

Resource Managers, Team Leads identifying allocation patterns and bottlenecks.

#### Why use it

Quickly spot over-allocation, under-utilization, and resource availability gaps.

#### How to Use It

1. Click the **Grid icon** (utility:tile_card_list) in the dashboard header
2. Select **Metric**: Logged Hours, Revenue, or Schedule Variance
3. Select **Aggregation**: Daily, Weekly, or Monthly
4. Select **Group By**: Task, Resource, or Role
5. Click any cell to open a detail chart for that resource and time period

#### Tips

- In light mode, color scales use offset interpolation for visibility — low-value cells display at a minimum 15% saturation instead of near-white
- Zero-value cells display as neutral grey to distinguish them from low-value cells
- Cell borders and legend labels are styled for readability in both light and dark themes

### 2.3 Scheduled vs Logged Comparison View

Side-by-side comparison of scheduled and logged values.

#### What it does

Shows bar charts comparing what was scheduled versus what was actually logged, grouped by task, resource, or role.

#### Who it's for

Project Managers analyzing schedule adherence and identifying discrepancies.

#### Why use it

Identify which tasks or resources are over/under-performing against schedule.

#### How to Use It

1. Click the **Bars icon** (utility:bottom_group_alignment) in the dashboard header
2. Select **Group By**: Task, Resource, or Role
3. Toggle **Scheduled** and **Planned** reference lines as needed

### 2.4 Variance Analysis View

Highlight deviations from baseline or scheduled values.

#### What it does

Shows positive and negative variance with color-coded highlighting for significant deviations from baseline.

#### Who it's for

Project Managers, Finance Teams tracking performance against established baselines.

#### Why use it

Quickly identify where actual performance deviates significantly from planned values.

#### How to Use It

1. Click the **Star icon** (utility:rating) in the dashboard header
2. Ensure a baseline snap exists for the project
3. Review the variance visualization showing deviations

#### Tips

- Requires a baseline snap for baseline comparison mode
- Color coding helps identify significant positive and negative variances

### 2.5 Burndown View

Track remaining work over time.

#### What it does

Shows a burndown chart tracking remaining hours or completion percentage with health-based coloring and ideal burndown reference.

#### Who it's for

Project Managers, Scrum Masters tracking project completion trajectory.

#### Why use it

Visualize whether the project is on track to complete on time based on current velocity.

#### How to Use It

1. Click the **Trend icon** (utility:trending) in the dashboard header
2. Select **View Mode**: Hours or % Complete
3. Toggle **Area Fill** on/off
4. Compare actual burndown against the ideal burndown line

#### Tips

- Line colors indicate health: Green (good), Yellow (warning), Red (danger)
- Completed task bars overlay shows work completion progress
- Reference lines for Scheduled and Planned hours provide context

### 2.6 Prepayment Balance

Track prepaid cash as a standalone balance that runs down as invoices consume it.

#### What it does

Draws prepayment cash as its own line, separate from revenue. The line rises when a prepayment is received and falls as invoices draw it down, showing the balance remaining at any point in the project.

#### Who it's for

Project Managers, Finance Teams tracking prepaid cash against work actually delivered.

#### Why use it

See how much of a customer's prepayment is still available, without prepaid cash inflating the project's revenue figures.

#### How to Use It

1. Select a snap on a project that has prepayments
2. Click **+Prepay** in the Revenue toggle group, alongside **+Miles.** and **+Billing**
3. Left-click to toggle the line on and off; right-click to show it on its own
4. Hover any point to see the balance remaining, the amount received in that period, and the amount applied in that period

#### Tips

- The button is off by default and appears only on projects that have prepayments, so other projects' charts are unaffected
- Prepayment is cash received, not recognised revenue — it never adds into **Logged Revenue** or **Scheduled Revenue**, and is excluded from **Total Logged Revenue** and **Total Scheduled Revenue** on the Snap record
- A dashed **Prepayment Projected (not yet billed)** line appears when prepayments have been requested but not yet invoiced, with **Expected (not yet billed)** and **Projected balance** shown in the tooltip
- Amounts received and amounts applied stay separate in the tooltip even when both land on the same day
- If the visible period starts part-way through the project, the line opens at the balance carried in rather than at zero
- The balance is built from the same figures and rules as **Balance Amount** on the Prepayment record, so the two always agree

## 3. KPI Dashboard

### 3.1 KPI View Modes

![Snap Workspace KPI panel showing the Health Score ring, Schedule Performance Index, Cost Performance Index, Progress percentage and cost forecasts](https://klient.com/wp-content/uploads/2026/03/S2-2.png)

Toggle between different KPI calculation scopes.

#### What it does

Switches KPI calculations between visible chart data, data through current date, or entire snap period.

#### Who it's for

Project Managers, Executives viewing metrics at different time scopes.

#### Why use it

Analyze KPIs for the specific time period relevant to your current analysis needs.

#### How to Use It

1. Select a snap to display the KPI panel
2. Click **Graph** to show KPIs from visible chart data
3. Click **As of Today** to show KPIs through current date
4. Click **All Time** to show KPIs for entire snap period

### 3.2 Project Health Score

Overall project health rating from 0-100.

#### What it does

Calculates a composite health score combining SPI, CPI, milestone risk, and invoice timing factors.

#### Who it's for

Executives, PMO Directors needing quick project status assessment.

#### Why use it

Get an at-a-glance health indicator without analyzing multiple individual metrics.

#### How to Use It

1. View the Health Score in the KPI panel when a snap is selected
2. Interpret the color: Green (80-100 On Track), Yellow (60-79 At Risk), Orange (40-59 Off Track), Red (0-39 Critical)

#### Tips

- Formula: Health = 100 - (1-SPI)*100 - (1-CPI)*100 - milestone_risk - invoice_lag
- The score combines schedule, cost, milestone, and invoicing factors

### 3.3 Schedule Performance Index (SPI)

Measure of schedule efficiency.

#### What it does

Calculates SPI as Logged Hours divided by Scheduled Hours to indicate schedule adherence.

#### Who it's for

Project Managers tracking whether work is progressing as planned.

#### Why use it

Identify schedule slippage early and take corrective action.

#### How to Use It

1. View SPI in the KPI panel
2. Interpret the value: 1.0 = on schedule, >1.0 = ahead, <1.0 = behind

#### Tips

- Formula: SPI = Logged Hours ÷ Scheduled Hours
- Example: SPI of 0.8 means only 80% of scheduled work has been completed

### 3.4 Cost Performance Index (CPI)

Measure of cost efficiency.

#### What it does

Calculates CPI as Scheduled Cost divided by Logged Cost to indicate budget adherence.

#### Who it's for

Project Managers, Finance Teams tracking budget performance.

#### Why use it

Identify budget overruns early and forecast final project cost.

#### How to Use It

1. View CPI in the KPI panel
2. Interpret the value: 1.0 = on budget, >1.0 = under budget, <1.0 = over budget

#### Tips

- Formula: CPI = Scheduled Cost ÷ Logged Cost
- Example: CPI of 0.9 means the project is spending 10% more than scheduled

### 3.5 Progress Percentage

Percentage of scheduled hours completed.

#### What it does

Calculates progress as (Logged Hours / Scheduled Hours) * 100.

#### Who it's for

Project Managers tracking overall project completion.

#### Why use it

Quick view of how much of the scheduled work has been logged.

#### How to Use It

1. View the Progress percentage in the KPI panel
2. Compare against expected progress based on project timeline

### 3.6 Estimate at Completion (EAC)

Forecasted total project cost.

#### What it does

Calculates EAC as Scheduled Cost divided by CPI to forecast final project cost based on current performance.

#### Who it's for

Project Managers, Finance Teams forecasting project financials.

#### Why use it

Predict whether the project will finish within budget based on current trends.

#### How to Use It

1. View EAC in the KPI panel
2. Compare against the original budget to assess variance

#### Tips

- Example: If Scheduled Cost is $100,000 and CPI is 0.8, EAC = $125,000

### 3.7 Estimate to Complete (ETC)

Remaining cost to complete the project.

#### What it does

Calculates ETC as EAC minus Logged Cost to show remaining budget needed.

#### Who it's for

Project Managers, Finance Teams planning remaining expenditure.

#### Why use it

Plan cash flow and resource allocation for project completion.

#### How to Use It

1. View ETC in the KPI panel
2. Use for budget planning and forecasting

#### Tips

- Example: If EAC is $125,000 and Logged Cost is $50,000, ETC = $75,000

## 4. Selection Modes

### 4.1 Primary Snap Selection

Select a single snap for full dashboard display.

#### What it does

Uses radio button selection to load one snap as the primary view with full KPI panel and chart.

#### Who it's for

All users viewing detailed snap analytics.

#### Why use it

Focus on a single snap's complete data set with all metrics and visualizations.

#### How to Use It

1. Click the **radio button** on a snap card (not the checkbox)
2. The dashboard loads with KPIs and chart for that snap
3. Only one primary snap can be selected at a time

#### Tips

- Without a primary snap, the dashboard shows: "Pick a Snap on the left to start visualizing your project"
- Primary selection is mutually exclusive between project and resource tabs

### 4.2 Comparison Snap Selection

Overlay multiple snaps on the chart for comparison.

#### What it does

Uses checkbox selection to overlay up to 6 additional snaps on the primary chart, each with a unique color.

#### Who it's for

Project Managers comparing snapshots across time periods or baselines.

#### Why use it

Visualize trends and changes between different snapshot periods.

#### How to Use It

1. First select a primary snap using the radio button
2. Check the **checkbox** on additional snaps to add comparison overlays
3. Toggle individual layers for each comparison snap in the Graph Controls panel

#### Tips

- Colors assigned: Blue, Orange, Teal, Gray, Dark Orange, Green
- Warning appears when the 6-snap comparison limit is reached
- When only one project is selected, the system skips redundant aggregation — comparison overlays display directly without a duplicate aggregate line
- Comparison data is filtered by record type to ensure accurate metrics that match primary snap values

### 4.3 Project Aggregation

Combine data across multiple projects.

#### What it does

Aggregates snap data from multiple projects into a combined dashboard view.

#### Who it's for

PMO Directors, Portfolio Managers viewing combined metrics across related projects.

#### Why use it

Get portfolio-level insights without manually combining data.

#### How to Use It

1. Check the **project checkbox** for multiple projects
2. For each checked project, select which snap to include via radio button
3. The dashboard shows cumulative data across selected projects

#### Tips

- Auto-selects the latest snap when a project is checked
- Mutually exclusive with resource aggregation

### 4.4 Resource Aggregation

Combine data across multiple resources.

#### What it does

Aggregates snap data from multiple resources into a combined dashboard view.

#### Who it's for

Resource Managers, Team Leads viewing combined team metrics.

#### Why use it

Analyze team performance across multiple resources in one view.

#### How to Use It

1. Switch to the Resources tab
2. Check the **resource checkbox** for multiple resources
3. For each checked resource, select which snap to include
4. The dashboard shows cumulative data across selected resources

#### Tips

- Auto-selects the latest snap when a resource is checked
- Mutually exclusive with project aggregation

## 5. Data Filtering

### 5.1 Task Filter

![Snap Workspace filter panel showing Task, Resource and Role dual listboxes with items in the Selected column, plus Practices, Regions, Resource Practices and Resource Regions](https://klient.com/wp-content/uploads/2026/08/snap-workspace-filter-panel-active.png)

Filter chart data by selected tasks.

#### What it does

Uses a dual listbox to include only selected tasks in chart calculations and visualization.

#### Who it's for

Project Managers analyzing specific task groups or phases.

#### Why use it

Focus analysis on specific tasks without creating separate snaps.

#### How to Use It

1. Open the **Filter panel** dropdown
2. Use the **Task filter** dual listbox to select specific tasks
3. Move tasks between Available and Selected columns

### 5.2 Resource Filter

Filter chart data by selected resources.

#### What it does

Uses a dual listbox to include only selected resources in chart calculations and visualization.

#### Who it's for

Resource Managers, Team Leads analyzing specific team members.

#### Why use it

Focus analysis on specific resources within a project snap.

#### How to Use It

1. Open the **Filter panel** dropdown
2. Use the **Resource filter** dual listbox to select specific resources
3. Move resources between Available and Selected columns

### 5.3 Role Filter

Filter chart data by selected roles.

#### What it does

Uses a dual listbox to include only selected roles in chart calculations and visualization.

#### Who it's for

Resource Managers analyzing role-based allocation patterns.

#### Why use it

Analyze metrics for specific role categories (e.g., Developers, Consultants).

#### How to Use It

1. Open the **Filter panel** dropdown
2. Use the **Role filter** dual listbox to select specific roles
3. Move roles between Available and Selected columns

### 5.4 Date Range Filter

Filter data to a specific time period.

#### What it does

Limits which Daily_Snap__c records are included in calculations based on date range presets or custom dates.

#### Who it's for

All users focusing on specific time periods.

#### Why use it

Analyze specific periods (quarters, sprints, phases) without filtering noise from other time periods.

#### How to Use It

1. Click the **date range dropdown** in the header
2. Select a preset: Last 7/30/90/180/365 days, or All time
3. Or enter custom **Start Date** and **End Date**

### 5.5 Aggregation

Control how data points are grouped on the time axis.

#### What it does

Groups daily data into Daily, Weekly, or Monthly aggregations for smoother trend visualization.

#### Who it's for

All users adjusting chart granularity.

#### Why use it

Reduce visual noise for long time periods or see detail for short periods.

#### How to Use It

1. Select **Aggregation** option: Daily, Weekly, or Monthly
2. The chart automatically re-renders with grouped data points

#### Tips

- Use Daily for detailed short-term analysis
- Use Weekly or Monthly for trend analysis over longer periods

### 5.6 Practice Filter

Filter chart data by project practice or resource practice.

#### What it does

Uses dual listboxes to filter snap data by the practice assigned to the project or resource at the time the snap was created.

#### Who it's for

Practice Managers, PMO Directors analyzing practice-level performance across projects.

#### Why use it

Isolate metrics for a specific practice to see aggregated performance data without creating separate snaps per practice.

#### How to Use It

1. Open the **Filter panel** dropdown
2. Use the **Practices** dual listbox to select project-level practices
3. Use the **Resource Practices** dual listbox to select resource-level practices
4. Move items between Available and Selected columns

#### Tips

- Practice values are captured from the project and resource records at snap creation time
- Snaps created before this capability was available will not have practice data and won't appear in the filter options
- Project practices and resource practices are independent filters — you can use one or both

### 5.7 Region Filter

Filter chart data by project region or resource region.

#### What it does

Uses dual listboxes to filter snap data by the region assigned to the project or resource at the time the snap was created.

#### Who it's for

Regional Managers, PMO Directors analyzing region-level performance across projects.

#### Why use it

Isolate metrics for a specific region to compare regional performance and resource allocation patterns.

#### How to Use It

1. Open the **Filter panel** dropdown
2. Use the **Regions** dual listbox to select project-level regions
3. Use the **Resource Regions** dual listbox to select resource-level regions
4. Move items between Available and Selected columns

#### Tips

- Region values are captured from the project and resource records at snap creation time
- Snaps created before this capability was available will not have region data and won't appear in the filter options
- Combine with Practice filters for precise practice-within-region analysis

## 6. Automation

### 6.1 Flow Action

Automate snap creation using Salesforce Flows or Apex.

#### What it does

Provides an invocable action (Create Daily Snaps) that can be called from Flows or Apex to create project or resource snaps programmatically.

#### Who it's for

Salesforce Administrators, developers automating recurring snap creation workflows.

#### Why use it

Schedule automatic snap creation for multiple projects or resources without manual intervention, ensuring consistent historical data capture.

#### How to Use It

1. In Flow Builder, add an **Action** element
2. Search for **Create Daily Snaps**
3. Provide **Project IDs** for project snaps, or **Resource IDs** for resource snaps (one or the other is required)
4. Optionally set **Individual Snaps Per Project** to create a separate snap record for each project
5. Optionally set **Include Project Assignment** and **Don't Delete** parameters

#### Tips

- Pass all project or resource IDs in a single action call — the system handles batching internally to avoid governor limits
- When **Individual Snaps Per Project** is enabled, each project gets its own Krow__Snap__c record instead of sharing one
- Resource snaps capture data across all project assignments for the specified resources
- For automation using Flows, refer to Salesforce's Flow Builder documentation

### 6.2 Apex

Create snaps from your own Apex code with the same Create Daily Snaps action.

#### What it does

Calls the Create Daily Snaps action from Apex through the global class Krow.SnapService, with the same inputs as the Flow action.

#### Who it's for

Developers who create snaps from Apex: a trigger, a batch job or a scheduled job.

#### Why use it

Create snaps inside Apex automation you already run, for example a scheduled job that already selects the projects to capture.

#### How to Use It

1. Create a **Krow.SnapService.CreateRequest** and set **projectIds** for project snaps, or **resourceIds** for resource snaps (one or the other is required)
2. Optionally set **individualSnapsPerProject**, **includeProjectAssignments** and **dontDelete**, the same options as the Flow action
3. Call **Krow.SnapService.createDailySnapsFromFlow** with a list of requests
4. Read each **Krow.SnapService.CreateResult**: **isSuccess**, **jobId** and **errorMessage**

```
Krow.SnapService.CreateRequest req = new Krow.SnapService.CreateRequest();
req.projectIds = new List<Id>{ projectId };
req.individualSnapsPerProject = true;
List<Krow.SnapService.CreateResult> results =
Krow.SnapService.createDailySnapsFromFlow(new List<Krow.SnapService.CreateRequest>{ req });
if (!results[0].isSuccess) {
System.debug(results[0].errorMessage);
}
```

#### Tips

- The snaps are created in a queued job: **jobId** identifies it, and the snap records appear when that job finishes, not when the call returns
- The method name ends in FromFlow because the same method backs the Flow action; it works the same from Apex

## 7. Guidance & Onboarding

### 7.1 Guided Tour

A seven-step walkthrough that spotlights each area of the Snap Workspace in turn.

#### What it does

Guides you through the workspace one area at a time. Each step dims the rest of the screen, spotlights the control it describes and points a caret at it, covering the Snap list, the KPI Dashboard, the chart views, the personalize and share controls, the data layers and the in-graph controls.

#### Who it's for

Anyone opening the Snap Workspace for the first time, and experienced users who want a refresher on a part of the workspace they have not used.

#### Why use it

The workspace toolbar is almost entirely icon-only buttons. The tour names each area and explains what it is for, so you can start reading Snap data without hunting through the interface.

#### How to Use It

1. Open **Snap Workspace**. On your first visit the tour opens on the welcome step, *Welcome to the Snap Workspace*
2. Click **Next**. The second step, *Start with a Snap*, spotlights the Snap list on the left. **Next** stays disabled and the card shows *Pick or create a Snap to continue* until you select a Snap
3. Select a Snap from the list, or click **New Snap** to capture one. The tour continues through the remaining steps as the dashboard renders
4. Use **Back** and **Next** to move between steps. The counter beside the buttons shows your position, for example *3 of 7*
5. Click **Finish** on the last step, or the close control in the corner of the card, to close the tour
6. To stop the tour opening on future visits, tick **Don't show this tour again** before you close it
7. To replay the tour at any time, click the **?** help button in the group above the chart

#### Tips

- Closing the tour stops it permanently only when **Don't show this tour again** is ticked — otherwise it opens again on your next visit
- The setting is stored per user, so ticking the box affects only your own view
- The page stays fully interactive while the tour is open. You can select Snaps, scroll and resize the window, and the tour card follows its target
- Steps three onward describe controls that exist only once a Snap is loaded, which is why the second step waits for your selection

### 7.2 Info Hover Tooltips

Short descriptions that appear when you hover an icon-only button.

#### What it does

Shows a short explanation of what a button does when you hover it, covering the icon-only buttons in the workspace header, the control bar above the chart and the in-graph controls layered on the chart itself.

#### Who it's for

All Snap Workspace users, particularly anyone using a control they have not used before.

#### Why use it

Identify a control without clicking it, so you can find the view or toggle you want without changing what is on screen.

#### How to Use It

1. Move the pointer over any icon-only button. The description appears beside it and disappears when you move away
2. In the workspace header, descriptions cover the storage indicator, **Clear Selections**, the compact-view toggle, **Refresh**, **New Snap** and the panel collapse control
3. Above the chart, they cover the six view icons — Multi-Layer, Resource Heatmap, Scheduled vs Logged, Utilization Rate, Variance Analysis and Burndown — plus fullscreen, light and dark mode, PNG export and the **?** help button
4. On the chart itself, they cover the in-graph controls such as the Today line, forecast, data labels, milestones and the resource FTE overlay

#### Tips

- Descriptions appear on hover only, so none stays on screen after you click a button
- Near the right edge of the screen a description opens to the left of its button so it stays fully visible
- The dense data-layer toggles in Multi-Layer view keep their own longer descriptions, which name the metric each layer plots
- The **?** icons on the Schedule Performance and Cost Performance cards are separate controls — click them to see the formula behind each metric

### 7.3 Preset Discovery Hint

A one-time hint that points out the preset control the first time you open the workspace.

#### What it does

Opens a small card anchored to the preset control in the panel header, explaining that the view you have set up can be saved and reopened later.

#### Who it's for

Anyone opening Snap Workspace for the first time, or who has not yet saved a preset.

#### Why use it

The preset control is one icon in a row of icons. The hint makes it findable without hunting through the header.

#### How to Use It

1. Open Snap Workspace. The hint appears beside the preset control in the panel header
2. Read the hint, then close it to carry on working
3. To stop it opening again, tick **Don't show again** before you close it

#### Tips

- The setting is stored per user, so dismissing the hint affects only your own view
- Hover descriptions on the preset control are suppressed while the hint is open, so the two never cover each other

## 8. Presets

### 8.1 Saving and Applying Presets

Save the way the workspace is currently set up as a named preset, then bring it back in one click.

#### What it does

Stores the current chart view, date range and aggregation, filters, data-layer toggles, KPI settings and light or dark mode as a named preset, and restores all of them together when the preset is applied.

#### Who it's for

Anyone who returns to the same arrangement of the workspace regularly — a weekly delivery review, a monthly cost check, a portfolio roll-up.

#### Why use it

Rebuilding the same view by hand every time costs several clicks across the chart, filter and KPI controls. A preset reduces that to one.

#### How to Use It

1. Set up the workspace the way you want it — chart view, date range, filters, layers and KPI settings
2. Click the preset control, the eye icon in the panel header between **Full View** and **Refresh**
3. Choose **Save As**, give the preset a name, and save it
4. To reopen a saved view, click the preset control and pick the preset from the list
5. To store later changes against the preset you already have open, choose **Save**
6. Use **Rename** or **Delete** from the same menu to manage a preset you own

![Snap Workspace panel header with the preset control shown green and its menu open, listing Save, Save As, Rename, Share and Delete above the saved presets Weekly Delivery Review and Monthly Cost Check, with the Logged Hours resource heatmap for Jenny Red, Kanta Jade and Roxanne Green behind](https://klient.com/wp-content/uploads/2026/10/snap-workspace-f6-preset-menu-open.png)

#### Tips

- The preset control changes colour to show its state: blue when no preset is applied, green when one is applied and matches what is on screen, red when the view has unsaved changes
- Applying a preset also makes it your default, so the same view loads the next time you open the workspace. There is one default per user
- Hover the preset control to see which preset is applied, whether it was shared with you, and whether it has unsaved changes
- If a preset refers to a project, resource or Snap that has since been deleted, the rest of the saved view still applies

### 8.2 Remember Project/Resource

Controls whether a preset pins the selected project or resource, or saves the view options alone.

#### What it does

Adds a **Remember Project/Resource** choice when a preset is saved. Ticked, the preset stores the current Snap selection and restores it on apply. Cleared, the preset stores only the view options and leaves whatever is selected untouched.

#### Who it's for

Users who want one saved layout they can apply across many projects, as well as users who want a preset tied to one specific project or resource.

#### Why use it

A layout worth saving is often worth reusing everywhere. Leaving the selection out turns a preset into a reusable lens rather than a bookmark for a single record.

#### How to Use It

1. Click the preset control and choose **Save As**
2. Enter a name. The **Remember Project/Resource** checkbox sits below the name field and is cleared by default
3. Tick it to store the current project or resource selection with the preset
4. Leave it cleared to save the view options only, so applying the preset keeps whatever you have selected at the time

![Snap Workspace Save Preset As dialog with the Preset Name field containing Portfolio Roll-up and the Remember Project/Resource checkbox below it shown unticked, which is its default state, alongside Cancel and Save buttons](https://klient.com/wp-content/uploads/2026/10/snap-workspace-f7-save-preset-as-remember-selection.png)

#### Tips

- A plain **Save** keeps whichever setting the preset already has, so you do not have to reconfirm the choice each time
- On a view-only preset, changing the selected project or resource does not mark the preset as having unsaved changes, because the selection is not part of what it stores
- Presets saved before this option existed keep their stored selection and continue to restore it, so they behave exactly as they did before

### 8.3 Shared Presets

Share a saved view with teammates so a team can work from the same arrangement.

#### What it does

Grants named colleagues read access to a preset you own. They can apply it and save their own copy, while you keep sole control of the original.

#### Who it's for

Delivery leads and PMO teams who want everyone reviewing the same projects through the same lens.

#### Why use it

When a team agrees on how a review should look, sharing the preset removes the need to describe the setup and have each person rebuild it.

#### How to Use It

1. Click the preset control and select the preset you own
2. Choose **Share** from the preset menu
3. Add the people you want to share the preset with, and save
4. Recipients find the preset in their own preset list and apply it like any other

#### Tips

- A preset shared with you is marked read-only. **Rename** and **Delete** are unavailable, and the hover description notes that it is shared
- To adapt a shared preset, apply it and then use **Save As** to keep your own copy, which you own outright
- Sharing is managed per preset, so you can share one saved view with a team and keep the rest private

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Project Snaps | Snap Management | Create point-in-time project snapshots |
| 1.2 | Resource Snaps | Snap Management | Create resource-focused snapshots |
| 1.3 | Baseline Management | Snap Management | Mark reference snapshots for comparison |
| 1.4 | Snap Protection | Snap Management | Prevent accidental deletion |
| 1.5 | Snap Deletion | Snap Management | Remove snapshots and associated records |
| 1.6 | Storage Monitoring | Snap Management | Monitor org storage usage |
| 1.7 | Snap Workspace on the Project Record Page | Snap Management | View a project's Snaps in context |
| 1.8 | Snap Access by Project | Snap Management | Limit Snaps to each project's team |
| 2.1 | Multi-Layer View | Dashboard Views | Layered hours/revenue/cost visualization |
| 2.2 | Resource Heatmap | Dashboard Views | Color-coded allocation grid |
| 2.3 | Scheduled vs Logged | Dashboard Views | Side-by-side comparison |
| 2.4 | Variance Analysis | Dashboard Views | Deviation from baseline |
| 2.5 | Burndown View | Dashboard Views | Remaining work tracking |
| 2.6 | Prepayment Balance | Dashboard Views | Track prepaid cash and remaining balance |
| 3.1 | KPI View Modes | KPI Dashboard | Toggle KPI calculation scope |
| 3.2 | Project Health Score | KPI Dashboard | Overall project health rating |
| 3.3 | SPI | KPI Dashboard | Schedule performance measurement |
| 3.4 | CPI | KPI Dashboard | Cost performance measurement |
| 3.5 | Progress % | KPI Dashboard | Completion percentage |
| 3.6 | EAC | KPI Dashboard | Forecasted total cost |
| 3.7 | ETC | KPI Dashboard | Remaining cost to complete |
| 4.1 | Primary Selection | Selection Modes | Single snap dashboard display |
| 4.2 | Comparison Selection | Selection Modes | Multi-snap overlay comparison |
| 4.3 | Project Aggregation | Selection Modes | Combined multi-project view |
| 4.4 | Resource Aggregation | Selection Modes | Combined multi-resource view |
| 5.1 | Task Filter | Data Filtering | Filter by task |
| 5.2 | Resource Filter | Data Filtering | Filter by resource |
| 5.3 | Role Filter | Data Filtering | Filter by role |
| 5.4 | Date Range Filter | Data Filtering | Filter by time period |
| 5.5 | Aggregation | Data Filtering | Group data by time interval |
| 5.6 | Practice Filter | Data Filtering | Filter by project/resource practice |
| 5.7 | Region Filter | Data Filtering | Filter by project/resource region |
| 6.1 | Flow Action | Automation | Automate snap creation via Flows/Apex |
| 7.1 | Guided Tour | Guidance & Onboarding | Seven-step walkthrough of the workspace |
| 7.2 | Info Hover Tooltips | Guidance & Onboarding | Identify icon-only buttons on hover |
| 7.3 | Preset Discovery Hint | Guidance & Onboarding | One-time hint pointing at the preset control |
| 8.1 | Saving and Applying Presets | Presets | Save the current view and reopen it in one click |
| 8.2 | Remember Project/Resource | Presets | Choose whether a preset pins the selected record |
| 8.3 | Shared Presets | Presets | Share a saved view read-only with teammates |

**Total Features: 38**
