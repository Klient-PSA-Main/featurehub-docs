---
title: "Missing Timesheets - Quick Start Guide"
type: "Quick Start Guide"
feature: "Missing Timesheets"
category: "Time & Expense"
published: "2026-02-27"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000094XRKAY"
keywords: "Salesforce missing timesheet notification, PSA timesheet compliance tracking, automated timesheet reminders Salesforce, Klient PSA timesheet management"
---

# Missing Timesheets - Quick Start Guide

*Quick Start Guide · [Missing Timesheets](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000094XRKAY)*

---

Quick Start Guide

# Missing Timesheets

Missing Timesheets lets you identify resources who haven't submitted their timesheets and send them email notifications. This guide walks you through sending notifications, reviewing results, excluding resources, and using the Missing Timesheets tab.

### In This Guide

- [1. Send Your First Missing Timesheet Notification](#task-1)
- [2. Review Notification Results](#task-2)
- [3. Exclude a Resource from Notifications](#task-3)
- [4. Check the Missing Timesheets Tab](#task-4)

---

## 1. Send Your First Missing Timesheet Notification

### Generate Missing Timesheet Notifications

1. Click **Global Actions** (the **+** icon in the top navigation bar)
2. Select **Generate Missing Timesheet Notifications**
3. Select a **Week Start Date** — the date must be a Monday and cannot be in the future
4. Choose a **Time Zone** from the dropdown
5. Optionally, check **Do you want to receive the results by email?** to get a summary of all notified resources
6. Click **Next** to send the notifications

![Generate Missing Timesheet Notifications dialog showing Week Start Date, Time Zone dropdown, and email results checkbox](https://klient.com/wp-content/uploads/2026/07/missing-timesheets-r1-notification-dialog.png)

## 2. Review Notification Results

### View the Notification Summary

1. After clicking **Next**, a success modal displays the names of all notified resources and the total count
2. Click **Finish** to close the dialog
3. If you selected the email option, you will receive a summary email with the full list of recipients

If all resources have already submitted their timesheets for the selected week, the modal displays **"No resources found"** instead of a notification list.

## 3. Exclude a Resource from Notifications

### Prevent a Resource from Receiving Notifications

1. Navigate to the **Project Resource** record you want to exclude
2. Check the **Exclude From Missing Timesheet** (`Krow__Exclude_From_Missing_Timesheet__c`) checkbox
3. Save the record — this resource will no longer receive missing timesheet notifications

You can also set **Total Weekly Expected Hours** (`Krow__Total_Weekly_Expected_Hours__c`) on the Project Resource record to define a custom threshold. Resources are only notified when their submitted hours fall below this value.

## 4. Check the Missing Timesheets Tab

### Search for Missing Timesheets

1. Click the **App Launcher** (grid icon) and open **Klient PSA**
2. Click the **Missing Timesheets** tab
3. Use the search filters to narrow your results:

  - **Start Date** — beginning of the date range to check
  - **End Date** — end of the date range to check
  - **Resource** — filter by a specific resource
  - **Team** — filter by team

4. Click **Search** to run the query
5. Review the results, which are grouped by date range

## Quick Reference

| Action | How |
| --- | --- |
| Send missing timesheet notifications | **Global Actions (+)** > **Generate Missing Timesheet Notifications** |
| Exclude a resource from notifications | Check **Exclude From Missing Timesheet** on the Project Resource record |
| Set custom expected hours | Set **Total Weekly Expected Hours** on the Project Resource record |
| View missing timesheets | **App Launcher** > **Klient PSA** > **Missing Timesheets** tab |

## Troubleshooting

### Common Issues

#### Issue: Cannot select a Week Start Date

**Cause:** The date must be a Monday and cannot be a future date.

**Solution:**

1. Ensure the selected date falls on a Monday
2. Verify the date is not in the future

#### Issue: "No resources found" message

**Cause:** All resources have already submitted timesheets for the selected week.

**Solution:**

1. Verify you selected the correct week
2. Check whether resources have been excluded via the **Exclude From Missing Timesheet** checkbox

#### Issue: A resource is not receiving notifications

**Cause:** The resource may be excluded or may have already met the expected hours threshold.

**Solution:**

1. Open the **Project Resource** record
2. Confirm **Exclude From Missing Timesheet** is unchecked
3. Review the **Total Weekly Expected Hours** value to ensure the threshold is correct
