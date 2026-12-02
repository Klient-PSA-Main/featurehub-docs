---
title: "Someone worked part of an approved full-week Time Off. How do I remove those days from their timesheet?"
type: "FAQ"
feature: "Time Off"
category: "Time & Expense"
published: "2026-11-17"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000ePcP0AU"
keywords: "worked during time off, remove time off days from timesheet, delete PTO hours, time off worked monday, shorten approved time off, partial time off, PTO lines timesheet, adjust time off hours on timesheet"
---

# Someone worked part of an approved full-week Time Off. How do I remove those days from their timesheet?

> Change the Time Off, not the timesheet: take it out of Approved, move its dates to the days really taken, and approve it again. The PTO lines follow.

*FAQ · [Time Off](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000ePcP0AU)*

---

## Question

Someone worked part of an approved full-week Time Off. How do I remove those days from their timesheet?

## Answer

Change the Time Off itself, not the timesheet. The PTO lines on the timesheet come from the approved Time Off, so they follow it.

An approved Time Off is locked: its **Start Date**, **End Date**, **Hours** and **Type** can no longer be changed. Take it out of Approved first:

1. Open the Time Off, set **Approval Status** to **--None--** and save. Klient PSA removes its PTO lines from the timesheet.
2. Change the dates to the days really taken off. For example, the person worked Monday and Tuesday of a Monday-to-Friday request: set **Start Date** to Wednesday. Check **Hours** before saving.
3. Submit it for approval again. Once it is approved, Klient PSA creates PTO lines for the new dates only.

The person then logs their Monday and Tuesday work on the timesheet as usual.

**Warning:** before version 51.11, taking a Time Off out of Approved fails with a locked-timesheet error when its week is on an approved timesheet. Upgrade, or first set that timesheet's **Approval Status** to **--None--**, and set it back to **Approved** once the Time Off is fixed.

See [How do I change or cancel an approved Time Off in Klient PSA?](https://krowsoftware.my.site.com/featurehub/article?urlName=change-or-cancel-approved-time-off) and [Time Off](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=time-off-object-reference&tab=helparticle).

Change the Time Off itself, not the timesheet. The PTO lines on the timesheet come from the approved Time Off, so they follow it.

An approved Time Off is locked: its **Start Date**, **End Date**, **Hours** and **Type** can no longer be changed. Take it out of Approved first:

1. Open the Time Off, set **Approval Status** to **--None--** and save. Klient PSA removes its PTO lines from the timesheet.
2. Change the dates to the days really taken off. For example, the person worked Monday and Tuesday of a Monday-to-Friday request: set **Start Date** to Wednesday. Check **Hours** before saving.
3. Submit it for approval again. Once it is approved, Klient PSA creates PTO lines for the new dates only.

The person then logs their Monday and Tuesday work on the timesheet as usual.

**Warning:** before version 51.11, taking a Time Off out of Approved fails with a locked-timesheet error when its week is on an approved timesheet. Upgrade, or first set that timesheet's **Approval Status** to **--None--**, and set it back to **Approved** once the Time Off is fixed.

See [How do I change or cancel an approved Time Off in Klient PSA?](https://krowsoftware.my.site.com/featurehub/article?urlName=change-or-cancel-approved-time-off) and [Time Off](https://krowsoftware.my.site.com/featurehub/feature-reference?featureName=time-off-object-reference&tab=helparticle).
