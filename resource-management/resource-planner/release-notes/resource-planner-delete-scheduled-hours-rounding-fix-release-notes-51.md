---
title: "Resource Planner - Delete Scheduled Hours Rounding Fix - Release Notes - 51.7"
type: "Release Notes"
feature: "Resource Planner"
category: "Resource Management"
published: "2026-06-08"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N3000000AFSPKA4"
keywords: "resource cannot be assigned a negative amount of hours, can't delete scheduled hours, negative hours error deleting schedule, delete schedule blocked validation, hour cannot be negative error, rounding error scheduled hours, remove scheduled hours fails, task assignment schedule delete error"
---

# Resource Planner - Delete Scheduled Hours Rounding Fix - Release Notes - 51.7

*Release Notes · [Resource Planner](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N3000000AFSPKA4)*

---

51.7 Release — Fix

# Resource Planner: Delete Scheduled Hours Rounding Fix

**Fixed:** Deleting Task Assignment Schedules from the Resource Planner no longer fails with *"Resource cannot be assigned a negative amount of hours"* when the assignment's stored total hours differ slightly from the displayed rounded value due to floating-point math.

#### What was happening

When a Task Assignment showed `5.00` hours in the UI but stored `4.9964` underneath, deleting the schedule on the planner triggered the `Hour_cannot_be_negative` validation rule. The diff-based recalculation produced a tiny negative remainder (e.g. `-0.0036`) instead of zero, so the delete was blocked.

### The fix

In the `TaskAssignmentService` schedule-delete path, near-zero negative remainders (between `-0.01` and `0`) are now clamped to `0`. The `Hour_cannot_be_negative` validation rule remains fully active for all other scenarios — direct edits, schedule creation, and any larger negative values.

**No new fields, settings, or permissions. No upgrade action required.**

*Release 51.7*
