---
title: "My Timesheets - Split by Month Missing Hours Fix - Release Notes - 51.16"
type: "Release Notes"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-11-24"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dw8z0AA"
keywords: "My Timesheets, Enable Timesheet Split By Month, split by month, cross-month week, missing hours, Klient Mobile, timesheet totals, Disable Timesheet Day Range Guard"
---

# My Timesheets - Split by Month Missing Hours Fix - Release Notes - 51.16

> Before, on a week split by month, hours entered for the other month's days on an existing row, for example from Klient Mobile, were saved but left out of timesheet totals and invoices. Now, every hour lands on the right 

*Release Notes · [My Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dw8z0AA)*

---

Release 51.16 — Fix

# My Timesheets: Split by Month Missing Hours Fix

Before, on a week split by month, hours entered for the other month's days on an existing row, for example from Klient Mobile, were saved but left out of timesheet totals and invoices. Now, every hour lands on the right month's row and counts.

**Users will notice:** in Klient Mobile, when you edit a row on a week split by month, the other month's days are greyed out, so those hours are entered on the other month's row.

#### 🚨 Upgrade Considerations 🚨

- **Admin action:** if an integration or data load writes timesheet hours on a day outside a row's dates, that save is now refused; to let it keep running until it is corrected, check Disable Timesheet Day Range Guard in Setup → Custom Settings → Klient Trigger Settings.

*Release 51.16 — December 16, 2026*
