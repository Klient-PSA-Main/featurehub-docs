---
title: "Project Closure - Quick Start Guide"
type: "Quick Start Guide"
feature: "Project Closure"
category: "Project Management"
published: "2026-09-16"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMGXKA4"
keywords: "close a project, project closure quick start, how to close project, archive project, clean up assignments, cutoff date, close project date"
---

# Project Closure - Quick Start Guide

> Close a project in Klient PSA in five steps: open the project, launch Close Project, review what is still open, set the status and close date, choose how assignments are cleaned up, and confirm.

*Quick Start Guide · [Project Closure](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMGXKA4)*

---

Quick Start Guide

# Project Closure

This guide walks through closing a project end to end. It takes about two minutes on a typical project.

**Before you start:** you need the **Close Project** action on your Klient Project layout and the *Klient All Apex Classes and VF pages* permission set. If you don't see the button, see the [Project Closure Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMJlKAO).

## Step 1 — Open the project and click Close Project

Navigate to the Klient Project record you want to close. **Close Project** sits in the action overflow menu — click the dropdown arrow at the end of the action bar to find it.

The action opens a full page rather than a small panel — in a console app it opens as its own workspace tab. There is plenty to read before you commit, and it needs the room.

![The action menu on a Klient Project record with the Close Project item highlighted at the foot of the list](https://klient.com/wp-content/uploads/2026/09/project-closure-action-button-scaled.png)

## Step 2 — Read "What's on this project"

The top section tells you what closing will actually touch. **Project assignments** and **Task assignments** each show a count — expand either to see the individual rows: resource, role, status, dates, **Scheduled after close date**, and **Logged** hours. Each row links to the record if you want to inspect it first.

If the project has **open financial items** — draft or sent invoices, active recurring billing schedules, an unapplied prepayment balance, unbilled expenses, unapproved expense reports, or unsubmitted timesheets — a warning panel lists them, each with a link to the records.

**Read this panel, but don't wait for it.** Closing does not block on these items and does not change them. Two consequences are worth noting: recurring billing schedules keep generating invoices unless you deactivate them separately, and closing locks time entry, so unsubmitted timesheets can no longer be submitted against the project.

![Top of the Close Project page showing the open financial items warning listing draft invoices, an active recurring billing schedule and unsubmitted timesheets, above collapsed Project assignments and Task assignments sections](https://klient.com/wp-content/uploads/2026/09/project-closure-impact-summary.png)

## Step 3 — Set the status and the close date

**Close the project as** — pick the status the project should end in. The list comes from your org's own Project Status picklist, so whatever your team uses is what you'll see.

**Close Project Date** — the cutoff that drives everything below it. Assignments and schedules dated *after* this date are handled per your cleanup choice; rows dated *on* the date itself are kept.

The date defaults inside the project's own start and end dates. Real projects overrun, so you *can* pick a date outside that range — you'll get a warning and a checkbox to confirm you meant it.

### Whichever options you choose, closing also:

- **Archives the project**
- **Locks time entry**, so no further hours can be logged against it
- **Stamps the Close Project Date as the project's Completion Date**

![The Close the project as picklist beside the Close Project Date field, above the note listing that closing archives the project, locks time entry and stamps the Completion Date](https://klient.com/wp-content/uploads/2026/09/project-closure-status-and-date.png)

## Step 4 — Choose what happens to assignments and schedules

Three tick boxes, not a single choice:

- **Close assignments (set to Closed)** — the default. Assignments stay on the project and are marked Closed. Scheduled hours after the Close Project Date are removed, and assignments still running on that date are set to end on it
- **Align schedules to logged hours** — scheduled hours are matched to the hours actually logged, across dates you pick. The original plan is overwritten
- **Delete open assignments + schedules** — Project and Task Assignments that have *not started* by the Close Project Date are deleted. Ones that have started are kept and closed, so no real work is lost. This cannot be undone

**Close and Align can be combined.Delete replaces the other two** — a record cannot be both deleted and closed.

### If you choose Align

An **Align range** panel appears with **Clear From** and **Clear Until** dates, prefilled with sensible defaults and backed by four running totals. Change either date and the totals recalculate, so you can see exactly what the window covers before committing.

These dates are yours to choose and are **not limited by the Close Project Date**. They are the same two dates and the same totals as the standalone *Align Schedule with Logged Hours* screen — the two cannot disagree about the same project.

![The Close Project page with Align schedules to logged hours ticked, showing the Clear From and Clear Until date pair and four totals reading 568 scheduled and 104 logged hours](https://klient.com/wp-content/uploads/2026/09/project-closure-align-range-scaled.png)

## Step 5 — Review and confirm

The **ON CLOSING** panel summarises what will happen, recalculating as you change your choices. If any hours were already logged after the close date, a table lists them by task.

Those schedule rows are kept as-is — logged time is never purged. When you're satisfied, click **Close Project**. **Cancel** leaves without closing anything.

![The ON CLOSING panel listing what closure will remove, the table of hours already logged after the close date by task, and the Cancel and Close Project buttons](https://klient.com/wp-content/uploads/2026/09/project-closure-confirmation.png)

## If something looks wrong afterwards

You can run **Close Project** again on an already-archived project. It re-runs the cleanup — useful if assignments were added after the fact, or if you'd rather have used a different mode. The page warns you that the project is already archived before you proceed.

## Next steps

- [Project Closure Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMI9KAO) — every control, option, and rule in detail
- [Project Closure Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMJlKAO) — setup, permissions, and behaviour on very large projects
- [Project Closure Release Notes 51.12](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMEvKAO) — what shipped
