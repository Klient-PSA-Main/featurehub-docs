---
title: "Mass Timesheet Operations - Moving Time to Unassigned Projects Fix - Release Notes - 51.11"
type: "Release Notes"
feature: "Mass Timesheet Operations"
category: "Time & Expense"
published: "2026-08-10"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AvGLKA0"
keywords: "mass timesheet operations, too many soql queries, governor limit, move time, project assignment, task assignment, multiple project roles, split editor, unassigned project"
---

# Mass Timesheet Operations - Moving Time to Unassigned Projects Fix - Release Notes - 51.11

> Moving timesheet entries to a project or task the resource is not assigned to no longer fails with a system limit error; the missing assignments are now created in a separate step first.

*Release Notes · [Mass Timesheet Operations](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AvGLKA0)*

---

Release 51.11 — Fix

# Mass Timesheet Operations: Moving Time to Projects a Resource Isn't Assigned To

**Fixed:** Moving timesheet entries to a project or task a resource isn't assigned to no longer fails partway through. Klient now creates the missing project and task assignments as a separate step before saving the entries, so the move completes instead of stopping with a system limit error.

- Moves that need new project or task assignments no longer fail with a *“Too many SOQL queries”* error, even when several resources and a couple of weeks of entries are moved together.
- Moving two or more resources onto the same task no longer fails with an error about multiple project roles — each entry now keeps the role from that resource's own assignment.

#### 🚨 Upgrade Considerations 🚨

- The move now saves in two steps: the missing project and task assignments are created first, then the entries are moved. If the second step does not complete, the new assignments remain in place — repeating the move reuses them rather than creating duplicates.

*Release 51.11 — August 20, 2026*
