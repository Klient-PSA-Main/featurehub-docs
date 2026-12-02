---
title: "Project Closure - Feature Spotlight"
type: "Feature Spotlight"
feature: "Project Closure"
category: "Project Management"
published: "2026-11-04"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dvzJ0AQ"
keywords: "project closure, close a project in Salesforce, Klient PSA project closure, archive project, clean up resource forecast, remove future scheduled hours, close project assignments, align schedules to logged hours, lock time entry, Salesforce PSA project management"
---

# Project Closure - Feature Spotlight

> Close a finished project in one step: archive it, lock time entry and clear its leftover assignments and future hours from the Resource Planner, with a preview first.

*Feature Spotlight · [Project Closure](README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000dvzJ0AQ)*

---

Klient Feature Spotlight

# Klient PSA - Project Closure: Close a project and clean up its forecast in one step

Archive a finished Salesforce project, lock time entry and clear its leftover assignments and future hours from the Resource Planner, with a preview before anything changes.

When a project ends, it rarely ends cleanly. Assignments stay open, hours stay booked into future weeks, and the Resource Planner keeps showing people as busy on work that is over. Someone has to find every leftover record and fix it by hand, and until they do, the capacity forecast is wrong.

Klient PSA - Project Closure does that clean-up as one controlled operation inside Salesforce. From the Klient Project record, the Close Project action opens a single page that shows what is still open on the project, lets you choose how to close it, and lets you choose what happens to its assignments and schedules.

Project managers and PMO teams get an accurate forecast the day a project closes, and nobody loses the hours that were actually logged.

## See Everything Still Open Before You Close

The Close Project page is laid out in three sections, top to bottom, with a confirmation at the end. Nothing changes until you confirm.

### What is on this project

Open project assignments and task assignments are listed with resource, role, status, dates, the hours still scheduled after the cutoff and the hours already logged. A separate panel lists open financial items, such as invoices still in Draft or Sent, active billing schedules, an unapplied prepayment, unbilled expenses and draft timesheets. Closing does not block on these and does not change them: the panel makes them visible at the moment of closing instead of later.

### How to close it

Pick the status the project ends in from your org's own Project Status values, and a Close Project Date. That date is the cutoff for everything that follows, and it becomes the project's Completion Date.

### What to do with assignments and schedules

Choose one or more clean-up options:

1. **Close assignments**: they stay on the project, marked Closed, and their scheduled hours after the cutoff are removed.
2. **Align schedules to logged hours**: scheduled hours are matched to the hours actually logged, across a date range you pick.
3. **Delete open assignments and schedules**: assignments that had not started by the Close Project Date are deleted. This replaces the other two options and cannot be undone.
4. **Confirm**: the project is archived, time entry is locked, the Completion Date is set and the status you chose is applied.

## Key Benefits for Project and Resource Managers

#### A Resource Planner forecast you can trust

Future hours booked on a closed project are removed from the forecast. People show as free when they really are.

#### Real work is protected

Logged hours are never purged, started work is never deleted, and time entries are untouched in every mode. Schedule rows that carry hours logged after the cutoff are always kept.

#### No surprises after closing

Open invoices, billing schedules and timesheets are shown on the same page before you confirm. Time entry is locked on the project, so no new hours land on it afterwards.

## How Project Managers Close a Project

A consulting project has delivered, but three resources still have hours scheduled for the next month.

#### The Traditional Workflow

Closing by hand means visiting every record:

1. Set the project status and completion date
2. Open each project assignment and end it
3. Open each task assignment and end it
4. Remove the future scheduled hours
5. Remember to stop time entry on the project

Slow, easy to miss a record, and the forecast stays wrong until the last one is fixed.

#### With Klient PSA - Project Closure

One page, one confirmation:

1. Click Close Project on the project record
2. Review what is open, pick the status and the Close Project Date
3. Choose the clean-up options and confirm

The project is archived, time entry is locked and the forecast is clean in the same step.

### What Changes

Closing a project becomes a single, previewed action instead of a checklist spread across dozens of records. The cutoff date drives every change, so what is removed and what is kept is predictable.

A project that was already closed can be closed again to apply a different clean-up option, or to handle assignments created after the first closure.

The result is a Resource Planner that reflects the work that is really ahead, and a clear record of when and how each project ended.

### Screenshots

![The full Close Project page showing all three sections: What's on this project, How to close it, and What to do with assignments and schedules, ending in the confirmation buttons](https://klient.com/wp-content/uploads/2026/09/project-closure-full-page-scaled.png)

The Close Project page: review, choose, confirm.

![The expanded Project assignments and Task assignments tables showing resource, role, status, dates, hours scheduled after the close date and hours logged](https://klient.com/wp-content/uploads/2026/09/project-closure-assignment-tables-scaled.png)

Every open assignment, with hours scheduled after the cutoff and hours logged.

![The Close Project page with Align schedules to logged hours ticked, showing the Clear From and Clear Until dates and the scheduled and logged hour totals](https://klient.com/wp-content/uploads/2026/09/project-closure-align-range-scaled.png)

Align schedules to logged hours across a date range you pick.

### Related Documentation

- [Project Closure Quick Start Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMGXKA4)
- [Project Closure Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMI9KAO)
- [Project Closure Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMJlKAO)
- [Project Closure Release Notes 51.12](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMEvKAO)

#### eLearning

- [Project Closure eLearning course](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMLNKA4)

Project Closure Feature Spotlight, Klient PSA
