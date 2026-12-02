---
title: "Resource Utilization - Feature Spotlight"
type: "Feature Spotlight"
feature: "Resource Utilization"
category: "Resource Management"
published: "2026-10-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009LoQKAU"
keywords: "resource utilization tracking, Salesforce PSA utilization, billable utilization rate, resource capacity planning, PSA resource management, Salesforce resource planner utilization, project staffing utilization software"
---

# Resource Utilization - Feature Spotlight

> Monitor resource utilization rates, billable hours, and team capacity in Klient PSA. Automated weekly and monthly tracking with real-time dashboards and configurable targets.

*Feature Spotlight · [Resource Utilization](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009LoQKAU)*

---

Klient Feature Spotlight

# Resource Utilization: Track Billable Hours, Measure Capacity, and Optimize Team Performance

Monitor billable and non-billable utilization rates, planned capacity, and scheduled hours across your team with automated weekly and monthly records in Klient PSA.

Published on March 11, 2026

Professional services firms depend on utilization data to make staffing decisions, protect margins, and evaluate team performance. When that data lives in spreadsheets or gets assembled manually at month-end, the numbers are always late, often inconsistent, and rarely actionable. By the time a manager spots an under-billing trend, the revenue opportunity has already passed.

Klient PSA automates utilization tracking end-to-end. The system calculates billable, non-billable, planned, and scheduled utilization for every resource on a weekly and monthly basis, stores the results as structured records, and surfaces them in real time through the My Timesheets widget and the Resource Planner. No manual exports, no formula maintenance, and no reconciliation between tools.

Resource managers and finance leads get a single source of truth for utilization data, configured to match the metrics that matter to their firm.

## Know Exactly Where Every Hour Goes

Klient PSA tracks utilization across four dimensions: billable hours logged against client projects, non-billable hours spent on internal work, planned hours from open bookings, and scheduled hours from confirmed assignments. Each dimension is captured separately so managers can see not just total utilization, but how hours are distributed across revenue-generating and non-revenue work.

### Automated Weekly and Monthly Records

A scheduled batch process runs automatically to calculate utilization for each resource. Records are created at both weekly and monthly granularity, so managers can track trends over time without building custom reports. The batch process uses confirmed timesheet data for actuals and booking data for planned and scheduled figures, keeping all four dimensions in sync.

### Billable vs. Non-Billable Breakdown

Each utilization record separates billable from non-billable hours. Billable utilization reflects time logged against client-facing projects marked as billable. Non-billable captures internal meetings, training, overhead, and other work that does not generate revenue. This split makes it straightforward to identify resources who are busy but under-billing, or to spot team-wide patterns in non-billable overhead.

### How Utilization Records Are Created

The utilization calculation follows a consistent process each time the batch runs:

1. **Batch trigger** — The scheduled Apex batch job runs on the configured frequency (weekly, monthly, or both).
2. **Resource selection** — The batch identifies all project resources that aren't flagged with Exclude from Utilization. A linked work schedule sets capacity; if none is configured, the batch falls back to a 40-hour default.
3. **Hour aggregation** — Confirmed timesheet lines are summed for billable and non-billable totals; booking records are summed for planned and scheduled totals.
4. **Capacity calculation** — Available hours are derived from the resource's work schedule, with PTO included or excluded based on configuration.
5. **Record write** — A Krow__Resource_Utilization__c record is created or updated for the resource and period, storing all four utilization dimensions alongside the calculated utilization percentage.

## See Team Capacity at a Glance

Utilization data is accessible from two primary surfaces in Klient PSA: the My Timesheets widget for individual resources and the Resource Planner for managers overseeing team capacity.

### My Timesheets Utilization Widget

The My Timesheets page includes a utilization widget that shows each resource their billable hours, non-billable hours, and utilization percentage for today and the current week. The widget updates in real time as timesheets are submitted and approved, giving resources an accurate running total without needing to run a report or contact their manager.

### Resource Planner Utilization View

Resource managers can switch the Resource Planner to Utilization view to see scheduled utilization percentages for every resource across a selected date range. The view uses color-coded capacity bars to highlight over-allocated and under-utilized resources at a glance, making it practical to rebalance workloads or identify staffing gaps before they affect project delivery.

### Reporting on Utilization Records

Because utilization data is stored as Krow__Resource_Utilization__c records in Salesforce, it is fully reportable using standard Salesforce Reports and Dashboards. Teams can build reports filtered by resource, project, period, or utilization type, and pin dashboards for regular review in leadership meetings or resource planning sessions.

## Key Benefits for Resource Managers and Finance Teams

#### Eliminate Guesswork from Resource Planning

Automated utilization records replace manual spreadsheet tracking. Know exactly who is over-allocated or under-utilized without waiting for end-of-month reports.

#### Protect Margins with Real-Time Billable Tracking

Monitor billable vs. non-billable utilization across the team. Spot under-billing trends early and take corrective action before revenue slips.

#### Configurable to Your Firm's Metrics

Set target utilization per work schedule, choose weekly or monthly granularity, include or exclude PTO, and filter by soft-booked or pipeline hours to match your firm's KPIs.

## Configure Utilization to Match Your Business

Before running utilization batch calculations, administrators configure the settings that determine how Klient PSA defines and measures utilization for your organization.

#### The Traditional Workflow

Without automated utilization tracking, teams typically:

1. Export timesheet data from multiple systems at month-end
2. Manually calculate billable hours per resource in Excel
3. Apply inconsistent definitions of "billable" across managers
4. Distribute reports with no real-time visibility in between
5. Reconcile discrepancies when different sources show different numbers

The result is utilization data that is always late, often inconsistent, and difficult to act on.

#### With Resource Utilization in Klient PSA

The same workflow becomes fully automated:

1. Batch calculations run automatically on the configured schedule
2. Weekly and monthly records are created with consistent definitions
3. Real-time widgets and planner views surface data without extra reports

Managers have a single source of truth for utilization data, updated continuously and accessible to everyone who needs it.

### What Changes

Switching to automated utilization tracking removes the manual effort of compiling data and the risk of errors that comes with it. Resource managers spend less time building reports and more time acting on the information those reports contain.

The transition does not require changing how resources log time. Timesheets work the same way. What changes is how that timesheet data gets aggregated and surfaced: automatically, consistently, and in real time.

For firms that bill by the hour or track utilization as a key performance indicator, Klient PSA's Resource Utilization feature provides the data infrastructure to manage resource performance with confidence. Decisions about staffing, project assignments, and capacity investments can be grounded in accurate, current data rather than best-guess estimates from last month's spreadsheet.

### Screenshots

![Screenshot of the My Timesheets page utilization widget displaying today and this week billable hours, non-billable hours, and utilization percentage](https://klient.com/wp-content/uploads/2026/07/my-timesheets-utilization-widget-billable-hours-scaled.png) ![Screenshot of the Resource Planner showing the Utilization view with scheduled utilization percentage filter and resource capacity bars](https://klient.com/wp-content/uploads/2026/07/resource-planner-utilization-view-toggle-scaled.png)

Resource Utilization Feature Spotlight — Klient PSA

For questions or support, contact your Salesforce Administrator or visit [Klient Support](https://krowsoftware.my.site.com/featurehub/article-viewer?urlName=klient-support)
