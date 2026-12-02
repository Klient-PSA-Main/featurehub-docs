---
title: "Jira Time Tracker - Feature Reference"
type: "Feature Reference"
feature: "Jira Time Tracker"
category: "Jira"
published: "2026-05-28"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AC1VKAW"
keywords: "jira time tracker reference, klient psa jira features, jira timesheet reference, log time jira salesforce, jira psa time entry features, jira time tracker capabilities"
---

# Jira Time Tracker - Feature Reference

> Complete reference for all Jira Time Tracker capabilities — log time, manage timesheets, handle authentication, and control connections from within Jira issues.

*Feature Reference · [Jira Time Tracker](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AC1VKAW)*

---

Feature Reference

# Jira Time Tracker

Comprehensive documentation for all Jira Time Tracker capabilities, organized by category.

Setup & Authentication

[1.1 Connected App Configuration](#feature-1-1) [1.2 Device Flow Authentication](#feature-1-2) [1.3 Automatic Token Refresh](#feature-1-3) [1.4 Auto-Initiate Device Flow](#feature-1-4) [1.5 Global vs. Per-User Storage](#feature-1-5)

Log Time

[2.1 Project Selection](#feature-2-1) [2.2 Task Selection](#feature-2-2) [2.3 Role Selection](#feature-2-3) [2.4 Date & Hours Entry](#feature-2-4) [2.5 Notes](#feature-2-5) [2.6 Jira Context Auto-Attach](#feature-2-6) [2.7 Pre-Linked Task Population](#feature-2-7)

My Timesheet

[3.1 Weekly View](#feature-3-1) [3.2 Hours Summary Panel](#feature-3-2) [3.3 Entry Cards](#feature-3-3) [3.4 Edit Time Entry](#feature-3-4) [3.5 Delete Time Entry](#feature-3-5) [3.6 Holiday & PTO Entries](#feature-3-6) [3.7 Submit Timesheet](#feature-3-7) [3.8 Recall Timesheet](#feature-3-8) [3.9 Approval Status Badges](#feature-3-9)

Connection Management

[4.1 Disconnect User](#feature-4-1) [4.2 Disconnect from App](#feature-4-2)

---

## 1. Setup & Authentication

### 1.1 Connected App Configuration

The app connects to Salesforce using credentials from a Salesforce Connected App set up by an administrator.

#### What it does

Stores the Salesforce org URL, Client ID, and Client Secret securely in Forge storage, shared across all users in the Jira instance.

#### Who it's for

End users — entered once during first-time setup. Administrators create the Connected App in Salesforce Setup.

#### Why use it

Provides a secure, org-wide connection without requiring each user to maintain their own Salesforce credentials.

#### How to Use It

1. Open the **Klient PSA Time Tracker** panel on any Jira issue
2. Enter the **Salesforce Organization URL**, **Client ID**, and **Client Secret** provided by your administrator
3. Click **Continue to Verification** to proceed to the authentication step

#### Tips

- For sandbox orgs, the URL format is typically `https://yourcompany--sandbox.my.salesforce.com`
- If your administrator has already configured the org credentials, this screen is skipped automatically

### 1.2 Device Flow Authentication

Authenticates each user to Salesforce using OAuth 2.0 Device Flow — a code-based verification that works inside embedded apps like Jira panels.

#### What it does

Generates a short-lived verification code and URL. The user enters the code in Salesforce to grant the app access, and the app exchanges it for access and refresh tokens.

#### Who it's for

All users — required once per Jira user. Subsequent logins use the stored refresh token.

#### Why use it

Enables secure Salesforce authentication without requiring browser redirects, which are not supported in Jira issue panels.

#### How to Use It

1. After entering credentials, the app displays a **verification URL** and a **user code**
2. Click **Open** to open the Salesforce verification page in a new tab
3. Log in to Salesforce if prompted, then enter the displayed code
4. Grant access to the Connected App when prompted
5. Return to Jira and click **Complete Setup**

#### Tips

- Complete verification within the time limit shown (typically 15 minutes)
- Make sure you're logged into the correct Salesforce org before entering the code

### 1.3 Automatic Token Refresh

Silently refreshes expired Salesforce access tokens in the background, keeping the connection active without requiring the user to re-authenticate.

#### What it does

Uses the stored refresh token to obtain a new access token whenever the current one expires.

#### Who it's for

All authenticated users — operates automatically with no user action required.

#### Why use it

Prevents session interruptions during normal use, so users don't need to re-authenticate on every Jira visit.

### 1.4 Auto-Initiate Device Flow

When org-level credentials are already saved but the user's session has expired, the app automatically begins the device flow verification — skipping the credential entry screen.

#### What it does

Detects that global settings (org URL, Client ID, Client Secret) exist and jumps directly to the verification step for returning users.

#### Who it's for

Returning users whose access token has expired or been revoked.

#### Why use it

Reduces friction for re-authentication — users only need to enter a verification code, not re-enter all credentials.

### 1.5 Global vs. Per-User Token Storage

Org credentials (URL, Client ID, Client Secret) are stored once for the entire Jira instance. Each user's access and refresh tokens are stored separately.

#### What it does

Separates shared org configuration from individual user sessions, so admin credentials are set once and each user maintains their own authenticated connection.

#### Who it's for

Administrators (global settings) and all users (per-user sessions).

#### Why use it

Allows disconnecting a single user without affecting others, and allows org credentials to be updated once for everyone.

## 2. Log Time

### 2.1 Project Selection

A searchable dropdown of active Klient PSA projects available to the current user.

#### What it does

Loads all open, non-archived Klient PSA projects from Salesforce. Supports type-ahead search for fast selection in large project lists.

#### Who it's for

All users logging time — project selection is required before an entry can be submitted.

#### Why use it

Ensures time is always logged to a valid, open project, with live data pulled directly from Klient PSA.

#### How to Use It

1. Click the **Project** dropdown in the **Log Time** form
2. Type part of the project name to filter results
3. Select the project from the list

![Feature Reference illustration of the complete Log Time form with all fields including optional Role dropdown and Notes textarea](https://klient.com/wp-content/uploads/2026/05/jira-time-tracker-f1-log-time-full-form.png)

### 2.2 Task Selection

An optional searchable dropdown of open tasks within the selected project.

#### What it does

Loads tasks for the selected project that have time entry open. Leaving this blank logs time at the project level.

#### Who it's for

Users who need to log time against a specific deliverable or work item within a project.

#### Why use it

Provides granular time tracking per task, which improves billing accuracy and project-level reporting in Klient PSA.

### 2.3 Role Selection

An optional dropdown for selecting the resource role to bill time under, available when the selected project has roles configured.

#### What it does

Associates the time entry with a specific role in the project resource plan. Only visible when the project includes role data.

#### Who it's for

Consultants billing under specific roles (e.g., Senior Developer, Project Manager) on role-based projects.

#### Why use it

Supports role-based billing and resource utilization reporting in Klient PSA.

### 2.4 Date & Hours Entry

A date picker and hours field for specifying when and how much time was worked.

#### What it does

The date field defaults to today and can be changed for retroactive entries. The hours field accepts decimal values (e.g., 1.5 for 1 hour 30 minutes).

#### Who it's for

All users — both fields are required to submit a time entry.

#### Why use it

Captures the correct work date and duration for accurate billing periods and timesheet reporting.

### 2.5 Notes

An optional free-text field for adding a description to the time entry.

#### What it does

Attaches a text note to the time entry visible in Klient PSA time reports and on the timesheet entry card.

#### Who it's for

Users who want to provide additional context about what was worked on — useful for client-facing billing narratives.

#### Why use it

Improves billing transparency and supports detailed time reporting for client invoices.

### 2.6 Jira Issue Context Auto-Attach

Every time entry submitted from a Jira issue automatically includes the issue key, summary, URL, and internal ID.

#### What it does

Captures the Jira issue reference at the moment of time entry submission and stores it with the entry in Klient PSA — no manual input required.

#### Who it's for

All users — applies to every time entry logged through the panel.

#### Why use it

Creates a bidirectional link between Jira work items and PSA time entries, enabling project managers to trace billing back to specific Jira issues.

### 2.7 Pre-Linked Task Auto-Population

When a Klient PSA task is linked to the current Jira issue (via the **Jira Task ID** field on the task record), the project and task fields pre-fill automatically.

#### What it does

Detects the Jira issue ID on the **Klient Task** (`Krow__Task__c`) record's **Jira Task ID** (`Krow__Jira_Task_Id__c`) field and pre-fills the Log Time form with the linked project and task.

#### Who it's for

Users working on Jira issues that have been formally linked to Klient PSA tasks by a project manager.

#### Why use it

Eliminates manual project/task selection for linked issues, reducing errors and saving time on high-volume sprints.

#### How to Use It

1. Open a Jira issue that is linked to a Klient PSA task
2. The **Project** and **Task** fields appear pre-filled and read-only
3. Enter **Date** and **Hours**, then click **Log Hours**
4. To change the linked task, enable the **Change Linked Task** toggle — fields become editable

## 3. My Timesheet

### 3.1 Weekly Timesheet View

A weekly calendar view of all time entries, accessible from the **My Timesheet** tab inside the Jira panel.

#### What it does

Displays all time entries for the selected week with a 7-day navigation bar. Click any day to jump to that week.

#### Who it's for

All users who need to review, manage, or submit their time without leaving Jira.

#### Why use it

Provides a complete picture of the week's time capture without opening Klient PSA, making end-of-week review faster.

### 3.2 Hours Summary Panel

A summary banner at the top of the timesheet showing total, billable, and non-billable hours for the selected week.

#### What it does

Aggregates all time entries for the week into three totals: total hours, billable hours, and non-billable hours.

#### Who it's for

Users tracking their billable utilization or ensuring they've met weekly hour targets.

#### Why use it

Gives an at-a-glance check on weekly time capture without needing to open Klient PSA reports.

### 3.3 Entry Cards

Each time entry appears as a card on the timesheet showing project, task, Jira issue reference, billable status, approval status, notes, and action buttons.

#### What it does

Displays key details for each time entry in a compact card format. The Jira issue key and summary are shown on entries logged from a Jira issue.

#### Who it's for

All users reviewing or auditing their timesheet entries.

#### Why use it

Allows quick review of all time entry details — including the originating Jira issue — without opening Klient PSA.

### 3.4 Edit Time Entry

Opens an edit modal to update hours, notes, or billable status on an existing time entry.

#### What it does

Loads the entry's current values into a modal for editing. Changes are saved back to Klient PSA immediately.

#### Who it's for

Users correcting time entry details before or after submission.

#### Why use it

Allows corrections without opening Klient PSA, keeping the workflow inside Jira.

#### How to Use It

1. Locate the entry in the **My Timesheet** tab
2. Click the **Edit** button on the entry card
3. Update **Hours**, **Notes**, or the **Billable** toggle
4. Click **Save**

### 3.5 Delete Time Entry

Permanently removes a time entry after a confirmation step.

#### What it does

Deletes the time entry from Klient PSA after the user confirms the action in a dialog.

#### Who it's for

Users removing duplicate or incorrectly logged entries.

#### Why use it

Keeps the timesheet accurate without requiring access to Klient PSA.

#### How to Use It

1. Locate the entry in the **My Timesheet** tab
2. Click the **Delete** button on the entry card
3. Confirm deletion in the dialog

### 3.6 Holiday & PTO Entries

System-generated entries for holidays and paid time off appear on the timesheet with distinct visual badges but cannot be edited or deleted.

#### What it does

Displays Holiday entries with a purple badge and PTO entries with a cyan badge. These entries are read-only — no Edit or Delete buttons appear.

#### Who it's for

All users — these entries are added automatically by your administrator or payroll system.

#### Why use it

Gives a complete view of the week's time including non-work time, which factors into total and non-billable hours summaries.

### 3.7 Submit Timesheet

Sends the current week's timesheet to the manager for approval.

#### What it does

Changes all **Saved** entries for the week to **Submitted** status and routes them for manager approval in Klient PSA.

#### Who it's for

All users completing their weekly time capture.

#### Why use it

Initiates the approval workflow so time entries can be approved and included in billing and payroll processes.

#### How to Use It

1. Review all entries in the **My Timesheet** tab for the week
2. Click **Submit**
3. Entry statuses change to **Submitted** (shown in blue)

### 3.8 Recall Timesheet

Withdraws a submitted timesheet before it has been approved, returning entries to an editable state.

#### What it does

Changes submitted entries back to a recalled status so corrections can be made before resubmission. The **Recall** button is only visible when your organization has enabled the timesheet recall feature.

#### Who it's for

Users who need to correct a submitted timesheet before manager approval.

#### Why use it

Avoids the need to ask a manager to reject an entry just to make a correction.

### 3.9 Approval Status Badges

Color-coded badges on each entry card indicate the current approval state of the time entry.

#### What it does

Displays one of the following statuses on each entry: **Saved** (gray), **Submitted** (blue), **Approved** (green), **Rejected** (red), **Recalled** (orange), **Re-submitted** (orange).

#### Who it's for

All users tracking the approval state of their time entries.

#### Why use it

Provides immediate visibility into which entries need attention — rejected entries need correction, submitted entries are awaiting approval.

## 4. Connection Management

### 4.1 Disconnect User

Clears the current user's Salesforce session while preserving the shared org credentials.

#### What it does

Removes the user's access token and refresh token from Forge storage. The org URL, Client ID, and Client Secret remain intact for other users.

#### Who it's for

Users who need to switch Salesforce accounts or resolve an authentication issue with their own session.

#### Why use it

Allows a single user to re-authenticate without affecting other users' connections or requiring admin involvement.

### 4.2 Disconnect from App

Removes all stored credentials and settings — org credentials and all user sessions — performing a full reset of the app.

#### What it does

Clears all Forge storage for the app: org URL, Client ID, Client Secret, and all user tokens. All users will need to re-authenticate after this action.

#### Who it's for

Administrators or users performing a full reset — for example, when switching to a different Salesforce org.

#### Why use it

Provides a clean slate when org credentials change or the app needs to be reconfigured for a different Salesforce org.

## Quick Reference Index

| # | Sub-feature | Category | Primary Use |
| --- | --- | --- | --- |
| 1.1 | Connected App Configuration | Setup & Authentication | One-time org connection setup |
| 1.2 | Device Flow Authentication | Setup & Authentication | Per-user Salesforce authentication |
| 1.3 | Automatic Token Refresh | Setup & Authentication | Silent session maintenance |
| 1.4 | Auto-Initiate Device Flow | Setup & Authentication | Streamlined re-authentication |
| 1.5 | Global vs. Per-User Storage | Setup & Authentication | Shared org config + individual sessions |
| 2.1 | Project Selection | Log Time | Choose billing target project |
| 2.2 | Task Selection | Log Time | Log time to specific task |
| 2.3 | Role Selection | Log Time | Log time under resource role |
| 2.4 | Date & Hours Entry | Log Time | Specify when and how much |
| 2.5 | Notes | Log Time | Add billing narrative |
| 2.6 | Jira Context Auto-Attach | Log Time | Link Jira issue to time entry |
| 2.7 | Pre-Linked Task Population | Log Time | Auto-fill from task-issue link |
| 3.1 | Weekly Timesheet View | My Timesheet | Review week's entries |
| 3.2 | Hours Summary Panel | My Timesheet | Check billable totals |
| 3.3 | Entry Cards | My Timesheet | View entry details |
| 3.4 | Edit Time Entry | My Timesheet | Correct existing entries |
| 3.5 | Delete Time Entry | My Timesheet | Remove incorrect entries |
| 3.6 | Holiday & PTO Entries | My Timesheet | View system-managed time |
| 3.7 | Submit Timesheet | My Timesheet | Initiate approval workflow |
| 3.8 | Recall Timesheet | My Timesheet | Withdraw before approval |
| 3.9 | Approval Status Badges | My Timesheet | Track entry approval state |
| 4.1 | Disconnect User | Connection Management | Reset individual session |
| 4.2 | Disconnect from App | Connection Management | Full app reset |

**Total Features: 21**
