---
title: "Resource Planner - Assignment Schedule Deletion Sync Fix - Release Notes - 51.11"
type: "Release Notes"
feature: "Resource Planner"
category: "Resource Management"
published: "2026-09-08"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000FjL0KAK"
keywords: "resource planner, task assignment schedule, project assignment schedule, delete schedule, assignment schedule sync, resource management, Salesforce"
---

# Resource Planner - Assignment Schedule Deletion Sync Fix - Release Notes - 51.11

> Deleting a Task Assignment Schedule in the Resource Planner now also removes the related Project Assignment Schedule.

*Release Notes · [Resource Planner](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000FjL0KAK)*

---

Release 51.11 — Fix

# Resource Planner: Assignment Schedule Deletion Now Stays in Sync

**Fixed:** Deleting a Task Assignment Schedule in the Resource Planner now also removes the related Project Assignment Schedule, so the two stay in sync. Previously the Project Assignment Schedule was left behind.

#### 🚨 Upgrade Considerations 🚨

- **Behavior change:** Deleting a Task Assignment Schedule now also deletes its related Project Assignment Schedule. This cascade did not happen before, so a delete removes more data than it used to.
- **Existing orphaned records are not cleaned up.** The fix applies to deletions performed after upgrading. Project Assignment Schedules already orphaned by earlier deletions remain in place.
- **Action:** Review Project Assignment Schedules on long-running projects for records with no matching Task Assignment Schedule, and remove them so capacity, costing, and billing figures are accurate.

*Release 51.11 — August 20, 2026*
