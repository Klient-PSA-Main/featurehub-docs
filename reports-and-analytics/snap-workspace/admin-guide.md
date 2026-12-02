---
title: "Snap Workspace - Admin Guide"
type: "Admin Guide"
feature: "Snap Workspace"
category: "Reports & Analytics"
published: "2026-10-14"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008X3dKAE"
keywords: "snap, workspace, admin, administrator, setup, configuration, permissions, troubleshooting, deployment"
---

# Snap Workspace - Admin Guide

> Configuration and setup instructions for Salesforce administrators deploying Snap Workspace in Klient PSA.

*Admin Guide · [Snap Workspace](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008X3dKAE)*

---

Admin Guide

# Snap Workspace

Setup, configuration, and troubleshooting guide for Salesforce administrators.

### In This Guide

- [1. Assign Permission Sets](#permissions)
- [2. Field Configuration](#field-config)
- [3. Automation Options](#automation)
- [4. Monitor Storage Usage](#storage)
- [5. Preset Storage and Sharing](#presets)
- [6. Add the Snap Workspace Component to a Project Record Page](#project-record-page)
- [7. Troubleshooting](#troubleshooting)

---

## 1. Assign Permission Sets

![Salesforce Setup showing the Klient PSA - Snap permission set Current Assignments list with Full Name, Active, Role, Profile and User License columns](https://klient.com/wp-content/uploads/2026/08/snap-workspace-permission-set-assignment-scaled.png)

Step 1: Assign Snap Permission Set ▼

**Why:** Users need the **Klient PSA Snap** (Klient_PSA_Snap) permission set to access Snap Workspace features including snap creation, filtering, and dashboard views.

1. Navigate to **Setup → Permission Sets**
2. Find **Klient PSA Snap** (Klient_PSA_Snap)
3. Click **Manage Assignments → Add Assignments**
4. Select users who need access to Snap Workspace:

  - Project Managers (create/view/delete snapshots)
  - Resource Managers (view resource utilization)
  - Executives (view KPI dashboards)
  - Finance team members (view revenue/cost data)

5. Click **Assign**

## 2. Field Configuration

Step 2: Practice and Region Fields ▼

**Why:** Snap Workspace captures practice and region data from projects and resources at snap creation time. For Practice and Region filters to populate, the source project and resource records must have these values set.

The following fields on Krow__Daily_Snap__c are automatically populated during snap creation:

| Field | API Name | Source |
| --- | --- | --- |
| **Project Practice** | Krow__Project_Practice__c | Practice lookup on the Project record |
| **Project Region** | Krow__Project_Region__c | Region lookup on the Project record |
| **Resource Practice** | Krow__Resource_Practice__c | Practice lookup on the Resource record |
| **Resource Region** | Krow__Resource_Region__c | Region lookup on the Resource record |

**Note:** These fields are stamped at snap creation time. Changing a project's practice or region after a snap is created does not retroactively update existing snap records. Snaps created before these fields were available will not have practice or region data.

Step 3: Billing Method and Revenue Accuracy ▼

**Why:** Snap Workspace uses the project's billing method to determine how revenue is calculated. Only Time & Expense projects include timesheet-based revenue. Other billing types (Fixed Fee, Installment, Recurring, Immediate, % Complete, Retainer) calculate revenue from milestones and project billing lines only.

The **Billing Method** (Krow__Billing_Method__c) field on Krow__Daily_Snap__c is automatically stamped during snap creation from the project's billing type configuration.

**No action required.** This behavior is automatic. Revenue calculations in Snap Workspace accurately reflect each project's billing method.

Step 4: Prepayment Separation ▼

**Why:** Prepayments are cash received before work is delivered, so counting them as revenue overstates a project's earnings.

The **Snap Type** (Krow__Daily_Snap__c.Krow__Snap_Type__c) picklist includes a **Prepayment** value. Prepayment records carry cash received and consumed, not earned revenue, and are kept out of every revenue measure:

| Measure | API Name | Prepayment treatment |
| --- | --- | --- |
| **Total Logged Revenue** | Krow__Snap__c.Krow__Total_Logged_Revenue__c | Excluded by a summary filter on Snap Type |
| **Total Scheduled Revenue** | Krow__Snap__c.Krow__Total_Scheduled_Revenue__c | Excluded by a summary filter on Snap Type |
| Logged Revenue / Scheduled Revenue chart lines | — | Never included; prepayment is drawn as its own line |

**No action required for new snapshots.** The separation is automatic.

**Action required for existing snapshots.** Snapshots taken before this capability was available still hold prepayments inside their revenue history, and the daily job does not correct them. Until they are rebuilt, the prepayment is counted twice — once in the Project Billing revenue line and again on the prepayment balance line.

1. Open **Snap Workspace** on a project that has prepayments
2. Delete the existing snapshots for that project. Any snapshot flagged **Don't Delete** (Krow__Dont_Delete__c) must have that cleared first
3. Create the snapshots again
4. Repeat for each project that has prepayments

Expect revenue figures on those projects to read lower afterwards. That is the correction — the earlier figure counted cash received as revenue earned.

**Reporting impact:** review any reports or list views that filter on **Snap Type** so prepayment records are included or excluded deliberately.

## 3. Automation Options

![Salesforce Flow Builder showing the Create Daily Snaps invocable action with Project IDs and Individual Snaps Per Project configured, alongside Baseline Name, Batch ID, Start Date and End Date](https://klient.com/wp-content/uploads/2026/08/snap-workspace-flow-create-daily-snaps-scaled.png)

Step 5: Snap Creation Automation ▼

**Why:** The **Create Daily Snaps** invocable action allows automated snap creation from Flows or Apex, enabling scheduled or event-driven snap generation without manual intervention.

The invocable action accepts the following parameters:

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| **Project IDs** | List<Id> | Conditional | List of Krow__Project__c IDs for project snaps. Either Project IDs or Resource IDs must be provided. |
| **Resource IDs** | List<Id> | Conditional | List of Resource IDs for resource snaps. Either Project IDs or Resource IDs must be provided. |
| **Individual Snaps Per Project** | Boolean | No | When true, creates a separate Krow__Snap__c record for each project. Default: false (all projects share one snap). |
| **Include Project Assignment** | Boolean | No | Include project assignment data in the snap. |
| **Don't Delete** | Boolean | No | Protect the created snap from deletion. |

For automation using Flows, refer to Salesforce's Flow Builder documentation.

Step 6: Snap Deletion Automation ▼

**Why:** Automated deletion of old snapshots prevents storage limit issues and enforces data retention policies without manual intervention.

The **SnapDeleteService.deleteOldSnaps** invocable action deletes snapshots older than a specified number of days while preserving baselines and protected snapshots. Use for:

- Monthly storage cleanup jobs
- Automated data retention policies
- Preventing storage limit issues

For automation using Flows, refer to Salesforce's Flow Builder documentation. For Apex automation, see the Klient Developer Guide.

## 4. Monitor Storage Usage

Step 7: Check Storage in Snap Workspace ▼

**Why:** Provides real-time visibility into snapshot storage consumption with actionable recommendations.

1. Open Snap Workspace app
2. Locate storage indicator (top-right corner)
3. Display shows: "Storage: 342 MB used / 5 GB available (6.8%)"
4. Click **View Details** for breakdown

#### Storage Detail Modal

![Snap Workspace Salesforce Data Storage modal showing the usage bar, Org Storage totals and Snap Records counts with estimated storage](https://klient.com/wp-content/uploads/2026/08/snap-workspace-storage-monitor.png)

Displays:

- Total snapshot count
- Total Daily Snap record count
- Storage by project
- Oldest snapshots (deletion candidates)
- Recommended actions

Step 8: Check Salesforce Org Storage Limits ▼

**Why:** Ensures org-wide storage remains within limits to avoid service restrictions.

1. Navigate to **Setup → System Overview**
2. Locate **Data Storage** section
3. Review: Used / Total (percentage)
4. If >80%, plan cleanup immediately

### Storage Calculation

Approximate storage per snapshot:

- Small project (10 resources, 50 tasks, 30 days): ~0.5 MB
- Medium project (25 resources, 150 tasks, 90 days): ~5 MB
- Large project (50 resources, 500 tasks, 180 days): ~25 MB

Formula: (Resources × Tasks × Days) / 1000 = MB (approximate)

### Cleanup Options

- **Manual deletion:** Delete button in Snap Workspace
- **Automated deletion:** Use SnapDeleteService.deleteOldSnaps invocable action in scheduled Flow
- **Archive and delete:** Export snapshot data to external system, then delete from Salesforce

## 5. Preset Storage and Sharing

**Why:** Presets are user-created data stored in your org. Knowing where they live and how sharing works lets you answer access questions without changing any setting.

Snap Workspace presets require no setup. Users create and manage them entirely from the workspace, and no custom setting, permission set or scheduled job needs to be configured beyond the access granted in Section 1.

- **Where presets are stored:** each preset is a **Klient Presets** (Krow__Klient_Presets__c) record with **Type** (Krow__Type__c) set to **Snap Workspace**. The saved view is held on the record as configuration data
- **Who can create them:** any user with the **Klient PSA Snap** (Klient_PSA_Snap) permission set assigned in Section 1. No additional permission set is involved
- **Ownership:** a preset belongs to the user who created it. Only the owner can rename, update or delete it, and each user has at most one default preset
- **Sharing:** when a user shares a preset, the named recipients are granted read access to it. They can apply the preset and save their own copy; they cannot rename, update or delete the original

There is no org-wide setting to enable or disable presets, and no additional object or field to deploy.

**Storage:** presets are small configuration records and do not contribute meaningfully to the snapshot storage figures described in Section 4. To remove presets belonging to a deactivated user, delete the **Klient Presets** (Krow__Klient_Presets__c) records directly.

## 6. Add the Snap Workspace Component to a Project Record Page

**Why:** The Snap panel does not appear on a project until you add it. Until then users see no Snaps on the record page, even though their Snaps exist and their permissions are correct.

Adding the component places the Snap dashboard for a project directly on its record page, scoped to that project's Snaps, so reviewers do not have to open the full-screen Snap Workspace and search for the project.

1. In **Setup**, open **Lightning App Builder**
2. Open the **Klient Project** record page you want to edit
3. Add a new tab, or select an existing one
4. Drag the **Snap Workspace** component onto that tab
5. **Save**, then **Activate** the page

Nothing else needs configuring.

- **Access:** governed by the existing **Klient PSA Snap** (Klient_PSA_Snap) permission set assigned in Section 1. There is no new permission set. The panel appears only on record pages where it has been added, and only for users who already have Snap access
- **Users without access** see a short note asking them to contact their administrator, rather than an empty or broken panel
- **View-only by design:** the embedded panel has no New Snap button, no delete, no storage indicator, no saved views, no guided tour and no Resource tab. Snap creation and management stay in the full-screen Snap Workspace tab
- **Projects with no Snaps** show a short "No Project Snaps found" message rather than an empty panel
- **Projects with exactly one Snap** load it automatically and fold the list panel away, so the chart uses the full width

Existing Snaps appear in the panel automatically. Nothing needs to be re-created, migrated or re-captured, and no new fields or data are introduced.

## 7. Troubleshooting

### Common Issues

#### Issue: Users cannot see Snap Workspace in App Launcher

**Cause:** Klient_PSA_Snap permission set not assigned, or App visibility setting incorrect.

**Solution:**

1. Verify permission set assignment: Setup → Permission Sets → Klient_PSA_Snap → Manage Assignments
2. Confirm user is in assignment list
3. Verify app visibility: Setup → App Manager → Snap Workspace → Edit
4. Check "Visible" is enabled for user's profile
5. Have user log out and log back in

#### Issue: Batch job for snapshot creation times out

**Cause:** Project has too many tasks/resources/days to process in single batch execution.

**Solution:**

1. Reduce snapshot date range (e.g., 30 days instead of 90 days)
2. Filter by specific resources instead of including all
3. Review batch job errors in Setup → Apex Jobs for the specific failure message
4. Consider splitting large projects into multiple smaller snapshots

#### Issue: Storage warning shows 90%+ usage but no snapshots to delete

**Cause:** All snapshots are protected (Don't Delete flag) or are baselines.

**Solution:**

1. Review protected snapshots—are they truly needed?
2. Open the Krow__Snap__c records that are no longer needed
3. Clear the **Don't Delete** (Krow__Dont_Delete__c) checkbox
4. Return to Snap Workspace and delete the unneeded snapshots

#### Issue: KPI Dashboard shows "N/A" or blank values

**Cause:** No baseline snapshot exists for variance calculations.

**Solution:**

1. Open Snap Workspace and click **New Snap**
2. Select project and check **Set as Baseline**
3. Enter Baseline Name and click **Create**
4. After baseline exists, subsequent snapshots will display SPI, CPI, Health Score

#### Issue: Revenue lines do not appear after clicking +Milestone or +Billing buttons

**Cause:** No Milestone or Project Billing Line records exist, or records have no Amount values.

**Solution:**

1. Verify records exist: Navigate to Project → Related → Milestones (or Project Billing Lines)
2. Confirm records exist with Amount__c populated
3. Verify Due Date (Milestones) or Billing Date (Billing Lines) is within snapshot date range
4. Check field-level security: User must have read access to Amount__c and date fields
5. Refresh Snap Workspace and try again

#### Issue: The +Prepay button does not appear

**Cause:** The selected snapshot contains no prepayment records. The button is shown only when the snapshot has data with Snap Type of Prepayment.

**Solution:**

1. Confirm the project has a prepayment recorded against it
2. Check whether the prepayment was raised after the snapshot was created — snapshots capture data as at creation time
3. Delete the snapshot and create it again to pick up the prepayment
4. Verify the user has read access to the **Snap Type** (Krow__Snap_Type__c) field on Krow__Daily_Snap__c

#### Issue: Project revenue dropped after upgrading

**Cause:** Expected behaviour on projects with prepayments. Prepaid cash was previously counted as earned revenue, so the earlier figure was overstated.

**Solution:**

1. No action needed — the lower figure is the corrected one
2. Baseline comparisons against pre-upgrade snapshots will show the same drop for the same reason
3. If a project shows the prepayment amount twice — inflating the Project Billing line while also appearing on the prepayment balance line — that snapshot predates the change. Delete and rebuild it (see Step 4)

#### Issue: Practice or Region filters show no values

**Cause:** Source project or resource records do not have Practice/Region lookups populated, or snaps were created before these fields were available.

**Solution:**

1. Verify the source project has a **Practice** and/or **Region** lookup populated
2. Verify the source resource records have **Practice** and/or **Region** lookups populated
3. Create a new snap — practice and region values are stamped at snap creation time
4. Existing snaps created before these fields were available cannot be retroactively updated

### Next Steps

- **Quick Start Guide** — Share with end users for daily usage instructions
- **Feature Reference** — Comprehensive documentation for all 30 sub-features
