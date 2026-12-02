---
title: "Klient 49.11.1 Release Notes"
type: "Release Notes"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000003r1NKAQ"
keywords: ""
---

# Klient 49.11.1 Release Notes

> This release resolves bug found in version 49.11 along with some issue fixes with Sage Intact Integration

*Release Notes · [release-notes](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000003r1NKAQ)*

---

Released on: November 26, 2024

# Improve It v49.11.1

We are constantly improving our product, and fixing issues found by our developers or communicated to our customer success team. You will find below the list of fixes and improvements brought to you with this release.

## Intacct - Klient Task sync from Bill Items - C-00012344

When creating APBILLITEM from Vendor_Line_Item__c If both project and task are available, we now also pass line.Timesheet_Split__r.Krow_Task__r.Intacct_Task_Id__c into <TASKID>

## Intacct - Invoice Line Item Sync Task to Order Entry Line Item - C-00012

Previously, when the **Project** field was null on an invoice, the **TaskId** field was not populated in Order Entry. Now, if the **Project** field is null on an invoice, the system will check the **Task Related Project Intacct Project Id** field on invoice line items:

- If this field has a value, **TaskId** will populate in the corresponding Order Entry items.
- If this field is null, **TaskId** will remain null.

# Installation Instructions

[This help article provides instructions to upgrade Klient to the latest version](https://krowsoftware.my.site.com/customer/s/article/How-to-Update-Klient-to-a-New-Release).
