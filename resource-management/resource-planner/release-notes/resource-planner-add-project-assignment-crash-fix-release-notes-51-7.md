---
title: "Resource Planner - Add Project Assignment Crash Fix - Release Notes - 51.7"
type: "Release Notes"
feature: "Resource Planner"
category: "Resource Management"
published: "2026-06-08"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N3000000AFXFKA4"
keywords: "adding project assignment error, project row disappears resource planner, scheduler crashes adding assignment, resource planner ui error, project vanishes from scheduler, add pa breaks planner, grouped by project add assignment error, row missing after adding assignment"
---

# Resource Planner - Add Project Assignment Crash Fix - Release Notes - 51.7

*Release Notes · [Resource Planner](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N3000000AFXFKA4)*

---

51.7 Release — Fix

# Resource Planner: Add Project Assignment Crash Fix

**Fixed:** Adding a Project Assignment to a resource in the Global Resource Planner no longer raises a UI error or causes the project row to vanish from the scheduler.

#### What was happening

With the planner grouped by Project and the **See in hours**, **Hide Placeholder**, and **Hide Empty Rows** toggles on, adding a Project Assignment to a resource threw a UI error and the project row disappeared. Reproducing it required a resource already scheduled across multiple projects.

### The fix

A helper that recursively stripped empty `children` arrays from scheduler sections (intended to prevent spurious expand icons) was running before re-render. When the newly added Project Assignment temporarily had no children, the `children` property was deleted and the scheduler couldn't reattach the row. That cleanup is now disabled in the new-PA path so newly added rows render correctly.

**No new fields, settings, or permissions. No upgrade action required.**

*Release 51.7*
