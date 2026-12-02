---
title: "Is there a way to ‘unsubmit’ or ‘unapprove’ a timesheet?"
type: "FAQ"
feature: "Timesheet Approval"
category: "Time & Expense"
published: "2026-09-29"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cRQb0AM"
keywords: "unsubmit timesheet, unapprove timesheet, recall timesheet, undo timesheet approval, reopen approved timesheet, change timesheet approval status, enable timesheet recall, invoiced time cannot be updated"
---

# Is there a way to ‘unsubmit’ or ‘unapprove’ a timesheet?

> You can unsubmit a timesheet with Recall on My Timesheets, but there’s no button to unapprove one: an administrator has to change its Approval Status.

*FAQ · [Timesheet Approval](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cRQb0AM)*

---

## Question

Is there a way to ‘unsubmit’ or ‘unapprove’ a timesheet?

## Answer

You can unsubmit a timesheet with **Recall** on **My Timesheets**, but there’s no button to unapprove one: an administrator has to change its **Approval Status**.

**Recall** appears next to **Submit** when **Enable Timesheet Recall** (Krow__Enable_Timesheet_Recall__c) is checked in the **Klient Timesheet Configuration** custom setting. It works only on Submitted timesheets: it cancels the approval request and leaves the status blank, so you can edit and resubmit. For example, if you forgot Friday’s 4 hours, click **Recall**, add them and click **Submit**.

To unapprove, a System Administrator or a user with the Klient Project Management Admin, Klient Execution And Delivery Admin or Klient Billing And Invoicing Admin permission set clears **Approval Status** (Krow__Approval_Status__c) on the Timesheet record. Its Timesheet Splits follow and keep their hours, and the timesheet can then be corrected and resubmitted. If your approval process locks approved records, the administrator also has to unlock the timesheet before the resource can edit it. If any of its time is invoiced, this fails with “Invoiced time cannot be updated/deleted.” until you uncheck **Include** on the Invoice Line Item.

For more, see [Klient Timesheet Configuration Custom Setting](https://krowsoftware.my.site.com/featurehub/article?urlName=klient-timesheet-configuration-custom-setting) and [How can we delete/update invoiced timesheets?](https://krowsoftware.my.site.com/featurehub/article?urlName=How-can-we-delete-update-invoiced-timesheets).

Question: Is there a way to ‘unsubmit’ or ‘unapprove’ a timesheet? Answer: You can unsubmit a timesheet with Recall on My Timesheets, but there’s no button to unapprove one: an administrator has to change its Approval Status. Recall appears next to Submit when Enable Timesheet Recall (Krow__Enable_Timesheet_Recall__c) is checked in the Klient Timesheet Configuration custom setting. It works only on Submitted timesheets: it cancels the approval request and leaves the status blank, so you can edit and resubmit. For example, if you forgot Friday’s 4 hours, click Recall, add them and click Submit. To unapprove, a System Administrator or a user with the Klient Project Management Admin, Klient Execution And Delivery Admin or Klient Billing And Invoicing Admin permission set clears Approval Status (Krow__Approval_Status__c) on the Timesheet record. Its Timesheet Splits follow and keep their hours, and the timesheet can then be corrected and resubmitted. If your approval process locks approved records, the administrator also has to unlock the timesheet before the resource can edit it. If any of its time is invoiced, this fails with “Invoiced time cannot be updated/deleted.” until you uncheck Include on the Invoice Line Item. For more, see Klient Timesheet Configuration Custom Setting (https://krowsoftware.my.site.com/featurehub/article?urlName=klient-timesheet-configuration-custom-setting) and How can we delete/update invoiced timesheets? (https://krowsoftware.my.site.com/featurehub/article?urlName=How-can-we-delete-update-invoiced-timesheets).
