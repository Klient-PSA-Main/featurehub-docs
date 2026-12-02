---
title: "Resource Utilization - Admin Guide"
type: "Admin Guide"
feature: "Resource Utilization"
category: "Resource Management"
published: "2026-10-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009MSjKAM"
keywords: "resource utilization admin guide, utilization configuration, utilization scheduler setup, klient custom settings utilization, resource utilization troubleshooting, klient trigger settings, multiple trigger settings records, default record, recalculate project assignment utilization, project assignment utilization not updating"
---

# Resource Utilization - Admin Guide

*Admin Guide · [Resource Utilization](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009MSjKAM)*

---

Admin Guide

# Resource Utilization

Setup, configuration, and troubleshooting guide for Salesforce administrators managing Resource Utilization in Klient PSA.

### In This Guide

- [1. Setup Steps](#setup)
- [2. Klient Utilities](#utilities)
- [3. Troubleshooting](#troubleshooting)

---

## 1. Setup Steps

### Step 1: Configure Utilization Mode (Monthly/Weekly/Both)

▼

**Why:** Determines whether Resource Utilization (RU) records are generated monthly, weekly, or both. This is the foundational setting — no RU records will be meaningful until the desired mode is enabled.

1. Navigate to **Setup > Custom Settings**
2. Click **Klient Configuration** > **Manage** > **Edit** (or **New** if no record exists)
3. Check `Krow__Create_Resource_Utilization_by_Month__c` to enable monthly RU records (default: enabled)
4. Check `Krow__Create_Resource_Utilization_by_Week__c` to enable weekly RU records (default: disabled)
5. Both can be enabled simultaneously — records will have `Krow__Utilization_Type__c` set to "Monthly" or "Weekly" accordingly
6. Click **Save**

![Screenshot of Custom Settings page displaying Create Resource Utilization by Month, by Week, and by Project checkboxes](https://klient.com/wp-content/uploads/2026/07/klient-configuration-utilization-mode-options.png)

### Step 2: Configure Utilization Scope (By-Resource vs. By-Project)

▼

**Why:** Controls whether utilization is aggregated per resource (default) or broken down per project-resource combination. By-project mode provides more granular data but generates significantly more records.

1. In the same **Klient Configuration** record (Setup > Custom Settings > Klient Configuration > Manage > Edit)
2. Check `Krow__Create_Resource_Utilization_by_Project__c` to enable by-project mode
3. **Warning:** Enabling this creates RU records for ALL projects a resource has ever been assigned to, including archived projects. Use Utilization Start/End Dates (Step 6) to limit scope.
4. Click **Save**

### Step 3: Set Work Schedules with Target Utilization

▼

**Why:** The Work Schedule provides the baseline hours and target utilization percentage used as the denominator in all utilization formulas. Without a properly configured Work Schedule, utilization percentages will be inaccurate.

1. Navigate to **App Launcher > Work Schedules**
2. Open an existing Work Schedule record or create a new one
3. Set the hours for each day of the work week
4. Set `Krow__Target_Utilization__c` — the target utilization percentage (e.g., 80% means utilization is calculated against 80% of total work week hours)
5. **Important:** If Target Utilization is set to 65%, a resource logging 40 hours against a 40-hour work week will show approximately 154% utilization (40 ÷ (40 × 0.65)). This is by design — the target acts as a scaling factor, not a cap.

### Step 4: Configure Time Off Types for Utilization

▼

**Why:** Determines which types of time off count toward utilization calculations. This affects the "Billable Utilization Including PTO" metric on RU records.

1. Navigate to **App Launcher > Time Off Types**
2. Open each Time Off Type record
3. Check or uncheck `Krow__Include_In_Utilization__c` as appropriate for each type
4. When checked: time-off hours appear in `Krow__Time_off_Hours__c` on RU records and factor into the "Billable Utilization Including PTO" formula
5. **Note:** Time Off and Holiday hours are also counted in Non-Billable Hours by design

### Step 5: Configure Soft Booked and Pipeline Hour Statuses

▼

**Why:** Controls which Project Assignment statuses feed into Soft Booked and Pipeline hours on RU records. These values drive the "Planned Utilization % - Hard" and "Planned Utilization % - w/o Pipeline" formulas.

1. Navigate to **App Launcher > Project Status Mapping > Resource Utilization Fields Status** [XXX - verify exact navigation path]
2. Set `Krow__RU_Soft_Booked_Hours_Status__c` — enter a comma-delimited list of Project Assignment statuses to be treated as Soft Booked hours
3. Set `Krow__RU_Pipeline_Hours_Status__c` — enter a comma-delimited list of Project Assignment statuses to be treated as Pipeline hours
4. These settings affect the Planned Utilization % - Hard and Planned Utilization % - w/o Pipeline formula fields on RU records

### Step 6: Set Resource-Level Utilization Controls

▼

**Why:** Allows fine-grained per-resource and per-project inclusion or exclusion from utilization calculations, and defines the date range over which RU records are generated for each resource.

1. On **Project Resource** records:

  - Set `Krow__Start_Date__c` (Utilization Start Date) — **this date MUST be the 1st of a month** to avoid duplicate RU records
  - Optionally set an End Date to stop RU record generation for this resource
  - Check `Krow__Exclude_from_Utilization__c` to exclude this resource entirely from utilization

2. On **Project** records:

  - Uncheck `Krow__Include_in_Utilization__c` to exclude an entire project's hours from all utilization calculations

### Step 7: Schedule the Utilization Batch Jobs

▼

**Why:** Resource Utilization records are generated by scheduled Apex classes — without scheduling these jobs, no RU records will be created or updated automatically.

1. Navigate to **Setup > Apex Classes** (use Quick Find and search "Apex Classes")
2. Click **Schedule Apex**
3. Schedule `Krow__ResourceUtilizationScheduler` (Partial Mode):

  - Recommended frequency: Weekly, every day
  - Preferred run time: Late night or early morning (off-peak)
  - Behavior: Recalculates from the previous month through +12 months forward; does NOT delete records outside this range

4. Schedule `Krow__ResourceUtilizationSchedulerFull` (Full Mode):

  - Recommended frequency: Monthly
  - Behavior: Deletes ALL existing RU records and recalculates from scratch — use sparingly

5. Schedule `Krow__ProjectAssignmentUtilizationScheduler`:

  - Generates Project Assignment Utilization (PAU) records for per-assignment breakdown

6. Verify all scheduled jobs: navigate to **Setup > Scheduled Jobs > All Scheduled Jobs**

### Step 8: Configure Trigger Settings

▼

**Why:** For orgs with 20 or more resources, real-time trigger-based recalculation of utilization on every timesheet or assignment change can cause performance issues. Disabling the trigger and relying on the batch scheduler is strongly recommended at scale. This makes saving timesheets and assignments faster; it does not shorten the scheduled Resource Utilization jobs (see Troubleshooting: Resource Utilization Job Takes Hours).

1. Navigate to **Setup > Custom Settings > Klient Trigger Settings**
2. Click **Manage** > **Edit**
3. Set `Krow__Disable_Resource_Utilization__c` = **TRUE**
4. This prevents real-time utilization recalculation on every timesheet entry or project assignment change
5. Click **SaveNote:** Klient Trigger Settings should contain one record only, named **Default**. Klient PSA creates it when the package is installed. If **Manage** shows more than one record, Klient PSA uses only the one that was created first, whatever its name, and ignores the others. A setting changed on another record may then have no effect. To fix it, set the options you want on **Default**, then delete the other records.

**Important:** Unticking **Disable Resource Utilization** does not make Project Assignment Utilization update as you work. Those records are only refreshed by the `Krow__ProjectAssignmentUtilizationScheduler` job (Step 7) or by **Recalculate Project Assignment Utilization for All Projects** in Klient Utilities (Section 2).

### Step 9: Configure Timesheet Utilization Display (Optional)

▼

**Why:** Controls whether utilization metrics appear on the My Timesheets page. Hiding the widget can reduce page load time and simplify the interface for users who do not need real-time utilization visibility.

1. Navigate to **Setup > Custom Settings > Klient Timesheet Configuration**
2. Click **Manage** > **Edit**
3. Check `Krow__Disable_Utilization_Display_On_Timesheet__c` to hide the utilization widget on the My Timesheets page
4. **Note:** This setting hides Total Utilization only — Billable and Non-Billable Utilization fields may still appear depending on the page layout
5. Click **Save**

### Step 10: Configure Per-User Settings (Optional)

▼

**Why:** Provides per-user control over utilization visibility and PTO inclusion in the Resource Planner, allowing different experiences for different roles without changing org-wide settings.

1. Navigate to **Setup > Custom Settings > Klient User Configuration**
2. Click **Manage**, then select a specific user or click **New** to create a user-level override
3. Check `Krow__Disable_Planner_Utilization_View__c` to hide the Utilization toggle in the Resource Planner for this user
4. Check `Krow__Include_PTO_in_Utilization__c` to include PTO in utilization calculations for this user
5. Click **Save**

---

## 2. Klient Utilities

### Utilization Maintenance Tools

Klient PSA provides administrative utilities for managing utilization data. Navigate to **App Launcher > Klient Utilities** [XXX - verify exact tab name] to access the following tools:

#### Delete All Resource Utilization Records

Permanently deletes all existing RU records from the org. Use this before a full recalculation or when resetting utilization data. This action cannot be undone.

#### Recalculate Utilization for All Resources

Triggers a recalculation of RU records for all resources (or optionally a specific resource). Optional parameters:

- **Specific Resource** — limit recalculation to one resource
- **Start Date / End Date** — define the recalculation date range
- **Delete Outer Range** — remove RU records outside the specified date range

#### Recalculate Project Assignment Utilization for All Projects

Triggers a recalculation of Project Assignment Utilization (PAU) records for all projects, or optionally a specific project.

---

## 3. Troubleshooting

### Common Issues

#### Issue: Duplicate RU Records

**Cause:** The Utilization Start Date on a Project Resource record is not set to the 1st of a month. The batch job uses this date as a boundary and can generate duplicate records if it falls mid-month.

**Solution:**

1. On the Project Resource record, update `Krow__Start_Date__c` to the 1st day of the intended start month
2. Delete the duplicate RU records
3. Use the **Recalculate Utilization** utility in Klient Utilities to regenerate clean records

#### Issue: Utilization Shows 0%

**Cause:** The batch job is not running, the resource is missing a Utilization Start Date, or the timesheet has not been approved.

**Solution:**

1. Navigate to **Setup > Scheduled Jobs > All Scheduled Jobs** and verify `Krow__ResourceUtilizationScheduler` is active
2. On the Project Resource record, verify `Krow__Start_Date__c` is set and is the 1st of a month
3. Verify the resource's timesheet is in Approved status — unapproved timesheet hours do not count toward utilization

#### Issue: Utilization Over 100%

**Cause:** The `Krow__Target_Utilization__c` on the Work Schedule is set below 100%. The utilization formula divides hours logged by (Work Week Hours × Target Utilization), so a target below 100% raises the effective denominator ceiling.

**Solution:**

1. Navigate to **App Launcher > Work Schedules** and open the relevant Work Schedule
2. Review the value of `Krow__Target_Utilization__c` — for example, a 65% target with 40 hours logged against a 40-hour week yields approximately 154% utilization (40 ÷ (40 × 0.65))
3. If this is not the intended behavior, increase Target Utilization to 100% to use raw hours as the denominator

#### Issue: PAU Batch Fails with CPU Time Limit Error

**Cause:** Large orgs with many projects and resources can cause the Project Assignment Utilization batch to exceed Salesforce CPU time limits.

**Solution:**

1. Navigate to **Setup > Custom Settings**, click **Manage** next to **Klient Configuration**, then click **Edit**
2. Find **PA Utilization Process Batch Size** (`Krow__PA_Utilization_Process_Batch_Size__c`). It sets how many project assignments the Project Assignment Utilization batch processes in each transaction. The default is 1, which is the lowest value
3. If the value has been raised, lower it to reduce the work done in each transaction, then click **Save**
4. Reschedule the batch to run during off-peak hours

**Note:** This setting applies only to the Project Assignment Utilization batch (`Krow__ProjectAssignmentUtilizationScheduler`). The Resource Utilization jobs (`Krow__ResourceUtilizationScheduler` and `Krow__ResourceUtilizationSchedulerFull`) always process one resource at a time, and no batch size setting changes that, so changing this value does not affect how long they take (see Resource Utilization Job Takes Hours below).

#### Issue: Resource Utilization Job Takes Hours

**Cause:** The Resource Utilization jobs process one Project Resource at a time, including inactive ones, unless the resource is marked Exclude from Utilization. No batch size setting changes this.

**Solution:** To shorten the job:

1. Check **Exclude from Utilization** (`Krow__Exclude_from_Utilization__c`) on Project Resources who don't need utilization, such as former employees, contractors or placeholders
2. Uncheck **Include in Utilization** on projects that shouldn't count
3. In Klient Configuration, keep only one of **Create Resource Utilization by Month** or **by Week** checked. With both checked the job runs twice as long
4. Run `Krow__ResourceUtilizationSchedulerFull` monthly or on demand only
5. If it is still too slow, contact Klient Support with your number of Project Resources and the job's run time from **Setup > Apex JobsNote:** Disable Resource Utilization (Step 8) and the batch size settings don't shorten these jobs.

#### Issue: Recalculate Utility Does Nothing

**Cause:** The batch job may be queued but not yet executed, or there may be a stuck Apex job preventing execution.

**Solution:**

1. Navigate to **Setup > Apex Jobs** and check the status of any pending or failed utilization batch jobs
2. If a job is stuck in "Queued" status, wait for the Salesforce job queue to process it or contact your Salesforce administrator to abort and re-queue
3. If jobs are failing, review the error message in Apex Jobs for further diagnosis
