---
title: "How can I enable mass approval of Timesheet Splits?"
type: "FAQ"
feature: ""
category: ""
published: "2026-08-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LL6hCAG"
keywords: "mass approve timesheet splits, bulk approve timesheets, approve at split level, enable split approval process, mass timesheet approval by split, approve individual splits, timesheet split approval setting"
---

# How can I enable mass approval of Timesheet Splits?

> In order to proceed with the mass approval of Timesheet Splits, you must enable two custom settings as described below. 1. Go to **Setup > Custom Settings > Klient Configuration**. 2. Check the box next to **Enable Split

*FAQ · [general-faq](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA04z000000LL6hCAG)*

---

## Question

How can I enable mass approval of Timesheet Splits?

## Answer

In order to proceed with the mass approval of Timesheet Splits, you must enable two custom settings as described below.

1. Go to **Setup > Custom Settings > Klient Configuration**.
2. Check the box next to **Enable Split Approval Process**. This will allow you to approve Timesheets at the Timesheet Split level.
3. Check the box next to **Mass Timesheet Approval By Split**. This will allow you to approve Timesheets at the Timesheet Split level from the Mass Timesheet Approval process.
4. Click **Save**.

> **Note:** The Approval Process must still be created on the **Timesheet **object. All individual Timesheet Splits will require approval from the same approver(s) as defined in the Timesheet Approval Process. Indvidual Timesheet Splits' approval cannot be routed to different approvers. The parent Timesheet will continue to show a **Submitted **Approval Status until each of its Timesheet Splits have been approved. Once all Timesheet Splits are approved, the parent Timesheet Approval Status is automatically set to **Approved**.

Enabling **Mass Timesheet Approval By Split** will change the visual of Timesheet Approval, displaying a list of individual Timesheet Splits.
