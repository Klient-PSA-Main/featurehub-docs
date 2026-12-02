---
title: "Why do I see an error message when I try to manually update the Timesheet Approval Status?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIIiCAO"
keywords: "invoiced time cannot be edited, invoiced time cannot be deleted, can't change approval status, timesheet split invoiced error, unlock invoiced timesheet, reapprove invoiced timesheet, delete draft invoice release splits, approval status error timesheet, timesheet split tab admin"
---

# Why do I see an error message when I try to manually update the Timesheet Approval Status?

> System administrators and users who have the ability to manually modify the **Approval Status** field on Timesheet records can receive an error message when trying to do so. This happens when at least one of the Timeshee

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LIIiCAO)*

---

## Question

Why do I get the error message "Invoiced time cannot be edited/deleted" when I try to update the Timesheet Approval Status?

## Answer

System administrators and users who have the ability to manually modify the **Approval Status** field on Timesheet records can receive an error message when trying to do so. This happens when at least one of the Timesheet Splits making up a Timesheet has already been invoiced.

Timesheets are made up of 3 layers of data: Timesheet, Timesheet Details, and Timesheet Splits.

When the Approval Status of a Timesheet changes, all the related Timesheet Splits are updated accordingly. However, Klient prevents edits to Timesheet Splits that have already been invoiced. This is why you get the error "Invoiced time cannot be edited/deleted."

As a best practice you should only Invoice hours that have already been approved. This helps reduce the occurrence of errors as you try to approve a Timesheet that contains invoiced Timesheet Splits.

Working around this error involves multiple steps. A system administrator profile is required to perform most the steps below:

IF the invoice where the Timesheet Splits have been included is **still in Draft**, the easiest fix is to delete the invoice. This will release the Timesheet Splits, allowing you to update the Timesheet Approval Status before re-generating the invoice.

1. Locate the Draft **Invoice **record containing the Timesheet Splits.
2. Delete the **Invoice**.

  - Before deleting the Invoice, it is strongly advised to take down its details so you can re-create it later.

3. Navigate to the **Timesheet** record and update the **Approval Status**.
4. Re-generate the **Invoice**.

IF the invoice has **already been sent** to the customer or posted to an accounting system and cannot be deleted:

1. Create a custom tab for the **Timesheet Split** object. Make sure that only System Administrators can see this new tab.
2. Navigate to your new Timesheet Split tab and create a list view that is filtered to only show the Timesheet Splits of the Timesheet you are trying to approve.
3. Add at least the **Timesheet Split Name** and **Invoiced** columns to the list view.
4. You should see that at least one of the Timesheet Split records has already been invoiced (**Invoiced** field is checked). Take note of those Timesheet Split names.
5. Within the list view, uncheck the **Invoiced** box and click **Save**.
6. Navigate to the Timesheet record and update the** Approval Status**.
7. Navigate back to the filtered list view on the Timesheet Split tab. Re-check the Invoice box for all records that were unchecked at **Step 4** and click **Save**.

**WARNING:** The **Timesheet Split tab** gives users the ability to bypass Klient built-in security and to make edits to Timesheet Splits. Do not make edits through the Timesheet Splits tab unless you are following instructions provided by the Klient Support Team. While most Timesheet Splits fields can be modified using the Timesheet Splits tab, some fields should never be manually modified through this interface. Changing the **Task**, **Project** or **Role** of Timesheet Splits, for example, can break rollup calculation of hours and amounts on Task, Projects, and Project Assignment records, among other things. Use caution and remember that this is a System Administrator interface intended to fix specific issues. It is NOT designed to be use on a day-to-day basis.
