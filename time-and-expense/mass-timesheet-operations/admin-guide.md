---
title: "Mass Timesheet Operations - Admin Guide"
type: "Admin Guide"
feature: "Mass Timesheet Operations"
category: "Time & Expense"
published: "2026-10-14"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Aq0XKAS"
keywords: "mass timesheet operations, bulk edit timesheets Salesforce, move timesheet entries to another project, edit approved timesheets, change billable flag on time entries, Salesforce PSA timesheet management"
---

# Mass Timesheet Operations - Admin Guide

> Setup guide for Mass Timesheet Operations: permission set, tab, Split Editor field set (Billable column), behavior settings, and troubleshooting.

*Admin Guide · [Mass Timesheet Operations](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Aq0XKAS)*

---

Admin Guide

# Mass Timesheet Operations

Setup, configuration, and troubleshooting guide for Salesforce administrators enabling the Mass Timesheet Operations console — where timesheet managers bulk-edit, move, and delete logged time.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Troubleshooting](#troubleshooting)
- [3. Deployment Checklist](#checklist)

---

**Mass Timesheet Operations** is the bulk editing console — one grid where timesheet managers edit, move, and delete a whole team's logged time. It is distinct from **Mass Timesheet Approval** (the Timesheet Approval tab), where approvers approve or reject submitted time. Approvals continue to be handled in your existing approval screen.

## 1. Setup Steps

### Step 1: Assign the Klient Mass Timesheet Operations Permission Set

▼

**Why:** The permission set gates both the Mass Timesheet Operations tab and every bulk edit, move, and delete operation.

1. Navigate to **Setup → Permission Sets**.
2. Open **Klient Mass Timesheet Operations** (`Krow__Mass_Timesheet_Approvals`).
3. Click **Manage Assignments**.
4. Click **Add Assignments** and select the timesheet managers and administrators who need to run bulk operations.
5. Click **Assign**.

**Caution:** This permission set grants system-context access. Holders can view and act on timesheet data for **all** teams and resources — beyond what their record-level access would otherwise allow. Assign it only to users who manage team time, and review the assignment list periodically.

![Salesforce Setup Permission Sets page showing Klient Mass Timesheet Operations with Manage Assignments](https://klient.com/wp-content/uploads/2026/07/klient-mass-timesheet-operations-permission-set.png)

### Step 2: Surface the Mass Timesheet Operations Tab

▼

**Why:** The tab is included in the Klient PSA and Klient Tab apps. Users who work in another Lightning app need another way to open it.

Once Step 1 is complete, no additional configuration is required. The tab is included in the **Klient PSA** and **Klient Tab** apps, so users can open it from the navigation bar there. From any app, users can also open the **App Launcher**, search for **Mass Timesheet Operations**, and select the tab.

To add the tab to the navigation bar of another Lightning app (optional):

1. Navigate to **Setup → App Manager**.
2. Find the Lightning app your timesheet managers use and select **Edit** from its row menu.
3. Select **Navigation Items**.
4. Move **Mass Timesheet Operations** from Available Items to Selected Items.
5. Click **Save**.

### Step 3: Configure Split Editor Columns (Field Set)

▼

**Why:** The field set lets you tailor which timesheet split columns users see in the Split Editor.

The columns of the Timesheet Split Editor — the screen where selected entries are edited and moved — are controlled by the **Mass Timesheet Operations Fieldset** (`Krow__Mass_Timesheet_Operations_Fieldset`) field set on the **Timesheet Split** (`Krow__Timesheet_Split__c`) object.

1. Navigate to **Setup → Object Manager**.
2. Open the **Timesheet Split** object.
3. Click **Field Sets**, then open **Mass Timesheet Operations Fieldset**.
4. Drag fields into or out of the **In the Field Set** container to add or remove columns.
5. Click **Save**.

#### Default Columns

The field set ships with eight columns:

| Column | Field (API Name) |
| --- | --- |
| Time Comments | `Krow__Time_Comments__c` |
| Date | `Krow__Date__c` |
| Hours | `Krow__Hours__c` |
| Klient Task | `Krow__Krow_Task__c` |
| Project Resource | `Krow__Project_Resource__c` |
| Approval Status | `Krow__Approval_Status__c` |
| Bill Rate | `Krow__Bill_Rate_New__c` |
| Bill Amount | `Krow__Bill_Amount__c` |

#### Add the Billable Column

The **Billable** (`Krow__Billable__c`) field is not displayed by default. To show the Billable column in the Split Editor, drag **Billable** into the field set. The bulk-edit **Billable** dropdown appears regardless of the field set — adding the column simply lets users see each entry's current Billable value before changing it.

#### Column Behavior Notes

- Special columns — Notes, Date, Hours, Billable, task/project, resource, status, bill rate, and amount — keep their built-in labels and behavior in the Split Editor.
- Any other field you add to the field set displays as a read-only column.

![Object Manager field set editor for Timesheet Split showing Billable dragged into the Mass Timesheet Operations Fieldset](https://klient.com/wp-content/uploads/2026/07/timesheet-split-fieldset-add-billable-column.png)

### Step 4: Review Behavior Settings

▼

**Why:** Existing org settings shape what users can do on this screen — review them so behavior matches expectations.

None of these settings are required to enable Mass Timesheet Operations. They are existing org-wide settings that also govern other timesheet screens; review them so the console behaves the way your organization expects. To review a setting, navigate to **Setup → Custom Settings** and click **Manage** next to the setting name.

| Setting | Where It Lives | Effect on Mass Timesheet Operations |
| --- | --- | --- |
| **Task Required** (`Krow__Task_Required__c`) | Klient Timesheet Configuration (`Krow__Krow_Timesheet_Configuration__c`) | When enabled, blocks project-only moves — users must pick a destination task, or they see the **A task is required** message. |
| **Disable Completed Tasks** (`Krow__Disable_Completed_Tasks__c`) | Klient Timesheet Configuration (`Krow__Krow_Timesheet_Configuration__c`) | Removes Completed tasks from the destination task search when moving time. |
| **Disable Milestone** (`Krow__Disable_Milestone__c`) | Klient Timesheet Configuration (`Krow__Krow_Timesheet_Configuration__c`) | Removes milestone tasks from the destination task search when moving time. |
| **Week Start Day** (`Krow__Week_Start_Day__c`) | Klient Configuration (`Krow__Krow_Configuration__c`) | Aligns the grid's weeks and the destination weeks used when time is moved. |
| **Enable Timesheet Split By Month** (`Krow__Enable_Timesheet_Split_By_Month__c`) | Klient Configuration (`Krow__Krow_Configuration__c`) | Clamps the destination period to month boundaries when a move crosses weeks. |
| **Disable Timesheet Rollups** (`Krow__Disable_Timesheet_Rollups__c`) | Trigger Settings (`Krow__Trigger_Settings__c`) | Skips the project and assignment actuals recompute that normally runs after bulk saves and deletes. |
| **Disable Resource Utilization** (`Krow__Disable_Resource_Utilization__c`) | Trigger Settings (`Krow__Trigger_Settings__c`) | Skips the resource utilization recompute that normally runs after bulk saves and deletes. |

## 2. Troubleshooting

### Common Issues

#### Issue: A user cannot see the Mass Timesheet Operations tab

**Cause:** The user does not hold the Klient Mass Timesheet Operations permission set, which gates both tab visibility and every operation on the screen.

**Solution:**

1. Navigate to **Setup → Permission Sets → Klient Mass Timesheet Operations**.
2. Click **Manage Assignments** and add the user (see Step 1).
3. Have the user open the **App Launcher** and search for **Mass Timesheet Operations**.

#### Issue: Some rows in the Split Editor are greyed out with a lock icon

**Cause:** Those entries are invoiced. Invoiced (billed) time is protected everywhere on this screen — it cannot be edited, moved, or deleted.

**Solution:**

1. This is by design — leave invoiced rows out of the change; the confirmation screen reports them as skipped.
2. Approved time that has not yet been invoiced remains fully editable on this screen.

#### Issue: "A task is required" message when moving time to a project

**Cause:** The **Task Required** (`Krow__Task_Required__c`) setting in Klient Timesheet Configuration requires a task on every timesheet, which blocks project-only moves.

**Solution:**

1. Have the user pick a destination task in the **Move to task** picker instead of moving to a project alone.
2. Or, if your organization does not require a task on every timesheet, turn off **Task Required** in Klient Timesheet Configuration (see Step 4).

#### Issue: "Too much data to load" message on the grid

**Cause:** The grid loads a maximum of 20,000 timesheet entries at a time, and the current filters and period exceed that cap.

**Solution:**

1. Narrow the **Project**, **Task**, **Team**, or **Resource** filters.
2. Shorten the displayed period — reduce the **Show** count or switch to a smaller **Group by** view.

#### Issue: A very large multi-week move to another project fails

**Cause:** Moving many weeks of time to a project where the resources have no assignments creates assignments, timesheets, and entries in a single save, which can hit Salesforce platform limits.

**Solution:**

1. Move the time in smaller batches — for example, one week at a time.
2. Or create the resources' project assignments on the destination project first, then run the move.

## 3. Deployment Checklist

### Pre-Deployment

- **Permission set assigned** — Klient Mass Timesheet Operations assigned to the timesheet managers and administrators who run bulk operations
- **Tab surfaced** — Users know to open the tab from the App Launcher, or the tab is added to the relevant Lightning app navigation
- **Field set tailored** — Split Editor columns match your needs; Billable added if users manage the Billable flag
- **Behavior settings reviewed** — Task Required, destination task filters, week alignment, and trigger settings match expectations

### Testing

- **Test in sandbox** — Run a full edit, move, and delete round-trip through the confirmation screen
- **Test a cross-project move** — Confirm the bill-rate prompt appears when the resource has no assignment on the destination project
- **Test protections** — Confirm invoiced rows appear greyed with a lock and are skipped on save

### Go-Live

- **Access audited** — Assignment list for the permission set reviewed; only intended users hold system-context access
- **User training completed** — Timesheet managers understand selection, bulk editing, moving, and deleting on the grid
