---
title: "🔥 Mass Timesheet Operations - Editable Billable Flag - Release Notes - 51.11"
type: "Release Notes"
feature: "Mass Timesheet Operations"
category: "Time & Expense"
published: "2026-08-10"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Av8HKAS"
keywords: "mass timesheet operations, billable, non-billable, billable flag, approved time, split editor, bulk edit, timesheet detail, invoicing"
---

# 🔥 Mass Timesheet Operations - Editable Billable Flag - Release Notes - 51.11

> Administrators can now correct the Billable flag on selected timesheet entries in the Split Editor, including already-approved time, without rejecting and re-approving.

*Release Notes · [Mass Timesheet Operations](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Av8HKAS)*

---

Release 51.11 — Update

# 🔥 Mass Timesheet Operations: Editable Billable Flag

**What changed:** Administrators can now correct the Billable flag on selected timesheet entries directly in the Split Editor — including time that has already been approved — instead of rejecting and re-approving each timesheet first.

- Set **Billable** to *Billable* or *Non-Billable* in the bulk edit panel, or leave *Keep existing* to make no change. The confirmation screen shows each change as a before/after line.
- Approved entries keep their Approved status through the change, so the reject → edit → re-approve workaround is no longer needed. Invoiced time remains protected.
- Entries whose Billable value changes are moved onto their own timesheet detail, so billable and non-billable time never mix on a single detail.

#### 🚨 Upgrade Considerations 🚨

- The read-only **Billable** column showing each row's current value appears only if an administrator adds it to the Split Editor field set. The bulk-edit Billable dropdown works either way.
- Because each Billable change creates a separate timesheet detail, reports that group by timesheet detail may show more detail lines after a bulk Billable correction.

**Learn more:** [Mass Timesheet Operations Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Aq5NKAS)

*Release 51.11 — August 20, 2026*
