---
title: "Quick Time Entry Component - Admin Guide"
type: "Admin Guide"
feature: "Quick Time Entry Component"
category: "Time & Expense"
published: "2026-10-29"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009PX3KAM"
keywords: "quick time entry admin, setup, configuration, permission set group, utility bar, global action, field set, custom settings, troubleshooting"
---

# Quick Time Entry Component - Admin Guide

> Admin setup guide for Quick Time Entry Component: Global Action, Utility Bar, Task Record Page placement, permissions, custom settings, and field set configuration.

*Admin Guide · [Quick Time Entry Component](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009PX3KAM)*

---

Admin Guide

# Quick Time Entry Component

Setup, configuration, and troubleshooting guide for Salesforce administrators.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Permission Configuration](#permissions)
- [3. Troubleshooting](#troubleshooting)
- [4. Deployment Checklist](#checklist)

---

## 1. Setup Steps

Step 1: Configure as Global Action ▼

**Why:** Gives users quick access to time entry from the action bar on any record.

1. Navigate to **Setup → Global Actions → New Action**
2. Action Type: **Lightning Component**
3. Lightning Component: **Krow:quick_Time_Entry**
4. Label: **Quick Time Entry**
5. Click **Save**
6. Navigate to **Setup → Global Actions → Publisher Layouts**
7. Add the **Quick Time Entry** action to the desired Publisher Layout

![Salesforce Setup Global Actions list with the Quick Time action highlighted, showing it is a Lightning Component backed by the quick_Time_Entry component](https://klient.com/wp-content/uploads/2026/07/quick-time-entry-a1-global-actions-scaled.png)

Step 2: Add to Utility Bar (Console Apps Only) ▼

**Why:** Provides persistent access to Quick Time Entry at the bottom of every page in a Console App.

**Important:** The Utility Bar is only available in Console Apps. The out-of-the-box Klient managed apps cannot be modified, so this requires creating a custom Console App first.

1. Navigate to **Setup → App Manager**
2. Find your Console App (or create a new one) and click **Edit**
3. Click **Utility Items (Desktop Only)**
4. Click **Add Utility Item**
5. Select **Krow__quick_Time_Entry**
6. Set **Label**: Quick Time Entry
7. Set **Panel Width** and **Panel Height** as needed (recommended: 400 width, 600 height)
8. Click **Save**

![Lightning App Builder App Settings Utility Items screen showing the Quick Time Entry utility item with its Label, clock icon, and panel width and height properties](https://klient.com/wp-content/uploads/2026/07/quick-time-entry-a2-utility-items.png)

Step 3: Add to Task Record Page ▼

**Why:** Enables context-aware time entry directly on Task detail views in Lightning App Builder.

1. Navigate to a **Klient Task** record page
2. Click the **gear icon → Edit Page** to open Lightning App Builder
3. Drag the **Krow__quick_Time_Entry** component onto the page layout
4. Position it where desired (e.g., right sidebar or tab)
5. Click **Save** and **Activate**

![Lightning App Builder editing the Klient Task Record Page with the Quick Time Entry component placed in the LOG TIME tab](https://klient.com/wp-content/uploads/2026/07/quick-time-entry-a3-app-builder-task-page.png)

## 2. Permission Configuration

Step 4: Assign Permission Set Groups ▼

**Why:** Users need the appropriate object permissions to create and edit time entries.

1. Navigate to **Setup → Permission Set Groups**
2. Locate the relevant Klient Permission Set Group for your users
3. Click **Manage Assignments → Add Assignments**
4. Select users who need Quick Time Entry access
5. Click **Assign**

Key object permissions needed:

| Object | Read | Create | Edit | Delete |
| --- | --- | --- | --- | --- |
| Krow__Timesheet_Detail__c | ✓ | ✓ | ✓ |  |
| Krow__Task_Time__c | ✓ | ✓ | ✓ |  |
| Krow__Project_Resources__c | ✓ |  |  |  |
| Krow__Task_Assignment__c | ✓ |  |  |  |

Step 5: Configure Timesheet Custom Settings ▼

**Why:** Controls how Project and Task selection behaves on the Quick Time Entry form.

1. Navigate to **Setup → Custom Settings**
2. Find **Krow__Krow_Timesheet_Configuration__c** and click **Manage**
3. Create or edit the hierarchy setting for your org/profile
4. Key settings:

  - **Enable Project Typeahead**: When enabled, users can type to search for projects. When disabled, users select from a dropdown list.
  - **Show Project Task as Picklist on Mobile**: Controls picklist mode for project/task selection.

5. Click **Save**

Step 6: Customize Field Set ▼

**Why:** Add custom fields to the Quick Time Entry form to capture additional data specific to your organization.

1. Navigate to **Setup → Object Manager → Krow__Timesheet_Detail__c → Field Sets**
2. Open **Krow__Timesheet_Detail_Fieldset**
3. Drag desired custom fields into the field set
4. Click **SaveImportant notes:**

- This is the **same field set** that controls My Timesheets and the **Time** tab of the Task Side Panel, so changes apply to Quick Time Entry, My Timesheets and the Task Side Panel.
- All field types are supported including lookups, picklists, text fields, etc.
- On the Task Side Panel Time tab, Billable, Project Resource and Project Role are not repeated from the field set because the form already shows them, and formula fields are read-only.

---

## 3. Troubleshooting

### Issue: "You need to be assigned to this project/task to enter time"

**Cause:** The user does not have a Project Assignment (Krow__Project_Resources__c) with a Project Role on the target project.

**Solution:**

1. Navigate to the **Project** record
2. Go to the **Project Resources** related list
3. Create a **Project Assignment** for the user
4. Ensure a **Project Role** is set on the assignment

### Issue: Timer Play button is disabled when Picklist mode is enabled

**Cause:** Known interaction between the timer and the picklist custom setting. When Project/Task fields use picklist mode, the Play button may not enable correctly.

**Solution:**

1. Verify a **Project** and **Task** are fully selected (not just typed)
2. If the issue persists, try switching to **typeahead mode** by enabling the Enable Project Typeahead custom setting

### Issue: Close Time Entry does not revert when a task is reopened

**Cause:** Setting a Task Assignment status to "Closed" automatically checks Krow__Close_Time_Entry__c, but changing the status back does not automatically uncheck it.

**Solution:**

1. Navigate to the **Task Assignment** record
2. Manually uncheck the **Krow__Close_Time_Entry__c** field
3. Click **Save**

---

## 4. Deployment Checklist

### Pre-Deployment

- Permission Set Groups assigned to relevant users
- Custom settings configured (typeahead, picklist mode)
- Field set updated if custom fields needed
- Global Action created (if desired)
- Utility Bar configured (if using Console App)

### Testing

- Test time entry from each configured access point (Home page, Utility Bar, Global Action)
- Test timer functionality (start, pause, stop)
- Test Task Side Panel time entry from Project Workspace
- Verify entries appear correctly on My Timesheets
- Test with different user profiles to verify permissions

### Go-Live

- User training completed — users understand Quick Time vs My Timesheets workflow
- Documentation shared — Quick Start Guide and Feature Reference available
- Confirm all access points working in production
