---
title: "Missing Timesheets - Admin Guide"
type: "Admin Guide"
feature: "Missing Timesheets"
category: "Time & Expense"
published: "2026-02-27"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000094Z3KAI"
keywords: "Salesforce missing timesheet notification setup, PSA timesheet compliance configuration, missing timesheet admin guide, Klient PSA timesheet notification permissions"
---

# Missing Timesheets - Admin Guide

*Admin Guide · [Missing Timesheets](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000094Z3KAI)*

---

Admin Guide

# Missing Timesheets

Setup, configuration, and troubleshooting guide for Salesforce administrators.

### In This Guide

- [Section A: Missing Timesheet Notifications](#section-a)
- [Section B: Missing Timesheet Record Generation](#section-b)
- [Permission Configuration](#permissions)
- [Troubleshooting](#troubleshooting)

---

Missing Timesheets has two independent capabilities that can be configured separately:

- **Section A: Notifications** — Send email notifications to resources who have not submitted timesheets.
- **Section B: Record Generation** — Create Missing Timesheet (`Krow__Missing_Timesheet__c`) records for reporting and compliance tracking.

You can enable either or both depending on your organization's needs.

---

## Section A: Missing Timesheet Notifications

### Step A1: Configure Missing Timesheet Summary Recipient

▼

**Why:** The notification process requires a valid Org-Wide Email address. If this field is blank, the process fails with an error: "You don't have Org-Wide Email address set."

1. Navigate to **Setup → Custom Settings → Krow Configuration (Krow__Krow_Configuration__c) → Manage**.
2. Click **Edit** on the default organization-level value (or click **New** if none exists).
3. Set the **Missing Timesheet Summary Recipient (Krow__Missing_Timesheet_Org_Wide_Email_Sender__c)** field to a valid Org-Wide Email address configured in your org.
4. Click **Save**.

**Note:** The email address must already be verified under **Setup → Organization-Wide Email Addresses**. This address appears as the "From" on summary emails sent to the person who triggers the notification.

![Klient Configuration custom setting detail page in Salesforce Setup with the Missing Timesheet Summary Recipient field highlighted and populated with an email address](https://klient.com/wp-content/uploads/2026/07/missing-timesheets-a1-summary-recipient-setting-scaled.png)

### Step A2: Add Global Action to Publisher Layout

▼

**Why:** The Global Action must be added to a Publisher Layout before users can access it from the Global Actions menu in Lightning Experience.

1. Navigate to **Setup → Publisher Layouts**.
2. Click **Edit** on the layout assigned to the users who will trigger notifications.
3. Under **Salesforce Mobile and Lightning Experience Actions**, click **override the predefined actions** if you have not already customized this section.
4. From the palette at the top, drag **Generate Missing Timesheet Notifications** into the **Salesforce Mobile and Lightning Experience Actions** section.
5. Click **Save**.

### Step A3: Assign Permission Sets

▼

**Why:** Access to the Generate Missing Timesheet Notifications action is controlled by a custom permission. Users without the correct permission set will not see the action.

The custom permission **Access to Generate Missing Timesheet Notifications Global Action (Access_to_Generate_Missing_Timesheet_Notifications_Global_Action)** is included by default in the following permission sets:

- **Klient PS1 Admin (Klient_PS1_Admin)**
- **Klient PS2 Admin (Klient_PS2_Admin)**
- **Klient PS3 Admin (Klient_PS3_Admin)**
- **Klient PS4 Admin (Klient_PS4_Admin)**

Tab visibility for Missing Timesheets is configured in:

- **Klient PS3 Admin Tabs (Klient_PS3_Admin_Tabs)** — Visible (tab appears by default)
- **Klient PS4 Admin Tabs (Klient_PS4_Admin_Tabs)** — Available (user can add the tab manually)

Read-only access to Missing Timesheet (`Krow__Missing_Timesheet__c`) records is included in:

- **Klient PS3 User (Klient_PS3_User)**

Assign the appropriate permission sets to users based on their role. Navigate to **Setup → Permission Sets**, select the permission set, click **Manage Assignments**, and add users.

### Step A4: Configure Email Templates (Optional)

▼

**Why:** Klient PSA includes default email templates for missing timesheet notifications. Customize them if you need to match your organization's tone or include additional information.

Three email templates are provided in the **Klient PSA** Email Template folder:

#### 1. Missing Timesheet Notification (Missing_Timesheet_Notification)

Sent to resources who have not submitted any timesheet for the week.

Default subject: `Missing Timesheets for week ending: %%weekEndDate%%`

#### 2. Incomplete Timesheet Notification (Incomplete_Timesheet_Notification)

Sent to resources whose submitted hours are below their required threshold.

Available merge fields include `%%recipientHoursWorked%%` (hours submitted) and `%%recipientRequiredHoursWorked%%` (hours expected).

#### 3. Missing Timesheet Notification to Sender (Missing_Timesheet_Notification_To_Sender)

Summary email sent to the person who triggered the notification process.

Available merge fields include `%%recipientNames%%` (list of notified resources) and `%%recipientCounter%%` (total count of notified resources).

#### Using Custom Templates

To use your own templates instead of the defaults, set the template names in the following fields on **Krow Configuration (Krow__Krow_Configuration__c)**:

- Custom template field for the resource notification
- Custom template field for the incomplete notification
- Custom template field for the sender summary

Leave these fields blank to use the default Klient templates.

### Step A5: Configure Resource Exclusions

▼

**Why:** Contractors, part-time staff, or resources on extended leave should not receive missing timesheet notifications. Use exclusion settings to prevent false notifications.

Two fields on Project Resource (`Krow__Project_Resource__c`) control notification behavior:

#### Exclude from Missing Timesheet (Krow__Exclude_From_Missing_Timesheet__c)

Check this field on a resource's Project Resource record to exclude them entirely from missing timesheet notifications. Useful for contractors or resources who do not track time in Klient PSA.

#### Total Weekly Expected Hours (Krow__Total_Weekly_Expected_Hours__c)

Set a custom weekly hours threshold for the resource. When this field is populated, the notification process uses this value instead of the resource's Work Schedule hours to determine whether a timesheet is incomplete.

Leave this field blank to use the hours defined in the resource's Work Schedule.

### Step A6: Set Up Automated Notifications via Flow (Optional)

▼

**Why:** Automating the notification process eliminates the need for an administrator to manually trigger it each week, ensuring consistent compliance follow-up.

Klient PSA provides an invocable Apex Action called **Missing Timesheet Notifications** that can be called from a Scheduled-Triggered Flow or an Autolaunched Flow.

#### Action Parameters

| Parameter | Required | Description |
| --- | --- | --- |
| **Timezone** | No | Salesforce timezone identifier (e.g., `America/New_York`). When specified, only resources in this timezone receive notifications. Leave blank to notify all resources. |
| **weekStartDate** | Yes | The start date of the week to check for missing timesheets. Use a formula or variable to calculate the appropriate Monday. |

For details on building Scheduled Flows, refer to Salesforce's Flow Builder documentation.

---

## Section B: Missing Timesheet Record Generation

This section is independent from Section A. You can generate Missing Timesheet (`Krow__Missing_Timesheet__c`) records for reporting without configuring notifications, and vice versa.

### Step B1: Run Missing Timesheets Process Manually

▼

**Why:** Running the process manually creates Missing Timesheet (`Krow__Missing_Timesheet__c`) records that can be used in reports and dashboards to track timesheet compliance.

1. Navigate to **Klient Utilities → Missing Timesheets Process**.
2. Click **Run now**.

The process evaluates the previous week and current week based on the day it is run:

- **Weekday (Monday–Friday):** Generates records for the previous week.
- **Weekend (Saturday–Sunday):** Generates records for the current week.

Records are created as **Missing Timesheet (Krow__Missing_Timesheet__c)** objects, which can be included in Salesforce reports and dashboards.

### Step B2: Schedule Automated Record Generation (Optional)

▼

**Why:** Scheduling the process ensures Missing Timesheet records are created automatically each week without manual intervention, keeping your compliance reports up to date.

1. Navigate to **Setup → Apex Classes**.
2. Click **Schedule Apex**.
3. Enter a **Job Name** (e.g., "Weekly Missing Timesheet Generation").
4. Select the Apex Class: **MissingTimesheetScheduler**.
5. Configure the schedule (recommended: weekly on Monday morning).
6. Click **Save**.

**Important:** Each time the scheduled job runs, it deletes and recreates Missing Timesheet (`Krow__Missing_Timesheet__c`) records for the previous and current week only. Historical records beyond this window are not affected.

---

## Permission Configuration

The following table summarizes permission set access for Missing Timesheets functionality:

| Permission Set | Generate Notifications | Tab Visibility | Record Access |
| --- | --- | --- | --- |
| **Klient PS1 Admin (Klient_PS1_Admin)** | Yes (custom permission) | — | Full |
| **Klient PS2 Admin (Klient_PS2_Admin)** | Yes (custom permission) | — | Full |
| **Klient PS3 Admin (Klient_PS3_Admin)** | Yes (custom permission) | — | Full |
| **Klient PS4 Admin (Klient_PS4_Admin)** | Yes (custom permission) | — | Full |
| **Klient PS3 Admin Tabs (Klient_PS3_Admin_Tabs)** | — | Visible (default on) | — |
| **Klient PS4 Admin Tabs (Klient_PS4_Admin_Tabs)** | — | Available (user adds manually) | — |
| **Klient PS3 User (Klient_PS3_User)** | — | — | Read-only |

---

## Troubleshooting

### Common Issues

#### Issue: "You don't have Org-Wide Email address set"

**Cause:** The **Missing Timesheet Summary Recipient (Krow__Missing_Timesheet_Org_Wide_Email_Sender__c)** field in Krow Configuration (`Krow__Krow_Configuration__c`) is blank or contains an invalid email address.

**Solution:**

1. Complete [Step A1](#section-a) to configure a valid Org-Wide Email address in the custom setting.
2. Verify the email address is listed and verified under **Setup → Organization-Wide Email Addresses**.

#### Issue: Global Action not visible to users

**Cause:** The **Generate Missing Timesheet Notifications** action has not been added to the Publisher Layout, or the user does not have the required permission set.

**Solution:**

1. Complete [Step A2](#section-a) to add the action to the Publisher Layout.
2. Verify the user has one of the Admin permission sets listed in [Step A3](#section-a).

#### Issue: Notification shows incorrect hours for a resource

**Cause:** The notification compares *submitted* timesheet hours against the required threshold. If a resource has entered time but not yet submitted it, the hours are not counted.

**Solution:**

1. Confirm that the resource has **submitted** their timesheet, not just entered hours.
2. Check the **Total Weekly Expected Hours (Krow__Total_Weekly_Expected_Hours__c)** field on the resource's Project Resource record to ensure the threshold is correct.

#### Issue: Resources on PTO or holiday receive false notifications

**Cause:** If a resource takes PTO or a holiday for the entire week but has not recorded it through a mechanism that creates submitted timesheet entries, the system may flag them as having a missing timesheet.

**Solution:**

1. Ensure your PTO/holiday process creates submitted timesheet entries for the affected week.
2. Alternatively, check the **Exclude from Missing Timesheet (Krow__Exclude_From_Missing_Timesheet__c)** field on the resource's Project Resource record for resources on extended leave (see [Step A5](#section-a)).

#### Issue: "Unable to send email notifications"

**Cause:** Email Deliverability in your Salesforce org may be restricted, preventing outbound emails from being sent.

**Solution:**

1. Navigate to **Setup → Email → Deliverability**.
2. Verify that **Access level** is set to **All Email** (not "No access" or "System email only").
3. If you are in a sandbox, note that Salesforce sandboxes default to "System email only" — change this to **All Email** for testing.
