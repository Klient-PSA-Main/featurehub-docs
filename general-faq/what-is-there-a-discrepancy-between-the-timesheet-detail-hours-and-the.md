---
title: "What is there a discrepancy between the Timesheet Detail hours and the Timesheet Split hours?"
type: "FAQ"
feature: ""
category: ""
published: "2026-10-13"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009ap3KAA"
keywords: "timesheet splits missing, split hours don't match detail, blank approval status on splits, disable timesheet trigger setting, timesheet splits not created, hours not invoiced approval blank, copy previous week zero hours split, timesheet trigger settings custom setting"
---

# What is there a discrepancy between the Timesheet Detail hours and the Timesheet Split hours?

> A Timesheet Detail whose hours don't match its Timesheet Splits usually means the splits weren't created or updated when the hours changed. One known cause is the **Disable Timesheet Trigger** setting being turned on, fo

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000009ap3KAA)*

---

## Question

What is the discrepancy between the Timesheet Detail hours and the Timesheet Split hours?

## Answer

A Timesheet Detail whose hours don't match its Timesheet Splits usually means the splits weren't created or updated when the hours changed. One known cause is the **Disable Timesheet Trigger** setting being turned on, for example during a data load. Check it first: Setup → Custom Settings → Klient Trigger Settings → Manage.

- **If it's checked:** uncheck it, save, then run the **Missing Splits** utility (Klient Utilities tab) on the affected Timesheet Details.
- **If it's not checked:** the trigger isn't the cause of this mismatch. Contact Klient Support with the timesheet and the hours you expected.

**Overview**

Timesheet Splits are the daily breakdown of hours entered on Timesheet Details. They are created and kept in sync by automation built into the Klient package. If that automation is disabled, Timesheet Splits may be missing entirely or have incorrect/blank field values — even though the parent Timesheet Detail shows the correct hours.

One known cause is the **Disable Timesheet Trigger** setting being enabled in the Klient Trigger Settings custom setting, usually left on after a data migration or bulk update. Check it first. If it isn't checked, this article doesn't apply: the mismatch has another cause, so contact Klient Support with the timesheet and the hours you expected.

**What is the Disable Timesheet Trigger setting?**

This is a checkbox on the `Krow__Trigger_Settings__c` custom setting, found under Setup → Custom Settings → Klient Trigger Settings → Manage. When checked, it disables critical automation that runs when Timesheet, Timesheet Detail, and Task Time records are updated. This setting is intended to be enabled **temporarily** during data migrations or bulk operations, and should always be turned back off afterward.

**How this causes missing Timesheet Splits**

When a user uses "Copy from Previous Week" or adds a row on My Timesheets and saves before entering any hours, this creates a Timesheet Detail record with zero hours — an empty container. No Timesheet Splits are created at this point, which is expected since there are no hours to split yet.

When the user later enters hours and saves, the package would normally detect the change and create the corresponding Timesheet Splits. However, with the Disable Timesheet Trigger setting enabled, this automation is bypassed entirely. The result is Timesheet Details with hours but no corresponding Timesheet Splits.

**How this causes blank Approval Status on Timesheet Splits**

When a Timesheet's Approval Status changes (e.g., from Submitted to Approved), the package normally pushes that status down to all related Timesheet Splits. With the trigger disabled, this sync never happens, leaving the Split Approval Status blank.

**Impact on invoicing and financials**

The blank Approval Status on Timesheet Splits impacts many rollups and mechanisms that distinguish between logged and approved hours. In particular:

- **Time & Expense project invoicing** relies on approved, billable Timesheet Splits. If the Approval Status is blank, those splits may not be picked up for invoicing even though the parent Timesheet is Approved.
- **Rollup calculations** that filter by Approval Status (e.g., Approved Hours on Tasks, Projects, or Project Resources) will be understated.
- **Reports and dashboards** filtering Timesheet Splits by Approval Status = "Approved" will miss the affected records.

**How to fix it**

Follow these steps only if **Disable Timesheet Trigger** is checked, or was checked while the affected hours were entered.

**Step 1 — Re-enable the trigger:** Navigate to Setup → Custom Settings → Klient Trigger Settings → Manage, and uncheck `Krow__Disable_Timesheet_Trigger__c`, then save. All future timesheet activity will work correctly after this change.

**Step 2 — Remediate missing Timesheet Splits:** From the App Launcher, open the **Klient Utilities** tab and click on **Missing Splits**. Set a date range and a resource and hit Search. The utility retrieves all Timesheet Detail records where splits are missing. Use the **Try Fix** button on each affected record. Note: Try Fix unapproves the parent Timesheet record in the process.

**Step 3 — Restore Approval Status:** Before running the utility, extract Timesheet data (via report or Data Loader) so you have a record of the current Approval Status on all affected Timesheets. After fixing the missing splits, mass-update the Approval Status of all Timesheets that were unapproved by the utility back to their original status. This mass update will correctly propagate the Approval Status down to the child Splits, fixing both issues in one pass.

**Step 4 — Check for invoicing gaps:** Review approved Timesheets with uninvoiced billable Timesheet Splits on Time & Expense projects to identify any revenue that may have been missed during the period the trigger was disabled.

**Warnings before re-enabling the trigger**

- **High-volume Team changes:** If you need to change the Team on a Project Resource that has a very large number of related timesheets, do so before re-enabling the trigger to avoid hitting Salesforce governor limits. This is the most common reason the setting gets enabled in the first place.
- **Validations will resume:** With the trigger disabled, users could log time against tasks they aren't assigned to, closed tasks, or closed Project Assignments. After re-enabling, those validations will fire again. Existing Timesheet Details logged during the disabled period may fail validation if someone tries to edit them.
- **Rate recalculation will resume:** Bill Rate and Cost Rate updates on Timesheet Details are recalculated by the trigger when the Project, Task, or Resource changes. Rates on records edited while the trigger was disabled may be stale.
- **Re-enabling is not retroactive:** The trigger will only process future changes. Existing missing splits, blank approval statuses, and stale rates require the data remediation steps described above.
