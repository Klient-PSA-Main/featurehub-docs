---
title: "How can I edit a locked approved Timesheet?"
type: "FAQ"
feature: "Timesheet Approval"
category: "Time & Expense"
published: "2026-10-01"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LI4MCAW"
keywords: "unlock approved timesheet, edit locked timesheet, modify approved time, timesheet locked after approval, change approved hours, admin edit timesheet, modify all timesheets permission, reopen approved timesheet, permission set edit timesheet, correct approved timesheet, change billable on approved time, uncheck billable approved timesheet, split editor billable, mass timesheet operations approved time, timesheet entry cannot be modified"
---

# How can I edit a locked approved Timesheet?

> A System Administrator or a user with Modify All on Timesheets can edit the locked Timesheet record, but nobody, administrators included, can change a Timesheet Detail line once its time is approved: to change Billable, 

*FAQ · [Timesheet Approval](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LI4MCAW)*

---

## Question

How can I edit an approved timesheet that is now locked?

## Answer

A System Administrator or a user with **Modify All** on Timesheets can edit the locked Timesheet record, but nobody, administrators included, can change a Timesheet Detail line once its time is approved: to change Billable, hours or notes on approved time, use the Split Editor in Mass Timesheet Operations.

Timesheets that go through an approval process typically end up locked once approved, to prevent the unauthorized modification of approved records. Only users with the permission to **Modify all** records for that object are able to further edit approved Timesheet records.

System Administrators have the ability to modify all data. Klient is also delivered with Permission Sets that include **Modify all** on Timesheets. Users that are either System Administrators or assigned one of the following Permission Sets are able to edit Approved (and locked) Timesheets:

**Version 43.7 and later:**

- Klient Project Management Admin
- Klient Execution And Delivery Admin
- Klient Billing And Invoicing Admin

**Earlier versions:**

- Klient Admin

**Approved time lines stay locked, even for administrators.Modify All** lifts the approval lock on the Timesheet record only. Once a Timesheet Split with hours on a line is Approved, or the Timesheet itself is Approved, that Timesheet Detail (Krow__Timesheet_Detail__c) line cannot be changed or deleted, even by a System Administrator. Saving shows “This timesheet entry cannot be modified because the related timesheet splits are submitted or approved. Please recall the approval before making changes.” Users with **Timesheet Admin** (Krow__Timesheet_Admin__c) checked in the **Klient Timesheet Configuration** custom setting can still change Submitted lines, but never Approved ones.

**To change Billable, hours or notes on approved time**, use the Split Editor in **Mass Timesheet Operations** (changing Billable there needs Klient PSA 51.11 or later). A user with the **Klient Mass Timesheet Operations** permission set opens the **Mass Timesheet Operations** tab, selects the entries on the grid, right-clicks and chooses **Edit / Move**. In the Timesheet Split Editor, select the rows, open **Bulk edit / move** > **Edit / Move**, set the new values, click **Apply to selected** and **Save changes**, then review the changes and click **Confirm & save**. Approved entries keep their Approved status, and invoiced time cannot be changed. For example, to make an approved 6-hour Tuesday entry non-billable, set **Billable** to **Non-Billable** and save: the entry moves onto its own Timesheet Detail and stays Approved. See [Mass Timesheet Operations - Feature Reference](https://krowsoftware.my.site.com/featurehub/article?urlName=mass-timesheet-operations-feature-reference).

**To reopen the whole timesheet instead**, an administrator clears **Approval Status** (Krow__Approval_Status__c) on the Timesheet so the resource can correct and resubmit it; see [Is there a way to ‘unsubmit’ or ‘unapprove’ a timesheet?](https://krowsoftware.my.site.com/featurehub/article?urlName=timesheet-approval-unapprove-unsubmit-timesheet). **Recall** does not help here: it works only on Submitted timesheets.
