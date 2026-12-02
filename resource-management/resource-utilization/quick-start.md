---
title: "Resource Utilization - Quick Start Guide"
type: "Quick Start Guide"
feature: "Resource Utilization"
category: "Resource Management"
published: "2026-03-12"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009MEDKA2"
keywords: "resource utilization quick start, utilization dashboard, my timesheets utilization, resource planner utilization view"
---

# Resource Utilization - Quick Start Guide

*Quick Start Guide · [Resource Utilization](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009MEDKA2)*

---

Quick Start Guide

# Resource Utilization

Resource Utilization tracks how your time is allocated across billable, non-billable, planned, and scheduled hours. This guide walks you through four ways to view and understand your utilization data in Klient PSA.

### In This Guide

- [1. Understand Your Utilization Dashboard](#task1)
- [2. Check Your Utilization on My Timesheets](#task2)
- [3. View Utilization in the Resource Planner](#task3)
- [4. Run a Utilization Report](#task4)
- [5. Key Features](#key-features)
- [6. Quick Reference](#quick-reference)
- [7. Troubleshooting](#troubleshooting)

---

## 1. Understand Your Utilization Dashboard

### Explore the Resource Utilization List View

1. Click the **App Launcher** (grid icon) and search for **Resource Utilization**
2. Click **Resource Utilization** to open the app
3. Review the list view — each row represents one period (week or month) for one resource
4. Note the key columns:

  - **Start Date** / **End Date** — the period covered by this record
  - **Billable Utilization %** — percentage of working hours spent on billable work
  - **Planned Utilization %** — percentage based on planned (scheduled) hours
  - **Work Week Hours** — total available working hours for the period

5. Click any record to open it and view the full detail, including **Billable Hours**, **Non-Billable Hours**, **Planned Hours**, **Scheduled Hours**, **Holiday Hours**, and **Time-Off Hours**

## 2. Check Your Utilization on My Timesheets

### Use the Utilization Widget

1. Click the **App Launcher** (grid icon) and search for **My Timesheets**
2. Click **My Timesheets** to open the app
3. Locate the **utilization widget** on the page — it displays two sections: **Today** and **This Week**
4. The widget shows the following metrics for each section:

  - **Billable Hours** — hours logged against billable work
  - **Non-Billable Hours** — hours logged against non-billable work
  - **Total Hours** — combined hours logged
  - **Utilization %** — your real-time utilization percentage

![Screenshot of My Timesheets utilization widget displaying today and this week billable hours and utilization percentage](https://klient.com/wp-content/uploads/2026/07/my-timesheets-utilization-widget-billable-hours-scaled.png)

**Note:** The utilization widget calculates in real time from your timesheet entries. Values may differ slightly from **Resource Utilization** records, which are batch-generated on a scheduled basis.

## 3. View Utilization in the Resource Planner

### Switch to the Utilization View

1. Click the **App Launcher** (grid icon) and search for **Resource Planner**
2. Click **Resource Planner** to open the app
3. Click the **Utilization view toggle** (percent icon) to switch from the default allocation view to the utilization view
4. Use the **Scheduled Utilization (%)** filter to find resources above or below a target percentage:

  - Select a comparison operator: **=**, **>**, **<**, **>=**, or **<=**
  - Enter a percentage value to apply the filter

**Note:** The Resource Planner reads directly from assignment schedules — not from **Krow__Resource_Utilization__c** records. Values reflect scheduled allocations in real time.

## 4. Run a Utilization Report

### Access Pre-Built Utilization Reports

1. Click the **Reports** tab in the navigation bar
2. In the report search bar, type **Utilization** to filter available reports
3. Pre-built reports include:

  - **Resource Utilization by Month**
  - **Utilization by Resource**
  - **Utilization Trend by Month**
  - **Billable Utilization by Role**

4. Click any report to open it
5. Use the report filters to narrow results by **resource**, **role**, or **date rangeNote:** These reports read from **Krow__Resource_Utilization__c** records, which are batch-generated. Ensure records have been generated for your target date range before running reports.

## 5. Key Features

#### Automated Tracking

Weekly or monthly utilization records are generated automatically, so your data is always up to date without manual entry.

#### Multiple Metrics

View billable, non-billable, planned, and scheduled utilization all in one place for a complete picture of how time is being used.

#### Real-Time Widget

The utilization widget on My Timesheets shows live billable and total hours for today and this week, calculated directly from timesheet entries.

#### Pre-Built Reports

Ready-to-use utilization reports by month, resource, and role let you analyze trends and identify gaps without building reports from scratch.

## 6. Quick Reference

| Action | How |
| --- | --- |
| View my utilization today | **My Timesheets > Utilization Widget** |
| View team utilization | **Resource Planner > Utilization View** |
| View utilization by month | **Reports > Resource Utilization by Month** |
| View utilization record details | **Resource Utilization > [Record]** |

## 7. Troubleshooting

### Common Issues

#### Issue: Utilization records are missing for a period

**Cause:** Utilization records are batch-generated. If the batch job has not run yet for the period, records will not appear in the list view.

**Solution:**

1. Check whether the period end date has passed — records are typically generated after the period closes
2. Contact your Klient PSA administrator to confirm the batch job schedule or manually trigger generation for the missing period

#### Issue: Utilization % in My Timesheets differs from Resource Utilization records

**Cause:** The My Timesheets widget calculates utilization in real time from timesheet entries, while Resource Utilization records are batch-generated and may reflect a snapshot from a prior run.

**Solution:**

1. Use the My Timesheets widget for current-day or current-week real-time tracking
2. Use Resource Utilization records for historical or period-based reporting

#### Issue: Resource Utilization app is not visible in App Launcher

**Cause:** Your user profile or permission set may not include access to the Resource Utilization app.

**Solution:**

1. Contact your Klient PSA administrator to verify that the correct permission set has been assigned to your user
