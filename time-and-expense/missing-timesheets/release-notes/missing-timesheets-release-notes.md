---
title: "Missing Timesheets - Release Notes"
type: "Release Notes"
feature: "Missing Timesheets"
category: "Time & Expense"
published: "2026-02-27"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000094VpKAI"
keywords: "Salesforce missing timesheet notification, PSA timesheet compliance tracking, automated timesheet reminders Salesforce"
---

# Missing Timesheets - Release Notes

*Release Notes · [Missing Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000094VpKAI)*

---

Release Notes

# Missing Timesheets

Automate timesheet compliance with targeted email notifications and tracking record generation.

#### What's New

Missing Timesheets provides two independent mechanisms for timesheet compliance management. Send automated email reminders to resources who haven't submitted or completed their timesheets, and generate tracking records for reporting and dashboard visibility. Both mechanisms are PTO and holiday aware, ensuring accurate compliance tracking across your organization.

2

Compliance Mechanisms

3

Email Types

1

Validation Dashboard

## Missing Timesheets: Automated Compliance Management

### Missing Timesheets: Notify Resources and Track Compliance in One Solution

**Description:** Missing Timesheets combines two independent mechanisms for managing timesheet compliance. The first mechanism, Missing Timesheet Notifications, sends targeted email reminders to resources who have not submitted timesheets (missing) or who have logged only partial hours (incomplete). A Global Action UI lets administrators select a Week Start Date, Time Zone, and whether to email results. A summary email is sent to the configured administrator. The second mechanism, Missing Timesheet Record Generation, creates `Krow__Missing_Timesheet__c` tracking records that power reports and the Timesheet Validation Dashboard. Records can be generated from Klient Utilities or via scheduled Apex for fully automated compliance tracking.

![Screenshot of the Missing Timesheet Notification dialog showing Week Start Date picker, Time Zone dropdown, and email results checkbox](https://klient.com/wp-content/uploads/2026/07/missing-timesheets-r1-notification-dialog.png)

#### Key Capabilities

#### Automated Email Notifications

Send targeted reminders to resources with missing or incomplete timesheets in one click. Distinguishes between resources who haven't created a timesheet and those with partial hours logged.

#### PTO and Holiday Awareness

Notification calculations automatically account for approved time off and holidays, ensuring resources are only notified when they genuinely have missing or incomplete time entries.

#### Compliance Record Tracking

Generate `Krow__Missing_Timesheet__c` records for reporting and dashboard visibility. View compliance status across your organization through the Timesheet Validation Dashboard.

#### Flow Automation

Invoke notifications from Salesforce Flows using the invocable method for fully automated weekly compliance workflows without manual intervention.

#### Access

Global Actions menu → Generate Missing Timesheet Notifications

#### 🚨 Upgrade Considerations

- Email templates are customizable starting Klient version 50.5.
- The Missing Timesheet Summary Recipient must be configured in Klient Configuration before sending notifications.
- Custom permission required: Access to Generate Missing Timesheet Notifications Global Action.

## Features by Category

### Missing Timesheet Notifications

| Feature | Description |
| --- | --- |
| **Global Action** | Launch Missing Timesheet Notifications from the Global Actions menu with Week Start Date, Time Zone, and email options. |
| **Missing Timesheet Emails** | Notify resources who have not created a timesheet for the selected week. |
| **Incomplete Timesheet Emails** | Notify resources who have a timesheet but have not logged their full expected hours. |
| **Summary Email** | Send a consolidated summary email to the configured administrator listing all missing and incomplete timesheets. |
| **Resource Exclusions** | Exclude specific resources from notifications using the `Krow__Exclude_From_Missing_Timesheet__c` field. |
| **Flow Automation** | Invoke missing timesheet notifications from Salesforce Flows using the invocable method for scheduled automation. |

### Missing Timesheet Tracking

| Feature | Description |
| --- | --- |
| **Record Generation** | Create `Krow__Missing_Timesheet__c` records from Klient Utilities or scheduled Apex for compliance tracking. |
| **Missing Timesheets Tab** | View and manage all generated missing timesheet records from a dedicated tab. |
| **Reports** | Run reports on `Krow__Missing_Timesheet__c` records to identify compliance gaps across the organization. |
| **Timesheet Validation Dashboard** | Monitor timesheet compliance organization-wide with a pre-built dashboard powered by missing timesheet records. |

## Documentation

The following documentation is available for Missing Timesheets:

- [**Quick Start Guide**](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Missing Timesheets&tab=quickstart) — Get started in 5 minutes
- [**Feature Reference Guide**](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Missing Timesheets&tab=reference) — Comprehensive documentation
- [**Admin Guide**](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=Missing Timesheets&tab=admin) — Setup, permissions, and troubleshooting
