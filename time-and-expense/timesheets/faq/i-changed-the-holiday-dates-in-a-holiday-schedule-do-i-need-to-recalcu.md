---
title: "I changed the Holiday Dates in a Holiday Schedule. Do I need to recalculate the holiday timesheets?"
type: "FAQ"
feature: "Timesheets"
category: "Time & Expense"
published: "2026-09-29"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cFSf0AM"
keywords: "recalculate holiday timesheets, holiday date changed, update holiday hours, holiday schedule change, regenerate holiday entries, missing holiday entry, holiday dates"
---

# I changed the Holiday Dates in a Holiday Schedule. Do I need to recalculate the holiday timesheets?

> No: when you create, edit or delete a Holiday Date, Klient PSA updates the holiday entries on the affected timesheets automatically, including timesheets that are already submitted or approved, so there is nothing to run

*FAQ · [Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cFSf0AM)*

---

## Question

I changed the Holiday Dates in a Holiday Schedule. Do I need to recalculate the holiday timesheets?

## Answer

No: when you create, edit or delete a **Holiday Date**, Klient PSA updates the holiday entries on the affected timesheets automatically, including timesheets that are already submitted or approved, so there is nothing to run.

- **Edited a Holiday Date**, for example its date or **Hours Worked**: the existing entries for that holiday are removed and created again with the new values. If the date moves to another week, the entry moves with it.
- **Deleted a Holiday Date**: its entries are removed.
- **Added a Holiday Date**: entries are added to the matching timesheets.

If **Allow New Time Entry After Submit** is enabled, an entry that is added or recreated in a week whose timesheet is already submitted or approved goes on a new timesheet for that week instead.

If a resource is missing a holiday entry, for example because they became a timesheet user after the holiday was added, open the Holiday Date and save it again: its entries are removed and recreated for everyone on that Holiday Schedule who should have them, not only for that resource.

Holiday entries are created only when **Include Holidays on Timesheets** is enabled in the Klient Timesheet Configuration custom setting, and only for active resources who are timesheet users and whose **Utilization Start Date** and **Utilization End Date** cover the holiday. Placeholder resources and resources with an inactive user are skipped.

Question: I changed the Holiday Dates in a Holiday Schedule. Do I need to recalculate the holiday timesheets? Answer:

No: when you create, edit or delete a **Holiday Date**, Klient PSA updates the holiday entries on the affected timesheets automatically, including timesheets that are already submitted or approved, so there is nothing to run.

- **Edited a Holiday Date**, for example its date or **Hours Worked**: the existing entries for that holiday are removed and created again with the new values. If the date moves to another week, the entry moves with it.
- **Deleted a Holiday Date**: its entries are removed.
- **Added a Holiday Date**: entries are added to the matching timesheets.

If **Allow New Time Entry After Submit** is enabled, an entry that is added or recreated in a week whose timesheet is already submitted or approved goes on a new timesheet for that week instead.

If a resource is missing a holiday entry, for example because they became a timesheet user after the holiday was added, open the Holiday Date and save it again: its entries are removed and recreated for everyone on that Holiday Schedule who should have them, not only for that resource.

Holiday entries are created only when **Include Holidays on Timesheets** is enabled in the Klient Timesheet Configuration custom setting, and only for active resources who are timesheet users and whose **Utilization Start Date** and **Utilization End Date** cover the holiday. Placeholder resources and resources with an inactive user are skipped.
