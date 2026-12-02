---
title: "My Timesheet - PAS Total Column Fix - Release Notes - 51.7"
type: "Release Notes"
feature: "My Timesheets"
category: "Time & Expense"
published: "2026-06-08"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N3000000AFVdKAO"
keywords: "my projects total showing zero, total column not adding up, weekly hours total wrong, project assignment summary total blank, row total stuck at 0.00, hours not summing my projects, pas component total incorrect, total column always zero"
---

# My Timesheet - PAS Total Column Fix - Release Notes - 51.7

*Release Notes · [My Timesheets](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N3000000AFVdKAO)*

---

51.7 Release — Fix

# My Timesheet: PAS Total Column Fix

**Fixed:** On the My Timesheet PAS Component (My Projects table), the row **TOTAL** column now correctly displays the sum of the daily PAS hours instead of always showing `0.00`.

#### What was happening

With the PAS Component toggled ON, daily hours rendered correctly across the week — but the TOTAL column for each row stayed at `0.00`. The row-sum logic was reading the cell value from `input[type=hidden]`, which collided with the hidden viewstate input that `apex:inputField` injects, so jQuery returned the wrong element and parsed an empty value.

### The fix

- The row sum now reads from the **visible editable input** (`input.hrField, input.weekHrField`), with a fallback to the read-only output span when the cell isn't editable.
- `formatPASInputFields()` now runs **before** `calculatePASRowsSum()` so values are normalized to two decimals before being summed, not after.

**No new fields, settings, or permissions. No upgrade action required.**

*Release 51.7*
