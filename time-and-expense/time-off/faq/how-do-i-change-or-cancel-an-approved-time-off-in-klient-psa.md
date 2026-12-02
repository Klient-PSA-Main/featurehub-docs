---
title: "How do I change or cancel an approved Time Off in Klient PSA?"
type: "FAQ"
feature: "Time Off"
category: "Time & Expense"
published: "2026-10-20"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000d4bd0AA"
keywords: "change time off, cancel time off, delete approved time off, time off still on timesheet, pto line, recall time off, edit approved time off, changements de time off, effacer le time off, to split, to details, time off split, recall approved time off error, delete wrong time off"
---

# How do I change or cancel an approved Time Off in Klient PSA?

> Set the approved Time Off's Approval Status to --None-- first, then change it and submit it again, or delete it to cancel it.

*FAQ · [Time Off](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000d4bd0AA)*

---

## Question

How do I change or cancel an approved Time Off in Klient PSA?

## Answer

An approved Time Off is locked: its **Project Resource**, **Start Date**, **End Date**, **Hours** and **Type** can no longer be changed. To change it, take it out of Approved first.

**To change an approved Time Off**

1. Open the Time Off, set **Approval Status** to **--None--** and save. Klient PSA removes its PTO lines from the timesheet.
2. Change the dates, hours or type.
3. Submit it for approval again. Once it is approved, Klient PSA creates the new PTO lines.

**To cancel an approved Time Off**

Set its **Approval Status** to **--None--** first, then delete it. If something prevents Klient PSA from removing the PTO lines, the save shows the error and changes nothing. A delete can go through and leave the lines on the timesheet.

**If a PTO line stayed on the timesheet after a delete**

Find the PTO line whose **Time Off** field is blank. The quickest way is a **Timesheet Details** list view filtered on the resource, the week start date and **Is From PTO**, with the **Time Off** column shown. You can also open the resource’s Timesheet for that week, if its page lists Timesheet Details. Delete that line. Delete the line itself, not only its Timesheet Splits: while the line exists, Klient PSA rebuilds the splits from its hours. This works until the week is submitted.

**Warning:** before version 51.11, taking a Time Off out of Approved fails with a locked-timesheet error when its week is on an approved timesheet. Upgrade, or first set that timesheet’s **Approval Status** to **--None--**, and set it back to **Approved** once the Time Off is fixed. See [My Timesheets - Editing Approved Time Off and Holiday Dates Fix - Release Notes - 51.11](https://krowsoftware.my.site.com/featurehub/article?urlName=my-timesheets-editing-approved-time-off-holiday-dates-fix-release-notes-51-11).

For every Time Off field, see [Time Off](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=time-off-object-reference&tab=helparticle).

Question: How do I change or cancel an approved Time Off in Klient PSA? Answer: An approved Time Off is locked: its Project Resource, Start Date, End Date, Hours and Type can no longer be changed. To change it, take it out of Approved first. To change an approved Time Off 1- Open the Time Off, set Approval Status to Recalled and save. Klient PSA removes its PTO lines from the timesheet. 2- Change the dates, hours or type. 3- Submit it for approval again. Once it is approved, Klient PSA creates the new PTO lines. To cancel an approved Time Off Set it to Recalled first, then delete it. If something prevents Klient PSA from removing the PTO lines, Recalled shows the error and changes nothing. A delete can go through and leave the lines on the timesheet. If a PTO line stayed on the timesheet after a delete Find the PTO line whose Time Off field is blank. The quickest way is a Timesheet Details list view filtered on the resource, the week start date and Is From PTO, with the Time Off column shown. You can also open the resource’s Timesheet for that week, if its page lists Timesheet Details. Delete that line. Delete the line itself, not only its Timesheet Splits: while the line exists, Klient PSA rebuilds the splits from its hours. This works until the week is submitted. Warning: before version 51.11, recalling a Time Off whose week is on an approved timesheet fails with a locked-timesheet error. Upgrade, or take the timesheet out of Approved first. See My Timesheets - Editing Approved Time Off and Holiday Dates Fix - Release Notes - 51.11 (https://krowsoftware.my.site.com/featurehub/article?urlName=my-timesheets-editing-approved-time-off-holiday-dates-fix-release-notes-51-11). For every Time Off field, see Time Off (https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=time-off-object-reference&tab=helparticle).
