---
title: "Project Closure - eLearning"
type: "eLearning"
feature: "Project Closure"
category: "Project Management"
published: "2026-09-16"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMLNKA4"
keywords: "project closure training, close project course, elearning, assignment cleanup training, resource forecast hygiene"
---

# Project Closure - eLearning

> A four-lesson course on closing projects in Klient PSA: why closure matters to the forecast, the Close Project page, choosing a cleanup mode, and what closure protects.

*eLearning · [Project Closure](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMLNKA4)*

---

eLearning

# Project Closure

**Audience:** project managers, delivery leads, and PSA administrators
**Duration:** approximately 20 minutes
**Prerequisites:** familiarity with Klient Projects, assignments, and the Resource Planner

## Learning objectives

- Explain why an unclosed project distorts resource forecasting
- Close a project using the Close Project action
- Choose the right cleanup options for a given situation
- Describe what closure protects and what it deliberately leaves alone
- Recognise when a project is large enough to behave differently

## Lesson 1 — Why closing a project matters

A finished project that has not been properly closed keeps its assignments open and its future scheduled hours booked. The Resource Planner does not know the work is over — it still shows those hours against your people.

The effect compounds. Every stale project adds phantom demand, and capacity planning degrades until someone cleans it up by hand, assignment by assignment.

### Knowledge check

**Q:** A project finished in March. In June the Resource Planner still shows its resources as booked. What is the most likely cause?
**A:** The project was never closed, so its assignments remain open and its future scheduled hours are still counted in the forecast.

## Lesson 2 — The Close Project page

The **Close Project** action sits in the action overflow menu on a Klient Project and opens a full page in three sections.

![Top of the Close Project page showing the open financial items warning listing draft invoices, an active recurring billing schedule and unsubmitted timesheets, above collapsed Project assignments and Task assignments sections](https://klient.com/wp-content/uploads/2026/09/project-closure-impact-summary.png)

### What's on this project

Expandable counts of open project and task assignments. If the project has open financial items — draft invoices, recurring billing schedules, prepayment balances, unbilled expenses, unapproved expense reports, unsubmitted timesheets — they are listed here with links.

**Key point:** that panel is informational. Closing does not block on those items and does not change them.

### How to close it

Two decisions: the status to close the project as, and the **Close Project Date** — the cutoff that drives all cleanup.

### Regardless of your choices, closing always:

- Archives the project
- Locks time entry
- Stamps the Close Project Date as the Completion Date

### Knowledge check

**Q:** A project has two draft invoices and a monthly recurring billing schedule. You close it. What happens to them?
**A:** Nothing. They are reported for awareness but never changed — and the recurring schedule keeps generating invoices until someone deactivates it separately.

## Lesson 3 — Choosing what happens to assignments

| Option | Choose it when |
| --- | --- |
| **Close assignments** | The default. Keeps the record of who was on the project, removes scheduled hours after the close date, and ends assignments still running on it |
| **Align schedules to logged hours** | The forecast is the problem. Matches booked time to what was actually worked, over a range you pick |
| **Delete open assignments + schedules** | The assignments were never real. Only removes ones that had not started by the close date |

**Close and Align can be combined.Delete replaces the other two** — a record cannot be both deleted and closed.

![The Close Project page with Align schedules to logged hours ticked, showing the Clear From and Clear Until date pair and four totals reading 568 scheduled and 104 logged hours](https://klient.com/wp-content/uploads/2026/09/project-closure-align-range-scaled.png)

### Knowledge check

**Q:** You tick Delete, then also tick Close. What happens?
**A:** They are mutually exclusive — Delete replaces the other two options, and selecting Close clears it. A record cannot be both deleted and closed.

## Lesson 4 — Protections and large projects

### Three things closure will not do

1. **Purge logged hours.** Schedule rows with time logged after the cutoff are always kept
2. **Delete started work.** Delete only removes assignments that had not started by the close date
3. **Delete logged time.** Time entries are untouched in every mode

### When projects get large

Small projects close atomically — if anything fails, everything rolls back. Very large projects cannot, because no single transaction can delete that many rows. The archive applies immediately and cleanup runs as a background job chain. If a phase fails, the chain stops and writes a Klient Log record named **ProjectClosureBatch**. Re-running Close Project is the supported recovery.

At that scale the impact figures also become estimates rather than exact counts, and the page says so.

**Align** is unavailable on very large projects — it cannot be offloaded to a background job the way Close and Delete can.

![The Align schedules to logged hours option disabled, explaining the project has 8840 task-schedule rows which is too many to align in a single transaction, directing the closer to Close or Delete](https://klient.com/wp-content/uploads/2026/09/project-closure-align-blocked.png)

### Knowledge check

**Q:** A resource logged 6 hours last week against a task, and the Close Project Date is set before that week. Are those hours removed?
**A:** No. Logged hours are never purged, and there is no option to override that.

## Course summary

- Closing a project is what keeps the resource forecast honest
- The Close Project page previews the impact before you commit
- Close, Align and Delete serve different situations; Close and Align combine, Delete replaces them
- Logged time and started work are always protected
- Large projects close in the background — check Klient Log if something looks incomplete

## Further reading

- [Project Closure Quick Start Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMGXKA4)
- [Project Closure Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMI9KAO)
- [Project Closure Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMJlKAO)
