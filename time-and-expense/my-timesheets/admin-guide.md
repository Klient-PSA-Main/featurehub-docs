---
title: "My Timesheets - Admin Guide"
type: "Admin Guide"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-02-26"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N30000009357KAA"
keywords: "my timesheets admin, timesheet configuration, custom settings, timesheet permissions, approval process, Klient PSA admin"
---

# My Timesheets - Admin Guide

> Setup, configuration, and troubleshooting guide for My Timesheets. Covers permission sets, custom settings hierarchy, toolbar toggles, approval process, and 50+ configuration options.

*Admin Guide · [My Timesheets](README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N30000009357KAA)*

---

Admin Guide

# My Timesheets

Setup, configuration, and troubleshooting guide for Salesforce administrators.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Troubleshooting](#troubleshooting)
- [3. Deployment Checklist](#checklist)

---

## 1. Setup Steps

### Step 1: Assign Permission Sets and Groups

▼

**Why:** Users need access before anything else works. Without the correct permission set group, users cannot access My Timesheets or related timesheet functionality.

Klient PSA ships timesheet access as **permission set groups**, including **Klient User**, **Klient Admin**, **Klient User Read Only**, and **Klient User No Currency**.

1. Navigate to **Setup → Users** and open the user who needs access
2. In the **Permission Set Group Assignments** section, click **Edit Assignments**
3. Select **Klient User** (or **Klient Admin**) under **Available Permission Set Groups**
4. Click **Add** to move it into **Enabled Permission Set Groups**
5. Click **Save**

Individual permission sets can still be assigned directly when you need finer-grained access than a group provides.

![Salesforce Setup Permission Set Groups assignment page with Klient User shown as the selected permission set group under Enabled Permission Set Groups](https://klient.com/wp-content/uploads/2026/07/permission-set-assignment-klient-user.png)

### Step 2: Verify Project Resource Setup

▼

**Why:** An active Project Resource (`Krow__Project_Resources__c`) with the Timesheet User (`Krow__Timesheet_User__c`) checkbox enabled is required to use My Timesheets. Without this, the user cannot access or submit timesheets.

1. Verify that each timesheet user has an active **Project Resource** (`Krow__Project_Resources__c`) record
2. Open the Project Resource record for the user
3. Confirm the **Timesheet User** (`Krow__Timesheet_User__c`) checkbox is set to **TRUE**
4. If the checkbox is not checked, edit the record and enable it

**Important:** If a user does not have an active Project Resource record with Timesheet User (`Krow__Timesheet_User__c`) enabled, they will not be able to access or use My Timesheets.

### Step 3: Configure Timesheet Custom Settings — Hierarchy Overview

▼

**Why:** Understanding the custom settings hierarchy is critical before configuring anything. Misconfiguring the hierarchy can result in settings silently being ignored or overridden.

1. Navigate to **Setup → Custom Settings → Klient Timesheet Configuration (`Krow__Krow_Timesheet_Configuration__c`) → Manage**
2. Review the three configuration levels:

  - **Org-level (Default Organization Level Value):** Defaults that apply to all users in the org
  - **Profile-level:** Overrides org-level defaults for users with a specific profile
  - **User-level:** Overrides both org and profile settings for a specific user

3. To create or edit the org-level defaults, click **New** or **Edit** under Default Organization Level Value
4. To create a profile-level override, click **New** under the profile section and select the desired profile
5. To create a user-level override, click **New** under the user section and select the desired user

**WARNING:** When creating a Profile-level or User-level copy of the custom settings, org-level values are **NOT** automatically copied over. All fields in the new record start **BLANK**. You must carefully review and set every field, or unset values will behave as disabled/false.

![Custom Settings management page for Klient Timesheet Configuration displaying the three hierarchy levels: Default Organization Level Value, Profile overrides, and User overrides](https://klient.com/wp-content/uploads/2026/07/custom-settings-hierarchy-org-profile-user.png)

### Step 4: Configure Toolbar Toggles

▼

**Why:** Five of the eight My Timesheets toolbar toggles are gated by a custom setting — the toggle appears only when its setting is TRUE. The remaining three always appear and are not controlled by a setting.

The following table maps each *gated* toggle to its custom setting on Klient Timesheet Configuration (`Krow__Krow_Timesheet_Configuration__c`). PAS/PAS Component and TAS/TAS Component each share a single field — there is no separate field per component:

| Toolbar Toggle(s) | Custom Setting Field (set TRUE) | Notes |
| --- | --- | --- |
| **Comments Mode** | `Krow__Enable_Comments_Mode_in_My_Timesheet__c` | Controls visibility of the Comments Mode toggle, which enables inline day-by-day notes on timesheet rows. |
| **PAS and PAS Component** | `Krow__Enable_Project_Schedule_On_Timesheet__c` | Both toggles share this same field. Set TRUE to show both. |
| **TAS and TAS Component** | `Krow__Enable_Task_Assignment_Schedule_On_TS__c` | Both toggles share this same field. Set TRUE to show both. |

Set each field to **TRUE** to show the corresponding toggle(s) in the toolbar, or **FALSE** to hide them.

The remaining three toggles — **Hide Weekends**, **Sch vs Bill Log**, and **Calendar** — are **always visible**. No custom setting controls whether they appear. They are per-user view preferences, so each user's choice is remembered for that user and is not an admin-controlled show/hide switch.

Two of the three do have a related custom setting, but it controls *behaviour*, not visibility:

| Toolbar Toggle | What it controls | Related Setting (behaviour, not visibility) |
| --- | --- | --- |
| **Hide Weekends** | Hides the Saturday and Sunday columns in the weekly grid | `Krow__Exclude_Timesheet_Weekends__c` |
| **Sch vs Bill Log** | Switches the grid between Scheduled hours and Billable Logged hours | `Krow__Display_Task_Hours_on_Timesheet__c` |
| **Calendar** | Opens the timesheet calendar view | None — no custom setting |

Because these are stored as user preferences rather than org configuration, changing one user's toggles does not affect anyone else.

![Reference diagram showing each My Timesheets toolbar toggle mapped to its corresponding Klient Timesheet Configuration custom setting field](https://klient.com/wp-content/uploads/2026/07/toolbar-toggle-custom-setting-mapping.png)

### Step 5: Configure Approval Process

▼

**Why:** Routes submitted timesheets to approvers for review. Without an active approval process, submitted timesheets have no review workflow.

1. Navigate to **Setup → Approval Processes**
2. Select the **Timesheet** (`Krow__Timesheet__c`) object
3. Click **Create New Approval Process**
4. Set the entry criteria. Recommended: `Krow__Total_Hours__c` greater than 0 to filter out 0-hour timesheets from the approval queue
5. Configure the approver assignment:

  - **Manager:** Routes to the user's manager
  - **Project Manager:** Routes to the project manager
  - **Specific User:** Routes to a designated approver

6. Set up email alerts for submission and approval/rejection notifications
7. Configure field updates to stamp status on approval or rejection
8. Activate the approval process

![Salesforce Approval Process setup page for the Timesheet Detail object showing entry criteria set to Total Hours greater than zero, a Record Lock submission action, and one approval step](https://klient.com/wp-content/uploads/2026/07/approval-process-configuration-timesheet.png)

### Step 6: Configure Custom Validation Flow

▼

**Why:** Enables custom business rules that run on Submit before approval routing. This allows you to enforce organization-specific validation requirements.

1. Navigate to **Setup → Custom Settings → Klient Timesheet Configuration (`Krow__Krow_Timesheet_Configuration__c`) → Manage**
2. Edit the appropriate hierarchy level (Org, Profile, or User)
3. Set the **Custom Validation Flow** (`Krow__Custom_Validation_Flow__c`) field to the API name of your Flow
4. Save the custom setting

When a user clicks **Submit** on their timesheet, the specified Flow runs before the approval process. The Flow receives timesheet context and returns a pass or fail result.

Your Flow must define the following variables. The names are case-sensitive and must match exactly:

| Direction | Variable | Purpose |
| --- | --- | --- |
| Input | `StartWeekDate` | First day of the timesheet week being submitted |
| Input | `EndWeekDate` | Last day of the timesheet week being submitted |
| Input | `ProjectResourceId` | Record Id of the project resource whose timesheet is being submitted |
| Output | `validated` | Set to TRUE to allow the submission to proceed, or FALSE to block it |
| Output | `timesheetErrorMessage` | Message shown to the user when `validated` is FALSE |

If the Flow returns a failure, the submission is blocked and the user sees an error message. If the Flow returns a pass, the timesheet proceeds to the approval process.

### Step 7: Configure Timesheet Sharing

▼

**Why:** Controls who can view and approve timesheets beyond record ownership. Without sharing, managers and project managers may not have visibility into their team's timesheets.

Configure the following settings on Klient Timesheet Configuration (`Krow__Krow_Timesheet_Configuration__c`):

| Custom Setting Field | Description |
| --- | --- |
| `Krow__Share_Timesheet_with_Manager__c` | Shares the timesheet record with the user's manager |
| `Krow__Share_Timesheet_with_Project_Manager__c` | Shares the timesheet record with the project manager |

These settings use Salesforce OWD sharing reasons:

- **Manager_Sharing__c** — Sharing reason for manager access
- **Project_Manager_Sharing__c** — Sharing reason for project manager access

Set each sharing field to **TRUE** to enable the corresponding sharing behavior.

### Step 8: Configure Field Sets

▼

**Why:** Controls which custom fields appear on the My Timesheets grid and on approval views. Adding fields to the appropriate field set displays them as additional columns.

1. Navigate to **Setup → Object Manager → Timesheet Detail (`Krow__Timesheet_Detail__c`) → Field Sets**
2. Configure the following field sets:

| Field Set | Purpose |
| --- | --- |
| **Timesheet Detail Fieldset** (`Krow__Timesheet_Detail_Fieldset`) | Controls which custom fields appear as columns on the desktop My Timesheets grid. Add your custom fields here. |
| **MassTimeSheetFieldSet** (`Krow__MassTimeSheetFieldSet`) | Controls fields displayed in the Mass Approval view |
| **MassTimeSheetRollupFieldSet** (`Krow__MassTimeSheetRollupFieldSet`) | Controls rollup fields displayed in the Mass Approval view |

**Important:** Fields added to the Timesheet Detail Fieldset (`Krow__Timesheet_Detail_Fieldset`) appear on My Timesheets but do **NOT** appear on Quick Time or Task Side Panel. Those interfaces use their own field configurations.

### Step 9: Configure Resource Picklist

▼

**Why:** Enables managers to view and edit other resources' timesheets directly from My Timesheets, eliminating the need to log in as another user.

Configure the following settings on Klient Timesheet Configuration (`Krow__Krow_Timesheet_Configuration__c`):

| Custom Setting Field | Description |
| --- | --- |
| `Krow__Enable_Project_Manager_Picklist__c` | Enables a resource picklist for project managers to select and view their project resources' timesheets |
| `Krow__Enable_Team_Picklist__c` | Enables a resource picklist for team leads to select and view their team members' timesheets |

**Enable Resource Picklist** is a separate setting, but its API name is `Krow__isManager__c` — not `Krow__Enable_Resource_Picklist__c`. It appears in Setup as **Enable Resource Picklist** and controls the picklist that lets managers and timesheet administrators view and edit other resources' timesheets.

Set each field to **TRUE** to enable the corresponding picklist for the designated role.

### Step 10: Remaining Custom Settings

▼

**Why:** Covers all behavior settings on Klient Timesheet Configuration (`Krow__Krow_Timesheet_Configuration__c`) not addressed in previous steps. These settings fine-tune entry requirements, display options, hour limits, and advanced behaviors.

#### Entry Behavior

These settings control which fields are required or disabled when creating time entries:

| Custom Setting Field | Description |
| --- | --- |
| `Krow__Account_Required__c` | Requires an account to be selected on each time entry |
| `Krow__Project_Required__c` | Requires a project to be selected on each time entry |
| `Krow__Task_Required__c` | Requires a task to be selected on each time entry |
| `Krow__Milestone_Required__c` | Requires a milestone to be selected on each time entry |
| `Krow__Notes_Required__c` | Requires notes/comments on each time entry |
| `Krow__Disable_Account__c` | Hides the account field from the time entry form |
| `Krow__Disable_Project__c` | Hides the project field from the time entry form |
| `Krow__Disable_Task__c` | Hides the task field from the time entry form |
| `Krow__Disable_Milestone__c` | Hides the milestone field from the time entry form |
| `Krow__Disable_Billable_Flag__c` | Hides the billable checkbox from the time entry form |
| `Krow__Disable_Comments__c` | Hides the comments field from the time entry form |
| `Krow__Disable_Completed_Tasks__c` | Prevents completed tasks from appearing in the task picker |
| `Krow__Enable_Multiple_Project_Roles__c` | Allows users to log time under multiple project roles |
| `Krow__Allow_New_Time_Entry_After_Submit__c` | Allows users to add new time entries after the timesheet has been submitted |

#### Display

These settings control how timesheet data is presented in the grid:

| Custom Setting Field | Description |
| --- | --- |
| `Krow__Disable_Utilization_Display_On_Timesheet__c` | Hides the utilization percentage display on the timesheet |
| `Krow__Display_Timesheets_By_Alpha_When_Saved__c` | Sorts saved timesheet rows alphabetically by project/task name |
| `Krow__Collapse_Tasks_On_Timesheet__c` | Collapses task rows by default, requiring users to expand to view details |
| `Krow__Project_Task_Field_Length__c` | Sets the display width for project and task name fields in the grid |
| `Krow__Split_Project_Task_Fields__c` | Displays project and task as separate columns instead of a combined field |

#### Hours Limits

These settings enforce minimum and maximum hour constraints:

| Custom Setting Field | Description |
| --- | --- |
| `Krow__Enable_Max_Hour_Per_Day_Limit__c` | Enables enforcement of a maximum number of hours per day |
| `Krow__Max_Total_Hours__c` | Sets the maximum total hours allowed per timesheet week |
| `Krow__Min_Total_Hours__c` | Sets the minimum total hours required per timesheet week before submission is allowed |

#### Advanced

These settings control specialized behaviors:

| Custom Setting Field | Description |
| --- | --- |
| `Krow__Punch_Time__c` | Enables punch-in/punch-out time tracking mode |
| `Krow__Allow_Punch_Time_Edit__c` | Allows users to manually edit punch time entries after recording |
| `Krow__Run_Auto_Save_Process__c` | Enables automatic saving of timesheet entries at regular intervals |
| `Krow__Override_Invoiced__c` | Allows editing of time entries that have already been invoiced |
| `Krow__Copy_Time_Entries__c` | Enables the Copy From Previous Week functionality |
| `Krow__Include_Holidays_on_Timesheets__c` | Displays holiday entries on the timesheet grid |
| `Krow__Include_PTO_on_Timesheets__c` | Displays PTO (Paid Time Off) entries on the timesheet grid |
| `Krow__Enable_Holiday_Time_Edit__c` | Allows users to edit holiday time entries on their timesheet |
| `Krow__Order_Task_Option_By_Project__c` | Groups tasks in the task picker by their parent project |
| `Krow__Display_Assigned_Tasks_Only__c` | Limits the task picker to only show tasks assigned to the current user |

## 2. Troubleshooting

### Common Issues

#### Issue: "This Project or your Project Assignment is closed for time entry"

**Cause:** The Close Time Entry (`Krow__Close_Time_Entry__c`) flag is set to TRUE at the project, project assignment, or task assignment level. When this flag is enabled, users cannot log time against the associated record.

**Solution:**

1. Open the **Project** (`Krow__Project__c`) record and check the **Close Time Entry** (`Krow__Close_Time_Entry__c`) checkbox
2. If the project-level flag is FALSE, open the **Project Assignment** (`Krow__Project_Assignment__c`) record for the affected user and check the same field
3. If both are FALSE, check the **Task Assignment** (`Krow__Task_Assignment__c`) record for the specific task
4. Uncheck **Close Time Entry** (`Krow__Close_Time_Entry__c`) on the record where it is enabled

#### Issue: Tasks not visible in the task picker

**Cause:** The user's Task Assignment is inactive or the Close Time Entry flag is enabled on the Task Assignment record. Tasks only appear in the picker when the user has an active assignment and time entry is open.

**Solution:**

1. Verify the user has an active **Task Assignment** (`Krow__Task_Assignment__c`) record for the expected task
2. Confirm **Close Time Entry** (`Krow__Close_Time_Entry__c`) is set to **FALSE** on the Task Assignment record
3. Check the task status to ensure it is not marked as completed (if `Krow__Disable_Completed_Tasks__c` is enabled in custom settings)

#### Issue: 0-hour rows entering the approval workflow

**Cause:** The Copy From Previous Week feature creates timesheet rows from the prior week. If a user does not log time on those rows but still submits the timesheet, 0-hour entries enter the approval queue.

**Solution:**

1. Navigate to **Setup → Approval Processes**
2. Edit the approval process for **Timesheet** (`Krow__Timesheet__c`)
3. Add entry criteria: **Total Hours** (`Krow__Total_Hours__c`) greater than 0
4. This ensures only timesheets with logged hours enter the approval workflow

## 3. Deployment Checklist

### Pre-Deployment

- **Permission sets assigned** — Klient User or Klient Admin permission set assigned to all timesheet users
- **Project Resources verified** — Each user has an active Project Resource record with Timesheet User (`Krow__Timesheet_User__c`) enabled
- **Custom settings configured (all 3 levels)** — Org-level defaults set; profile-level and user-level overrides created where needed. All fields reviewed on each level (values do not copy from org level).
- **Approval process active** — Approval process on Timesheet (`Krow__Timesheet__c`) created and activated with appropriate entry criteria and approver assignments
- **Field sets updated** — Custom fields added to Timesheet Detail Fieldset (`Krow__Timesheet_Detail_Fieldset`) and Mass Approval field sets as needed

### Testing

- **Tested in sandbox** — Complete end-to-end testing of timesheet creation, time entry, submission, and approval
- **Verify permissions** — Test with different user profiles to confirm correct access levels and toolbar toggles
- **Verify custom settings hierarchy** — Confirm that profile-level and user-level overrides apply correctly
- **Test approval routing** — Submit timesheets and verify they route to the correct approver
