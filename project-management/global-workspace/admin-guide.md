---
title: "Global Workspace - Admin Guide"
type: "Admin Guide"
feature: "Global Workspace"
category: "Project Management"
published: "2026-10-14"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009LV3KAM"
keywords: "Global Workspace, admin guide, Klient PSA, setup, configuration, permission sets, field sets, troubleshooting"
---

# Global Workspace - Admin Guide

> Setup, configuration, and troubleshooting guide for the Global Workspace in Klient PSA. Covers permission sets, custom settings, field set configuration, and common issues.

*Admin Guide · [Global Workspace](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009LV3KAM)*

---

Admin Guide

# Global Workspace

Setup, configuration, and troubleshooting guide for Salesforce administrators.

### In This Guide

- 1. Setup Steps
- 2. Troubleshooting
- 3. Deployment Checklist

---

## 1. Setup Steps

Step 1: Assign Permission Sets ▼

**Why:** Users need the appropriate Klient Permission Set Group to see the Global Workspace tab and access its functionality.

1. Navigate to **Setup → Permission Set Groups**.
2. Locate the Klient Permission Set Groups (**Klient PS1** through **Klient PS4**). Each group includes an *Admin Tabs* and a *Default Tabs* permission set:

  - **Admin Tabs:** Grants full configuration access, including Global Workspace administration.
  - **Default Tabs:** Grants standard user access to Global Workspace and other Klient tabs.

3. Click the appropriate Permission Set Group for the user's role.
4. Click **Manage Assignments → Add Assignments**.
5. Select the users who need Global Workspace access and click **Assign**.

Step 2: Configure Gantt Columns Custom Setting ▼

**Why:** The Gantt Columns setting controls the default column display behavior for all users in Global Workspace, determining which columns are visible when the page first loads.

1. Navigate to **Setup → Custom Settings**.
2. Find **Klient User Configuration** and click **Manage**.
3. Click **Edit** on the organization-level default (or create a new entry for specific users/profiles).
4. Locate the **Gantt Columns** field.
5. Enter the API names of the fields you want displayed as default columns, separated by commas (e.g., `Krow__Status__c,Krow__Start_Date__c,Krow__End_Date__c`).
6. Click **Save**.

**Tip:** Organization-level defaults apply to all users. You can create user-level or profile-level overrides for specific teams that need different default columns.

Step 3: Configure GWorkspace_Project_Columns Field Set ▼

**Why:** This field set defines which project columns are available when users right-click on column headers to customize their view. Over 100 fields are available, including project metrics, status indicators, and financial data.

1. Navigate to **Setup → Object Manager → Krow__Project__c → Field Sets**.
2. Click **GWorkspace_Project_Columns** to open the field set editor.
3. Drag fields from the available fields list into the field set to make them available as column options.
4. Remove any fields you do not want users to access from the column picker.
5. Click **Save**.

![Screenshot of Salesforce Setup showing GWorkspace_Project_Columns field set editor on Krow__Project__c object](https://klient.com/wp-content/uploads/2026/08/global-workspace-gworkspace-project-columns-field-set-scaled.png)

**Tip:** Include commonly requested fields such as `Krow__Status__c`, `Krow__Health__c`, `Krow__Budget__c`, and `Krow__Percent_Complete__c` to give users flexibility in their workspace views.

Step 4: Configure Grid Columns Field Set on Klient Task ▼

**Why:** This field set controls which task columns appear when users expand project rows in Global Workspace, allowing them to see task-level detail inline.

1. Navigate to **Setup → Object Manager → Krow__Task__c → Field Sets**.
2. Click **Grid Columns** to open the field set editor.
3. Drag fields from the available fields list into the field set to define which task columns display when a project row is expanded.
4. Remove any fields you do not want visible in the expanded task grid.
5. Click **Save**.

**Tip:** Common task fields to include are `Krow__Assigned_To__c`, `Krow__Status__c`, `Krow__Start_Date__c`, `Krow__End_Date__c`, and `Krow__Percent_Complete__c`.

## 2. Troubleshooting

### Issue: Global Workspace Shows Only One Project

**Symptom:** A user reports that Global Workspace displays only a single project instead of their full project list.

**Cause:** The user has drilled down into a specific project and the view is persisting that drill-down state across sessions.

**Resolution:**

1. Look for a **back arrow** (←) at the top-left of the Global Workspace view.
2. Click the back arrow to return to the full project list.
3. If the back arrow is not visible, instruct the user to refresh the browser and navigate to Global Workspace again from the Klient tab bar.

### Issue: My Projects Filter Not Showing Expected Projects

**Symptom:** A user selects the "My Projects" filter but does not see all the projects they expect.

**Cause:** The "My Projects" filter requires that the user is either the **Project Owner** or has an active **Project Assignment** (Krow__Project_Assignment__c) record on the project.

**Resolution:**

1. Confirm the user is set as the **Owner** on the Krow__Project__c record, *or*
2. Create a **Project Assignment** record linking the user to the project:

  - Navigate to the project record.
  - Go to the **Project Assignments** related list.
  - Click **New** and assign the user as a project member.

3. Have the user refresh Global Workspace to see the updated list.

### Issue: Templates Appearing in Project List

**Symptom:** Project templates are showing up alongside active projects in Global Workspace.

**Cause:** Global Workspace does not have a built-in toggle to exclude template projects from the list.

**Resolution:**

1. Use the **custom filter** functionality in Global Workspace to exclude templates.
2. Create a filter condition on the `Krow__Is_Template__c` field set to **false** (or equivalent template indicator field on your org).
3. Save the filter so it persists for future sessions.

### Issue: Workspace Task Load Threshold Setting Has No Effect

**Symptom:** An admin previously configured the **Workspace Task Load Threshold** field on the Krow Configuration custom setting and expects it to still control how projects load.

**Cause:** Global Workspace now always loads large projects in automatically sized batches, with retry if a batch is too large — this no longer depends on a task-count threshold.

**Resolution:**

1. No action is required. The `Workspace_Task_Load_Threshold__c` field remains on the Krow Configuration custom setting for backward compatibility but no longer affects loading behavior.
2. The field can be left as-is or cleared; either way, project loading is unaffected.

## 3. Deployment Checklist

| ✓ | Task | Notes |
| --- | --- | --- |
|  | Assign Klient Permission Set Groups (PS1-PS4) to all users | Admin Tabs for administrators, Default Tabs for standard users |
|  | Configure Gantt Columns in Klient User Configuration custom setting | Set organization-level defaults; add user/profile overrides as needed |
|  | Configure GWorkspace_Project_Columns field set on Krow__Project__c | Add project fields users can select via right-click column headers |
|  | Configure Grid Columns field set on Krow__Task__c | Define task columns visible when expanding project rows |
|  | Test Global Workspace access with a non-admin user | Verify tab visibility, column options, and project list filtering |
|  | Communicate column customization options to end users | Users can right-click column headers to add/remove columns |
