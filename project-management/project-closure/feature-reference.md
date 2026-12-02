---
title: "Project Closure - Feature Reference"
type: "Feature Reference"
feature: "Project Closure"
category: "Project Management"
published: "2026-10-14"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMI9KAO"
keywords: "project closure reference, close project page, assignment cleanup mode, align schedules, delete assignments, close project date, cutoff, milestone protection, logged hours protection, close time entry, completion date, archived, time entry checkbox, lock time entry"
---

# Project Closure - Feature Reference

> Complete reference for Klient PSA Project Closure: every control on the Close Project page, the three assignment cleanup modes, the protection rules, the fields written on close, and the limits that govern large projects

*Feature Reference · [Project Closure](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMI9KAO)*

---

Feature Reference

# Project Closure

Project Closure archives a Klient Project and cleans up the assignments and scheduled hours it leaves behind, in one operation. This reference covers every control and every rule.

## Launching the page

The **Close Project** action sits in the action overflow menu on the Klient Project record. It is a headless quick action whose only job is to route you to the full-page *Close Project* screen — in a console app that opens as its own workspace tab, and cancelling closes the tab; outside console it returns you to the project record.

The page is laid out in three sections, top to bottom, with a confirmation footer.

![The full Close Project page showing all three sections: What's on this project, How to close it, and What to do with assignments and schedules, ending in the confirmation buttons](https://klient.com/wp-content/uploads/2026/09/project-closure-full-page-scaled.png)

## Section 1 — What's on this project

### The assignment sections

Two collapsible sections, each headed with a count: **Project assignments (n)** and **Task assignments (n)**, counting records not already Closed. Expand either for the individual rows. Both tables carry the same columns:

- **Assignment** — links to the Project Assignment or Task Assignment record
- **Task** (task assignments only), **Resource**, **Role**, **Status**
- **Start Date**, **End Date**
- **Scheduled after close date** — hours still booked beyond the cutoff
- **Logged** — hours already recorded

When nothing is open the section reads *No open project assignments* or *No open task assignments*.

![The expanded Project assignments and Task assignments tables showing Assignment, Resource, Role, Status, Start Date, End Date, Scheduled after close date and Logged columns for five named resources](https://klient.com/wp-content/uploads/2026/09/project-closure-assignment-tables-scaled.png)

### The open financial items panel

Shown only when the project has any of the following outstanding, each with a link to the records:

- Invoices still **Draft** or **Sent**
- **Active recurring billing schedules** — these keep generating invoices unless deactivated separately
- An unapplied **prepayment balance**
- **Unbilled expense lines**
- **Unapproved expense reports**
- **Draft or unsubmitted timesheets** — closing locks time entry, so these can no longer be submitted against the project

**Closing does not block on these and does not change them.** The panel exists so that what remains outstanding is visible at the moment of closing rather than discovered later.

### Hours already logged after the cutoff

If time has been logged beyond the Close Project Date, a table lists the totals by task, and the page states that those schedule rows are kept as-is and will not be removed.

![The table listing 104 hours already logged after the Close Project Date, split 80 hours on Portal Build Authentication and 24 on Portal Build Account Dashboard, with the note that those schedule rows are kept](https://klient.com/wp-content/uploads/2026/09/project-closure-logged-hours-table-scaled.png)

## Section 2 — How to close it

### Close the project as

The status the project ends in. Options are read from the org's live **Project Status** picklist and validated server-side against active values, so the list stays correct however the picklist has been configured. It is not limited to a fixed Complete/Canceled pair.

### Close Project Date

The cutoff that governs everything in section 3.

- Assignments and schedules dated **after** this date are handled per the cleanup mode
- Rows dated **on** this date are kept
- It becomes the project's **Completion Date**

The field defaults inside the project's own start and end dates but is **not** constrained to that range. Choosing a date outside it raises a warning naming the consequence — the date is stamped as the Completion Date, and any assignment still open with no End Date has one set to it, a commitment running past the project's own end — plus an acknowledgement checkbox, restated on the confirmation screen.

![The warning shown when the Close Project Date falls outside the project's own start and end dates, with the acknowledgement checkbox the closer must tick](https://klient.com/wp-content/uploads/2026/09/project-closure-date-out-of-range.png)

### What closing always does

Independent of every option below, closing a project writes four fields on the Project, always in the closer's own transaction:

| Field | Value |
| --- | --- |
| Archived | true |
| Project Status | the chosen close status |
| Completion Date | the Close Project Date |
| Close Time Entry | true — no further hours can be logged |

**Close Time Entry** is set on the project only. Each assignment and task also has its own **Close Time Entry** checkbox, and closing does not change those, so they can still show unticked after the project is closed. That is expected: the project's checkbox is what stops time being logged against every task and assignment in it.

## Section 3 — What to do with assignments and schedules

### The three options

These are tick boxes, not a single choice.

| Option | Effect |
| --- | --- |
| **Close assignments (set to Closed)** | Assignments stay on the project and are marked Closed. Scheduled hours after the Close Project Date are removed, and assignments still running on that date are set to end on it |
| **Align schedules to logged hours** | Scheduled hours are matched to the hours actually logged, across dates you pick. The original plan is overwritten |
| **Delete open assignments + schedules** | Project and Task Assignments that have *not started* by the Close Project Date are deleted. Ones that have started are kept and closed, so no real work is lost. Cannot be undone |

### Combination rules

- **Close and Align can be selected together.**
- **Delete replaces the other two.** A record cannot be both deleted and closed.

### The Align range

Selecting Align reveals an **Align range** panel with **Clear From** and **Clear Until** — both required, prefilled with derived defaults — and four totals: scheduled and logged hours for the whole project, and for the chosen window. The in-range totals recalculate on every date change.

These dates are **not limited by the Close Project Date**. The panel draws from the same source as the standalone *Align Schedule with Logged Hours* screen, so the two cannot default to different ranges or quote different totals for the same project.

![The Close Project page with Align schedules to logged hours ticked, showing the Clear From and Clear Until date pair and four totals reading 568 scheduled and 104 logged hours](https://klient.com/wp-content/uploads/2026/09/project-closure-align-range-scaled.png)

## Protection rules

1. **Logged hours are never purged.** Schedule rows whose task and resource carry hours logged after the cutoff are always kept. There is no UI path to force-remove them.
2. **Started work is never deleted.** Delete only removes assignments that had not started by the Close Project Date.
3. **Logged time is never deleted.** Time entries themselves are untouched in every mode.

## Closing an already-closed project

Re-running Close Project on an archived project is supported and re-runs the cleanup. The page warns that the project is already archived before you proceed. This is the route to apply a different cleanup option, or to handle assignments created after the original closure.

## How it executes

Three behaviours change with the size of the project. They are governed by different limits, and it is worth keeping them apart.

### The close is always synchronous; the cleanup may not be

The archive — and Align, when selected — always run in the closer's own transaction, at any project size. Only the Close/Delete chain, the schedule purges and the optional task cancel can be handed to a background job, and only when the project is large enough. Above that point the project is archived immediately while its cleanup is still running.

### When Align becomes unavailable

Because Align must complete in a single transaction, it is disabled rather than deferred when a project has more than **5,000 tasks** or more than **8,000 task-schedule rows**. The reason is shown in place of its description.

![The Align schedules to logged hours option disabled, explaining the project has 8840 task-schedule rows which is too many to align in a single transaction, directing the closer to Close or Delete](https://klient.com/wp-content/uploads/2026/09/project-closure-align-blocked.png)

### When closure stops being atomic

A project small enough to close in one transaction runs under a single savepoint and rolls back as a unit if any part fails. Past the offload point it cannot: the cleanup runs as a batch, and each of its chunks is a separate transaction the savepoint cannot reach.

The offload is triggered by whichever comes first — roughly 8,000 rows in any single dimension, 9,000 future task-schedule rows, or **8,000 rows summed across all dimensions**. That last one catches projects that pass every individual check and would still exceed the platform's DML ceiling once every dimension is written in the same transaction. See the [Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMJlKAO) for the full table and for how a failed phase is reported.

### Above 2,000 future schedule rows the preview figures are estimates

This threshold is separate from the offload limits and much lower, so it is reached on moderately sized projects. Above roughly **2,000 future schedule rows** the preview stops netting protected rows out exactly — doing so would mean loading every row on each keystroke of the date field — and the ON CLOSING panel states plainly that it cannot check every week and that weeks already carrying logged time are still counted. Treat those numbers as an upper bound; below the cap they are exact.

## A note on the impact figures

The hours quoted are measured on the **project-assignment schedule**, not the sum of both schedule objects. A resource booked on a project has a Project Assignment Schedule row for the week, and Task Assignment Schedule rows holding those same hours against each task beneath it — adding them counts the same week twice. The panel therefore reports the two as separate lines that are never summed.

The project-assignment schedule is also what the Resource Planner draws its forecast from, so the figure quoted here agrees with the screen you will check afterwards. Task-level rows are still purged; they are simply not additional hours.

## Related

- [Project Closure Quick Start Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMGXKA4)
- [Project Closure Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMJlKAO)
- [Project Closure Release Notes 51.12](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMEvKAO)
