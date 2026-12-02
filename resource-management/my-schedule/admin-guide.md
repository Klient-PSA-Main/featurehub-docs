---
title: "My Schedule - Admin Guide"
type: "Admin Guide"
feature: "My Schedule"
category: "Resource Management"
published: "2026-10-29"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009ManKAE"
keywords: "my schedule admin, setup, configuration, permissions, enable editable, Krow Configuration, troubleshooting, Klient PSA, Insufficient Permissions, secure query included inaccessible field, My_Resource_Planner, My Schedule, hidden currency fields, associates, Klient User No Currency"
---

# My Schedule - Admin Guide

> Configure My Schedule for your organization: enable editing, set user preferences, assign permissions, and troubleshoot common issues.

*Admin Guide · [My Schedule](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009ManKAE)*

---

Admin Guide

# My Schedule

Setup, configuration, and troubleshooting guide for Salesforce administrators.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Permission Configuration](#permissions)
- [3. Troubleshooting](#troubleshooting)
- [4. Deployment Checklist](#checklist)

---

## 1. Setup Steps

### Step 1 (Optional): Enable Editable My Schedule

▼

**Why:** Controls whether users can edit or only view their schedule. This setting is disabled by default, so users will have read-only access until you enable it. Only needed if you want users to edit their schedule.

**Important:** This is a company-wide setting: it applies to all users.

1. Navigate to **Setup → Custom Settings → Krow__Krow_Configuration__c**
2. Click **Manage**
3. Find and click **Edit** on the org-level default record
4. Check the **Krow__Enable_Editable_My_Schedule__c** checkbox
5. Click **Save**

![Screenshot of the Klient Configuration custom setting detail page with the Enable Editable My Schedule checkbox highlighted and enabled](https://klient.com/wp-content/uploads/2026/07/my-schedule-a1-enable-editable-my-schedule-setting-v2.png)

### Step 2: Configure User Planner Settings

▼

**Why:** Per-user settings let you customize the My Schedule experience for individual users, such as which tab loads first and whether the planner refreshes automatically when task schedules change.

1. Navigate to **Setup → Custom Settings → Krow__Krow_User_Configuration__c**
2. Click **Manage**
3. Click **New** or **Edit** next to the user you want to configure
4. Set the following fields as needed:

  - **Krow__Default_to_Task_Schedule_Tab__c** — When enabled, the Task Schedule tab loads by default instead of the Planner tab
  - **Krow__Refresh_Planner_On_Task_Schedule_Change__c** — When enabled, the Planner view automatically refreshes when task schedule data changes
  - **Krow__Disable_Planner_Scheduled_View__c** — When enabled, hides the Scheduled view option from the Planner

5. Click **Save**

### Step 3: Assign a Klient Permission Set Group

▼

**Why:** My Schedule is available to every user who has a Klient permission set group. There is no need to create or adjust additional permission sets.

## 2. Permission Configuration

### Required Object Permissions

▼

**Why:** Users need the appropriate permissions to view and edit My Schedule data. Without these, schedule entries will not display or will be read-only.

#### Object Permissions

| Object | Read | Create | Edit | Delete |
| --- | --- | --- | --- | --- |
| `Krow__Task_Assignment_Schedule__c` | ✓ | ✓ | ✓ | ✓ |
| `Krow__Work_Schedule__c` | ✓ |  |  |  |
| `Krow__Project_Resources__c` | ✓ |  |  |  |
| `Krow__Project__c` | ✓ |  |  |  |
| `Krow__Task__c` | ✓ |  |  |  |

### Step 4: Place the My Schedule component on a Lightning page

▼

**Why:** My Schedule is delivered by the **Krow__My_Resource_Planner** Aura component. In the Klient PSA app it already sits on the Home page under the **/ MY SCHEDULE** tab. Add the component to another Lightning page only if you want My Schedule available somewhere else.

1. Navigate to **Setup → Lightning App Builder**
2. Edit the Lightning page where you want My Schedule to appear
3. From the Components panel, drag **My_Resource_Planner** onto the page
4. Click **Save**, then **Activation** to assign the page to the appropriate apps and profiles

## 3. Troubleshooting

### Common Issues

#### Issue: Schedule shows zero hours

**Cause:** Work Schedule record is not linked to the user's Project Resource, or the daily hours are set to 0 for the affected days.

**Solution:**

1. Navigate to the user's **Project Resource** record
2. Verify a `Krow__Work_Schedule__c` record is associated
3. Check that the daily hour fields (Monday through Sunday) have non-zero values for the expected working days

#### Issue: Users cannot edit schedule entries

**Cause:** The `Krow__Enable_Editable_My_Schedule__c` setting is not enabled. This setting is off by default.

**Solution:**

1. Navigate to **Setup → Custom Settings → Krow__Krow_Configuration__c**
2. Click **Manage**
3. Click **Edit** on the org-level default record
4. Enable the **Krow__Enable_Editable_My_Schedule__c** checkbox
5. Click **Save**

#### Issue: Schedule data not appearing

**Cause:** `Krow__Task_Assignment_Schedule__c` records have not been generated. The asynchronous scheduling process may not have run or completed.

**Solution:**

1. Verify that task assignments exist on the project
2. Check that scheduled hours are entered on the `Krow__Task__c` record
3. If records are still missing, contact **Klient Support** for assistance with the scheduling batch process

#### Issue: My Schedule shows an error that the domain "refused to connect"

**Solution:**

1. Navigate to **Setup → Session Settings**
2. Uncheck **Enable clickjack protection for customer Visualforce pages with headers disabled**
3. Click **Save**

#### Issue: My Schedule shows "Insufficient permissions: secure query included inaccessible field"

**Cause:** The user cannot read some of the resource, role or skill data that My Schedule loads when it opens. Hiding currency fields does not cause this error.

**Important:** A single field the user cannot read stops the whole page from loading, not just one column.

**Solution:**

1. We strongly recommend using Klient-managed Permission Sets and Permission Set Groups to avoid permission errors, rather than building custom permission sets for My Schedule users
2. For users who must not see rates and amounts, assign the **Klient User No Currency** permission set group

## 4. Deployment Checklist

### Pre-Deployment

- **Enable Editable My Schedule configured** — `Krow__Enable_Editable_My_Schedule__c` set to desired value in Krow Configuration
- **User Configuration settings reviewed** — Per-user planner preferences set in `Krow__Krow_User_Configuration__c`
- **Klient permission set group assigned** — Every My Schedule user has a Klient permission set group

### Testing

- **Test with read-only mode** — Verify schedule displays correctly with editing disabled
- **Test with editable mode** — Enable editing and confirm users can modify schedule entries
- **Verify schedule data appears for test user** — Confirm task assignment schedules are generated and visible

### Go-Live

- **Communicate changes to users** — Notify team members about My Schedule availability and editing capabilities
- **Share Quick Start Guide link** — Provide users with the [My Schedule Quick Start Guide](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=My Schedule&tab=quickstart)
