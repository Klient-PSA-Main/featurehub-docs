---
title: "Project Analytics Component - Quick Start Guide"
type: "Help Article"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008WSXKA2"
keywords: "project dashboard, project health at a glance, progress rings, percent complete indicator, hours utilization ring, actual vs budgeted bar, margin rate, project kpis, project subheader analytics, read project metrics, project overview widget, project scorecard"
---

# Project Analytics Component - Quick Start Guide

> Learn how to read and interpret the Project Analytics dashboard to monitor project health, hours utilization, and financial performance at a glance.

*Help Article · [klient-psa-basics-and-objects](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008WSXKA2)*

---

# Project Analytics - Quick Start Guide

Learn how to read and interpret the Project Analytics dashboard to monitor project health, hours utilization, and financial performance at a glance.

## !

## 1. Getting Started

### Access Project Analytics

1. Click the **App Launcher** (grid icon)
2. Search for **Projects**
3. Click to open the Projects list
4. Select any **Project record**
5. Project Analytics displays automatically in the **subheader region**

## 2. Understanding the Metrics

### Reading the Progress Rings

Project Analytics displays two circular progress indicators:

- **% Complete (Green Ring)** — Shows overall project completion percentage
- **% Logged to Estimated Hours (Blue Ring)** — Shows hours utilization compared to estimates

When either ring exceeds 100%, it automatically turns **red** to indicate attention is needed.

### Reviewing Project Information

The **Project Info** box displays:

- **Status** — Current project status with color indicator
- **Type** — Internal or Customer project
- **Billing Type** — The billing method for this project

### Monitoring Hours

The **Project Hours** box shows your hours breakdown:

- **Estimated** — Total estimated hours for the project
- **Logged** — Actual hours recorded (approved timesheets)
- **Scheduled** — Hours scheduled across all tasks
- **Billable** — Hours marked as billable
- **Non-Billable** — Hours marked as non-billable

## 3. Financial Tracking

### Using the Actual vs Budgeted Bar

1. Locate the horizontal progress bar labeled **Actual vs Budgeted**
2. The **left amount** shows your invoiced (actual) revenue
3. The **right amount** shows your expected (budgeted) revenue
4. The bar fills based on percentage of budget consumed
5. Bar turns **red** when actuals exceed budget

### Checking Margin Rate

1. Find the **Margin Rate** display showing a percentage
2. This represents your project profitability
3. Click the **refresh button** (circular arrow icon) to update with latest data

## 4. Key Features

#### Real-Time Data

Metrics update automatically when you refresh the page or when related data changes

#### Visual Alerts

Progress indicators turn red when values exceed 100%, signaling immediate attention

#### Currency Support

Financial values display with proper currency formatting based on project settings

#### Status Colors

Project status displays with color coding matching your organization's Color Mapping

## 5. Quick Reference

| What You See | What It Means |
| --- | --- |
| Green progress ring | **% Complete** — Overall project completion |
| Blue progress ring | **% Logged to Estimated** — Hours utilization |
| Red progress ring | **Over 100%** — Value exceeds estimate, needs attention |
| Horizontal bar (blue) | **On budget** — Actuals within expected revenue |
| Horizontal bar (red) | **Over budget** — Actuals exceed expected revenue |
| Refresh button | **Click to update** — Pulls latest financial data |

## 6. Troubleshooting

### Common Issues

#### Issue: Progress rings show 0%

**Cause:** The source fields (% Complete, Estimated Hours) are empty or zero

**Solution:**

1. Verify the project has values in the **% Complete** field
2. Ensure **Estimated Hours** is populated on the project or tasks
3. Confirm timesheets have been logged and approved

#### Issue: Financial amounts show $0.00

**Cause:** No invoices created or Expected Revenue not set

**Solution:**

1. Check that invoices have been generated for the project
2. Verify **Expected Revenue** field is populated
3. Click the refresh button to pull latest data

#### Issue: Component not visible on Project page

**Cause:** Using a custom record page without the component

**Solution:**

1. Contact your Salesforce Administrator
2. Request the **projectAnalytics** component be added to your page layout

### Related Articles

- [**Feature Reference**](https://klient.force.com/customer/s/article/Project-Analytics-Component---Feature-Reference) — Learn about all available metrics and configuration options
- [**Admin Guide**](https://klient.force.com/customer/s/article/Project-Analytics-Component---Admin-Guide) — Configure hours calculation methods and custom field mapping
