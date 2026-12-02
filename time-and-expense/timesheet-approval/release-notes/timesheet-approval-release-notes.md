---
title: "Timesheet Approval - Release Notes"
type: "Release Notes"
feature: "Timesheet Approval"
category: "Time & Expense"
published: "2026-02-27"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000093Y9KAI"
keywords: "Salesforce timesheet approval, mass timesheet approval, PSA approval workflow, timesheet submission, split level approval, approval recall"
---

# Timesheet Approval - Release Notes

> Release notes for Timesheet Approval in Klient PSA. Mass approval tool, split-level approval, configurable workflows, recall and resubmission, PTO integration.

*Release Notes · [Timesheet Approval](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000093Y9KAI)*

---

Time & Expense

# Timesheet Approval

Streamline time tracking reviews with mass approval, split-level granularity, and configurable workflows

**What's New:** Timesheet Approval provides a comprehensive workflow for submitting, reviewing, and approving employee timesheets in Klient PSA. The feature includes a dedicated Mass Timesheet Approval tool for bulk processing, split-level approval for daily granularity, and configurable approval settings to match your organization's review process.

47

Sub-Features

9

Workflow Sections

5+

Custom Settings

## Timesheet Approval: Streamline Time Tracking Reviews

Timesheet Approval in Klient PSA gives project managers and resource managers full control over the time tracking review process. From individual timesheet submission through mass approval, the feature supports flexible approval workflows that scale from small teams to large organizations. Split-level approval allows reviewers to approve or reject individual days rather than entire timesheets, while configurable settings let administrators tailor the approval process to organizational requirements.

![Screenshot of the Timesheet Approval tab with date range filters, resource selection, and timesheet results with approval checkboxes](https://klient.com/wp-content/uploads/2026/07/timesheet-approval-mass-approval-interface-scaled.png)

### Mass Timesheet Approval Tool

A dedicated interface for reviewing and approving multiple timesheets at once. Filter by date range, resource, project, or approval status to quickly find timesheets that need attention. Select individual timesheets or use bulk selection to approve or reject groups in a single action.

### Split-Level Approval

Approve or reject timesheets at the daily level rather than the full weekly timesheet. This provides granular control when only specific days need revision, allowing approved days to proceed while rejected days are returned to the employee for correction.

### Configurable Approval Workflow

Define approval rules using custom settings to control who can approve timesheets, whether approval is required before invoicing, and how the approval hierarchy is structured. Supports project manager approval, resource manager approval, or multi-step approval chains.

### Saved Preferences and Smart Defaults

The Mass Timesheet Approval tool remembers user preferences for filters, column layouts, and sorting. Smart defaults pre-populate date ranges and filter criteria based on the current approval period, reducing repetitive configuration for recurring approval tasks.

![Klient PSA Mass Approval in split mode showing individual daily timesheet split rows with Scheduled Hours and Hold for Billing columns, row selection checkboxes, and the Status filter set to Billable](https://klient.com/wp-content/uploads/2026/07/timesheet-approval-split-approval-billable-filter-scaled.png)

**How to Access:** Navigate to **App Launcher > Timesheet Approval** to open the Mass Approval tool. Employees submit timesheets from **My Timesheets > Submit** using the Submit button on their weekly timesheet.

![Screenshot of the My Timesheets interface showing the Submit and Recall action buttons for timesheet submission workflow](https://klient.com/wp-content/uploads/2026/07/timesheet-approval-my-timesheet-submit-recall-scaled.png)

## Features by Category

### Timesheet Submission

| Feature | Description |
| --- | --- |
| Submit for Approval | Employees submit their weekly timesheet for manager review using the Submit button on the My Timesheets page. Submission locks the timesheet from further editing. |
| Submission Validation | Validates that required fields are populated and time entries meet minimum thresholds before allowing submission. Displays clear error messages when validation fails. |
| Submit Notification | Sends an email notification to the assigned approver when a timesheet is submitted for review, including a direct link to the approval interface. |
| Batch Submission | Allows employees to submit multiple weeks of timesheets at once when catching up on past periods, rather than submitting each week individually. |
| Submission Status Tracking | Displays the current approval status (Draft, Submitted, Approved, Rejected) on the timesheet record and in the My Timesheets list view. |

### Mass Timesheet Approval

| Feature | Description |
| --- | --- |
| Approval Dashboard | Centralized interface displaying all timesheets pending approval with summary information including resource name, total hours, project allocation, and submission date. |
| Date Range Filter | Filter timesheets by a specific date range to focus on the current approval period or review historical submissions. |
| Resource Filter | Filter by individual resources or resource groups to review timesheets for specific team members or departments. |
| Project Filter | Filter timesheets by project to review time entries associated with specific engagements or work streams. |
| Status Filter | Filter by approval status (Submitted, Approved, Rejected) to quickly identify timesheets that still require action. |
| Bulk Approve | Select multiple timesheets using checkboxes and approve them all in a single action, significantly reducing the time required for routine approvals. |
| Bulk Reject | Select multiple timesheets and reject them in a single action with a shared rejection comment explaining why the timesheets need revision. |
| Inline Detail View | Expand a timesheet row to view detailed daily time entries without navigating away from the approval list, enabling quick review before approval. |
| Column Configuration | Customize which columns are displayed in the approval grid, allowing approvers to focus on the information most relevant to their review process. |
| Sort and Group | Sort timesheets by any column and group by resource, project, or status to organize the approval queue in the most efficient order. |
| Approval Comments | Add comments when approving or rejecting timesheets to provide feedback to employees. Comments are visible on the timesheet record and in notification emails. |
| Saved Filter Preferences | Save frequently used filter combinations as defaults so the approval tool opens with the preferred view each time. |

### Individual Approval

| Feature | Description |
| --- | --- |
| Standard Salesforce Approval | Timesheets can also be approved individually through the standard Salesforce approval process on the timesheet record, supporting organizations that prefer record-level approval workflows. |

### Split-Level Approval

| Feature | Description |
| --- | --- |
| Daily Approval Granularity | Approve or reject individual days within a weekly timesheet rather than the entire timesheet, providing precise control over which time entries are accepted. |
| Partial Approval | Approve some days while rejecting others on the same timesheet. Approved days are locked and proceed through the workflow while rejected days return to the employee. |
| Split View Interface | A dedicated view that displays each day of the timesheet as a separate row with individual approve and reject buttons for granular review. |
| Day-Level Comments | Add approval or rejection comments to specific days, providing targeted feedback about which entries need correction and why. |
| Split Status Tracking | Track the approval status of each day independently, with the overall timesheet status reflecting the combined state of all daily entries. |
| Automatic Rollup | When all days in a timesheet are approved individually, the overall timesheet status automatically updates to Approved without requiring a separate full-timesheet approval action. |
| Split Approval Toggle | Administrators can enable or disable split-level approval through custom settings, allowing organizations to choose between full-timesheet and day-level approval granularity. |

### Recall and Resubmission

| Feature | Description |
| --- | --- |
| Recall Submitted Timesheet | Employees can recall a submitted timesheet before it has been approved, returning it to Draft status for editing. The Recall button is available on the My Timesheets page. |
| Edit After Rejection | When a timesheet is rejected, it returns to editable status so the employee can make corrections based on the approver's feedback before resubmitting. |
| Resubmission Workflow | Corrected timesheets follow the same submission and approval workflow as initial submissions, ensuring consistent review for revised entries. |
| Recall Notification | When an employee recalls a submitted timesheet, the assigned approver receives a notification that the timesheet has been withdrawn from the approval queue. |
| Rejection Reason Display | When a timesheet is rejected, the rejection reason and approver comments are displayed prominently on the timesheet record to guide the employee's corrections. |

### Delegated Approval

| Feature | Description |
| --- | --- |
| Approval Delegation | Managers can delegate their timesheet approval authority to another user during absences, ensuring timesheets continue to be processed without delays. |
| Delegation Period | Set a specific date range for the delegation so approval authority automatically returns to the original approver when the delegation period ends. |

### Email Notifications

| Feature | Description |
| --- | --- |
| Submission Notification | Approvers receive an email when a timesheet is submitted for their review, including resource name, period, total hours, and a direct link to the approval tool. |
| Approval Notification | Employees receive an email confirmation when their timesheet is approved, providing visibility into the status of their submitted time. |
| Rejection Notification | Employees receive an email when their timesheet is rejected, including the rejection reason and approver comments to guide corrections before resubmission. |

### PTO/Time-Off Integration

| Feature | Description |
| --- | --- |
| PTO Entries in Approval View | Time-off entries appear alongside project time entries in the approval interface, giving approvers a complete picture of the employee's time allocation for the period. |
| PTO Approval Routing | PTO entries can follow a separate approval route from project time entries when configured, supporting organizations where time-off is approved by a different manager. |
| PTO Balance Validation | When PTO entries are included in a timesheet submission, the system validates remaining PTO balance and warns if the requested time exceeds available balance. |

### Configuration and Admin Setup

| Feature | Description |
| --- | --- |
| Approval Required Setting | Custom setting (Krow__ApprovalRequired__c) that controls whether timesheet approval is required before time entries can be included in invoicing and revenue recognition. |
| Approver Assignment Rules | Configure how approvers are assigned to timesheets: by project manager, resource manager, or a custom approval hierarchy defined in the org. |
| Split Approval Configuration | Enable or disable split-level (daily) approval through custom settings. When disabled, timesheets are approved or rejected as a whole unit. |
| Approval Lock Behavior | Configure whether submitted timesheets are fully locked from editing or allow limited modifications (such as adding notes) while awaiting approval. |
| Notification Settings | Configure which email notifications are sent during the approval workflow, including submission, approval, rejection, and recall notifications. |
| Mass Approval Access Control | Control which users have access to the Mass Timesheet Approval tool through Salesforce permission sets and custom permissions. |
| Approval History Tracking | Maintains a complete audit trail of all approval actions including who approved or rejected, when, and any comments provided, stored on the timesheet record. |

## Documentation

Explore the full documentation suite for Timesheet Approval:

- **Quick Start Guide:** Step-by-step walkthrough of submitting, reviewing, and approving timesheets for the first time
- **Feature Reference:** Detailed documentation of all approval interface components, filters, actions, and status workflows
- **Admin Guide:** Configuration instructions for approval settings, approver assignment rules, notification preferences, and permission setup
