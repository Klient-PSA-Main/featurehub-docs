---
title: "Timesheet Approval - Admin Guide"
type: "Admin Guide"
feature: "Timesheet Approval"
category: "Time & Expense"
published: "2026-10-05"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000093ZlKAI"
keywords: "timesheet approval, admin guide, timesheet configuration, approval process, split approval, mass approval, timesheet sharing, timesheet validation, time approval, klient configuration, custom settings, field sets, timesheet recall, timesheet approval columns, remove column, scheduled hours, task column, MassTimeSheetSplitFieldSet"
---

# Timesheet Approval - Admin Guide

> Step-by-step admin guide for configuring timesheet approval in Klient PSA, including sharing settings, approval behavior, split-level approval, mass approval columns, and pre-submission validation flows.

*Admin Guide · [Timesheet Approval](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N300000093ZlKAI)*

---

# Timesheet Approval - Admin Guide

This guide walks Salesforce administrators through configuring Timesheet Approval in Klient PSA. You will set up sharing rules, approval behavior, optional split-level approval, mass approval column customization, and pre-submission validation flows.

**Prerequisites:** You must have System Administrator access to Salesforce and familiarity with Klient PSA Custom Settings. Ensure that the Klient PSA managed package is installed and configured.

Step 1: Configure Timesheet Sharing ▼

**Why:** Timesheet sharing controls whether managers and project managers can view and act on timesheets submitted by their team members. Without proper sharing, approvers cannot see or approve the timesheets routed to them.

### Navigate to Timesheet Configuration

1. Go to **Setup > Custom Settings**.
2. Find **Klient Timesheet Configuration** (`Krow__Krow_Timesheet_Configuration__c`) and click **Manage**.
3. Click **Edit** on the organization-level defaults (or the appropriate hierarchy level).

### Enable Sharing Settings

| Setting | API Name | Description |
| --- | --- | --- |
| Share Timesheet with Manager | `Krow__Share_Timesheet_with_Manager__c` | Shares submitted timesheets with the resource's manager, granting them read/write access for approval purposes. |
| Share Timesheet with Project Manager | `Krow__Share_Timesheet_with_Project_Manager__c` | Shares submitted timesheets with the Project Manager of associated projects, enabling PM-based approval workflows. |
| Enable Project Based Timesheet | `Krow__Enable_Project_Based_Timesheet__c` | When enabled, timesheets are organized by project, allowing project-level visibility and approval routing. |

![Salesforce Setup Klient Timesheet Configuration custom setting with Share Timesheet with Manager, Share Timesheet with Project Manager and Enable Project Based Timesheet enabled](https://klient.com/wp-content/uploads/2026/07/timesheet-approval-timesheet-config-approval-settings-scaled.png)

**Tip:** If your organization uses both manager-based and PM-based approval, enable both sharing settings. The Approval Process criteria will determine which approver is assigned.

Step 2: Configure Approval Behavior ▼

**Why:** Approval behavior settings control the rules and constraints around timesheet submission and approval. These settings determine whether users can recall timesheets, approve their own entries, and what validation limits apply to submitted hours.

### Navigate to Timesheet Configuration

1. Go to **Setup > Custom Settings > Klient Timesheet Configuration** (`Krow__Krow_Timesheet_Configuration__c`).
2. Click **Manage**, then **Edit** on the appropriate hierarchy level.

### Approval Behavior Settings

| Setting | API Name | Recommended Value | Description |
| --- | --- | --- | --- |
| Disable Time Approval | `Krow__Disable_Time_Approval__c` | **Unchecked** (false) | This setting must be **unchecked** for the approval process to function. When checked, the **Submit** button is removed from My Timesheets and the mobile timesheet, so timesheets cannot be submitted for approval. |
| Enable Timesheet Recall | `Krow__Enable_Timesheet_Recall__c` | Checked | Shows a **Recall** button on My Timesheets and the mobile timesheet once a timesheet is submitted. Recalling removes the pending approval request and sets the timesheet's **Approval Status** to blank, so the user can correct and resubmit it. Useful when corrections are needed after submission. |
| Allow Timesheet Self Approval | `Krow__Allow_Timesheet_Self_Approval__c` | Per policy | When enabled, users can approve their own timesheets. Typically disabled for compliance, but may be enabled for specific roles or managers. |
| Min Total Hours | `Krow__Min_Total_Hours__c` | Per policy | Minimum total hours required on a timesheet before it can be submitted. Set to 0 to disable the minimum check. |
| Max Total Hours | `Krow__Max_Total_Hours__c` | Per policy | Maximum total hours allowed on a timesheet. Prevents submission if exceeded. Leave blank to disable the maximum check. A value of 0 blocks any timesheet that has hours. |
| Assigned Approver Can Edit Record | `Krow__Assigned_Approver_Can_Edit_Record__c` | Per policy | When enabled, the assigned approver can modify timesheet entries before approving. Useful for managers who need to adjust hours or reclassify entries. |
| Timesheet Message | `Krow__Timesheet_Message__c` | Optional | Custom message displayed to users on the timesheet page. Use this to communicate submission deadlines, approval policies, or other reminders. |

**Important:** The **Disable Time Approval** setting must be **unchecked** (false) for timesheet approval to work. If this setting is checked, the **Submit** button is hidden on My Timesheets and the mobile timesheet, so timesheets cannot be submitted for approval.

Step 3: Configure Split-Level Approval (Optional) ▼

**Why:** Split-level approval allows approvers to review and approve individual timesheet splits (line items per project/task) rather than the entire timesheet at once. This is useful when you want granular control over which portions of a timesheet are approved. It does not change who approves: each timesheet, with all its splits, goes to the approver your approval process assigns. To send different projects to different approvers, use Enable Project Based Timesheet (Krow__Enable_Project_Based_Timesheet__c) so each project gets its own timesheet, and have your approval process assign the timesheet's Project Owner (Krow__Project_Owner__c).

### Enable Split Approval

1. Go to **Setup > Custom Settings > Klient Configuration** (`Krow__Krow_Configuration__c`).
2. Click **Manage**, then **Edit**.
3. Enable the following settings:

| Setting | API Name | Description |
| --- | --- | --- |
| Enable Split Approval Process | `Krow__Enable_Split_Approval_Process__c` | Shows rejected timesheet splits on My Timesheets, with a button to resubmit them. Routing still happens per timesheet. |
| Mass Timesheet Approval By Split | `Krow__Mass_Timesheet_Approval_By_Split__c` | Allows the Mass Timesheet Approval page to display and process approvals at the split level. |

![Salesforce Setup Klient Configuration custom setting with the Enable Split Approval Process and Mass Timesheet Approval By Split checkboxes highlighted and enabled](https://klient.com/wp-content/uploads/2026/07/timesheet-approval-klient-config-split-approval-scaled.png)

**Warning:** The Salesforce Approval Process is defined on the **Timesheet object** (`Krow__Timesheet__c`), not on the split object. This means all splits from the same timesheet are routed to the **same approver**. Split-level approval controls which splits are individually approved or rejected, but the routing is determined at the timesheet level.

**Warning:** When using split-level approval, **custom automations are required** for rejection and resubmission notifications. The standard Approval Process email alerts only fire at the timesheet level. You will need to build custom Flows or Process Builder automations to notify users when individual splits are rejected or need to be resubmitted.

Step 4: Customize Mass Approval Columns (Optional) ▼

**Why:** The Mass Timesheet Approval page displays timesheet data in a table format. By customizing the Field Sets, you control which columns appear on this page, helping approvers see the most relevant information at a glance without navigating to individual records.

### Available Field Sets

Navigate to **Setup > Object Manager** and locate the relevant object to edit its Field Sets.

| Field Set Name | Object | Purpose |
| --- | --- | --- |
| `MassTimeSheetFieldSet` | Timesheet (Krow__Timesheet__c) | Columns displayed for individual timesheet rows on the Mass Approval page. |
| `MassTimeSheetRollupFieldSet` | Timesheet (Krow__Timesheet__c) | Columns displayed in the rollup/summary section of the Mass Approval page. |
| `MassTimeSheetSplitFieldSet` | Timesheet Split (Krow__Timesheet_Split__c) | Columns displayed for individual split rows when split-level approval is enabled. |
| `MassTimeSheetSplitRollupFieldSet` | Timesheet Split (Krow__Timesheet_Split__c) | Columns displayed in the split rollup/summary section when split-level approval is enabled. |

### Editing a Field Set

1. Go to **Setup > Object Manager > [Object Name] > Field Sets**.
2. Click on the Field Set name to edit it.
3. Drag fields from the available fields list into the Field Set.
4. Arrange fields in the desired display order.
5. Click **Save**.

![Salesforce Object Manager field set editor for MassTimeSheetFieldSet on the Timesheet object, showing fields being dragged from Available for the Field Set into In the Field Set](https://klient.com/wp-content/uploads/2026/07/timesheet-approval-field-set-editor-scaled.png)

**Note:** Some columns on the Mass Timesheet Approval page are built into the page and do not come from a field set, so they cannot be removed or reordered. When **Mass Timesheet Approval By Split** is enabled, these are **Date**, **Hours**, **Scheduled Hours**, **Task**, **Status** and **Approver Comment**. **Project** or **Project Resource** also shows, depending on how the page is grouped: grouping by Project hides the Project column, and grouping by Project Resource hides the Project Resource column. The fields in `MassTimeSheetSplitFieldSet` appear between **Task** and **Status**.

**Tip:** When **Mass Timesheet Approval By Split** is enabled, add **Time Off Type** (`Krow__Time_Off_Type__c`) to `MassTimeSheetSplitFieldSet` so approvers can spot time-off entries. It shows the type of the time-off request a split came from and is blank for other splits. The **Is From PTO** (`Krow__Is_From_PTO__c`) and **Is From Holidays** (`Krow__Is_From_Holidays__c`) fields are on Timesheet Detail (`Krow__Timesheet_Detail__c`), so the Mass Timesheet Approval page cannot show them.

Step 5: Configure Pre-Submission Validation Flow (Optional) ▼

**Why:** A pre-submission validation flow allows you to enforce custom business rules before a timesheet can be submitted for approval. This catches errors or policy violations early, reducing rejected timesheets and approval cycle time.

### Create the Autolaunched Flow

1. Go to **Setup > Flows** and create a new **Autolaunched Flow**.
2. Create three input variables with these exact API names: **StartWeekDate** (Date), **EndWeekDate** (Date) and **ProjectResourceId** (Text). Klient PSA passes the week being submitted and the submitting resource.
3. Add your validation logic (e.g., check for missing project assignments, enforce minimum daily hours, verify required fields on splits).
4. Create two output variables: **validated** (Boolean) and **timesheetErrorMessage** (Text). To block the submission, set **validated** to false and put the message for the user in **timesheetErrorMessage**. If **validated** is true or empty, the submission continues.
5. **Save** and **Activate** the flow.

### Register the Flow in Custom Settings

1. Go to **Setup > Custom Settings > Klient Timesheet Configuration** (`Krow__Krow_Timesheet_Configuration__c`).
2. Click **Manage**, then **Edit**.
3. In the **Custom Validation Flow** (`Krow__Custom_Validation_Flow__c`) field, enter the API name of your autolaunched flow.
4. Click **Save**.

**Tip:** Test your validation flow thoroughly in a sandbox before deploying to production. Ensure that error messages are clear and actionable so users understand what needs to be corrected.

## Troubleshooting

### Issue: "Insufficient access rights" error during approval

**Cause:** The user attempting to approve or reject the timesheet is not included in the Approval Process steps, or they do not have the correct permissions.

**Resolution:**

1. Navigate to **Setup > Approval Processes** on the Timesheet object (`Krow__Timesheet__c`).
2. Verify that the approver is listed as an assigned approver in the relevant approval step.
3. Confirm the user has at least Read/Write access to the Timesheet object via their Profile or Permission Set.
4. If using a role-based hierarchy, ensure the approver's role is above the submitter's role in the hierarchy.

### Issue: Manager change breaks approval routing

**Cause:** When a resource's manager changes after a timesheet has already been submitted, the approval request remains routed to the original manager. The new manager does not automatically receive the pending approval.

**Resolution:**

1. The submitter (or an admin) must **recall** the pending timesheet. Ensure **Enable Timesheet Recall** is checked in Klient Timesheet Configuration.
2. Once recalled, the pending approval request is removed and the timesheet's **Approval Status** becomes blank.
3. The submitter must **resubmit** the timesheet. Upon resubmission, the Approval Process re-evaluates the current manager and routes accordingly. Before resubmitting, make sure the **Manager** field on the submitter's user record names an active user. If the submission to the approval process fails, the timesheet can still show **Submitted** with no pending approval request and no error, so check **Approval History** afterwards.

### Issue: Timesheets not entering the approval process

**Cause:** The Approval Process entry criteria or allowed submitters configuration may be restricting which timesheets enter the process.

**Resolution:**

1. Navigate to **Setup > Approval Processes** on the Timesheet object.
2. Check the **Entry Criteria** — ensure the timesheet meets all required conditions.
3. Check the **Allowed Submitters** — verify that the submitting user or their role/profile is included.
4. Confirm that **Disable Time Approval** (`Krow__Disable_Time_Approval__c`) is **unchecked** in Klient Timesheet Configuration.

### Issue: Manager cannot view team timesheets

**Cause:** The **Share Timesheet with Manager** setting is not enabled, or it is not enabled at the correct hierarchy level for the affected data sets.

**Resolution:**

1. Go to **Setup > Custom Settings > Klient Timesheet Configuration**.
2. Verify that **Share Timesheet with Manager** (`Krow__Share_Timesheet_with_Manager__c`) is checked.
3. Check **all hierarchy levels** (Organization Default, Profile-level, User-level) to ensure the setting is not being overridden at a lower level.
4. If the manager was assigned after the timesheet was submitted, the timesheet is still shared with the previous manager, because sharing is granted at submission. Have the submitter recall and resubmit, or click **Manage Sharing** on the timesheet record to share it with the current manager.

## Setup Checklist

| Step | Task | Status |
| --- | --- | --- |
| 1 | Share Timesheet with Manager / Share Timesheet with Project Manager enabled in Klient Timesheet Configuration |  |
| 1 | Enable Project Based Timesheet configured as needed |  |
| 2 | Disable Time Approval is **unchecked** |  |
| 2 | Enable Timesheet Recall configured per policy |  |
| 2 | Allow Timesheet Self Approval, Min/Max Total Hours, Assigned Approver Can Edit Record configured per policy |  |
| 2 | Timesheet Message set (if applicable) |  |
| 3 | Split Approval Process enabled (if using split-level approval) |  |
| 3 | Mass Timesheet Approval By Split enabled (if using split-level approval) |  |
| 3 | Custom rejection/resubmission notifications built (if using split-level approval) |  |
| 4 | Mass Approval Field Sets customized with relevant columns |  |
| 5 | Pre-submission validation Flow created and activated (if applicable) |  |
| 5 | Custom Validation Flow set in Klient Timesheet Configuration (if applicable) |  |

## Related Resources

**Note:** For detailed instructions on configuring a Salesforce Approval Process for timesheets, see **"Configure a Timesheet Approval Process"** under **Klient PSA Basics**. That article covers creating the Approval Process, defining entry criteria, configuring approval steps, and setting up email alerts.
