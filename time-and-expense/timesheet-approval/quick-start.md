---
title: "Timesheet Approval - Quick Start Guide"
type: "Quick Start Guide"
feature: "Timesheet Approval"
category: "Time & Expense"
published: "2026-10-14"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000093bNKAQ"
keywords: "timesheet approval quick start, submit timesheet Salesforce, approve timesheets Klient PSA, mass timesheet approval guide, recall timesheet, resubmit timesheet, timesheet split approval, recalled status, recall timesheet status"
---

# Timesheet Approval - Quick Start Guide

> Get started with Timesheet Approval in Klient PSA. Learn how to submit timesheets for approval, recall submitted entries, and use Mass Approval to efficiently review and approve team timesheets.

*Quick Start Guide · [Timesheet Approval](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000093bNKAQ)*

---

Quick Start Guide

# Timesheet Approval

Timesheet Approval lets team members submit their weekly timesheets for manager review and enables approvers to review, approve, or reject timesheets individually or in bulk. This guide walks you through the core approval workflow in under 5 minutes.

### In This Guide

- [1. Getting Started](#getting-started)
- [2. Basic Usage](#basic-usage)
- [3. Key Features](#key-features)
- [4. Quick Reference](#quick-reference)
- [5. Troubleshooting](#troubleshooting)

---

## 1. Getting Started

### For Submitters: Access My Timesheets

1. Click the **App Launcher** (grid icon)
2. Search for **My Timesheets**
3. Click to open your weekly timesheet view

Your timesheet displays the current week with time entries organized by project and task. The **Submit** button appears at the top of the timesheet when approval is enabled.

### For Approvers: Access Timesheet Approval

1. Click the **App Launcher** (grid icon)
2. Search for **Timesheet Approval**
3. Click to open the Mass Approval interface

The Timesheet Approval tab shows all timesheets submitted by resources you manage, with filters to search by resource, project, date range, and approval status.

## 2. Basic Usage

### Task 1: Submit a Timesheet for Approval

1. Navigate to **App Launcher** > **My Timesheets**
2. Ensure all time entries for the week are complete and accurate
3. Click the **Submit** icon (or the **Submit** label) at the top of the timesheet
4. Confirm the submission when prompted
5. The timesheet status changes to **Submitted** and the entries become read-only

![Klient PSA My Timesheet weekly view with Submitted status badges on each row and the Submit button highlighted in the action bar at the bottom](https://klient.com/wp-content/uploads/2026/07/timesheet-approval-my-timesheet-submit-scaled.png)

### Task 2: Recall a Submitted Timesheet

If you need to make changes after submitting, you can recall the timesheet (when recall is enabled by your administrator).

1. Navigate to **App Launcher** > **My Timesheets**
2. Go to the week that was previously submitted
3. Click the **Recall** icon (or the **Recall** label) at the top of the timesheet
4. The approval request is cancelled, the timesheet status is cleared (blank) and the entries become editable again. The status shows **Recalled** only if your org's approval process sets it when a timesheet is recalled
5. Make your changes, then **Submit** again when ready

### Task 3: Review and Approve Using Mass Approval

1. Navigate to **App Launcher** > **Timesheet Approval**
2. Use the filters to locate timesheets:

  - **Resource** — Select a specific team member or view all
  - **Search By** — Filter by project, account, or task
  - **Approval Status** — Select **Submitted** to see pending approvals
  - **Date Range** — Set the week start and end dates

3. Click **Search** to load matching timesheets
4. Review the timesheet details (hours, project, task, and notes)
5. Select the timesheets to approve by checking their checkboxes
6. Choose **Approved** from the **Set Approval Status** dropdown
7. Click **Apply** to approve the selected timesheets in bulk

![Klient PSA Timesheet Approval page showing resource filter, date range selectors, approval status dropdown, and a list of submitted timesheets with checkboxes for bulk approval](https://klient.com/wp-content/uploads/2026/07/timesheet-approval-mass-approval-interface-scaled.png)

### Task 4: Resubmit After Rejection — Split-Level Only

When Split-Level Approval is enabled (via **Mass Timesheet Approval By Split** and **Enable Split Approval Process**), rejected timesheet splits appear on your My Timesheets page with a resubmit option.

1. Navigate to **App Launcher** > **My Timesheets**
2. Go to the week containing the rejected entries
3. Rejected splits are highlighted with a **Rejected** status indicator
4. Edit the rejected time entry to correct the issue (e.g., update hours, notes, or project/task)
5. Click **Submit** to resubmit the corrected timesheet for approval

![Klient PSA My Timesheets page showing a submitted timesheet with the Recall icon and label visible, allowing the user to recall the submission](https://klient.com/wp-content/uploads/2026/07/timesheet-approval-my-timesheet-recall-scaled.png)

## 3. Key Features

#### Mass Approval

Review and approve multiple timesheets at once using the Timesheet Approval tab. Filter by resource, project, date range, and status to quickly process pending approvals.

#### Split-Level Control

Approve at the timesheet split level for granular control. When enabled, approvers can review individual time entries by project and task rather than entire weekly timesheets.

#### Saved Preferences

Your filter selections and group-by preferences on the Timesheet Approval tab are saved automatically, so you can pick up where you left off each time you return.

#### Recall & Resubmit

Submitters can recall a submitted timesheet to make corrections before it is approved. After making changes, simply resubmit the timesheet for another review cycle.

## 4. Quick Reference

| Action | How |
| --- | --- |
| Submit a timesheet | **My Timesheets** > Click the **Submit** icon/label at the top of the weekly view |
| Recall a submitted timesheet | **My Timesheets** > Click the **Recall** icon/label (visible when timesheet is submitted and recall is enabled) |
| Bulk approve timesheets | **Timesheet Approval** > Filter > **Search** > Select timesheets > Set status to **Approved** > **Apply** |
| Reset filters on Timesheet Approval | **Timesheet Approval** > Click **Reset** to clear all filters and return to default view |

## 5. Troubleshooting

### Common Issues

#### Issue: Submit button is not visible on My Timesheets

**Cause:** The **Disable Time Approval** checkbox is checked on the Krow Timesheet Configuration record, which removes the Submit button from My Timesheets.

**Solution:**

1. Contact your Salesforce administrator
2. Ask them to verify that **Krow__Disable_Time_Approval__c** is **unchecked** on the Krow Timesheet Configuration record
3. Once unchecked, the Submit button will appear on My Timesheets

#### Issue: Cannot recall a submitted timesheet

**Cause:** The **Enable Timesheet Recall** option is not enabled in the Krow Timesheet Configuration, so the Recall button does not appear.

**Solution:**

1. Contact your Salesforce administrator
2. Ask them to check **Krow__Enable_Timesheet_Recall__c** on the Krow Timesheet Configuration record
3. Once enabled, the Recall button will appear on My Timesheets after a timesheet is submitted
