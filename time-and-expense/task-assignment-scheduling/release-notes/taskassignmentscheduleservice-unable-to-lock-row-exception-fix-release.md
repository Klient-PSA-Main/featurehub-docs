---
title: "TaskAssignmentScheduleService - UNABLE_TO_LOCK_ROW Exception Fix - Release Notes - 51.7"
type: "Release Notes"
feature: "Task Assignment Scheduling"
category: "Time & Expense"
published: "2026-06-08"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AHyrKAG"
keywords: "TaskAssignmentScheduleService, UNABLE_TO_LOCK_ROW, scheduled jobs, exception, locking"
---

# TaskAssignmentScheduleService - UNABLE_TO_LOCK_ROW Exception Fix - Release Notes - 51.7

> Bug fix for TaskAssignmentScheduleService UNABLE_TO_LOCK_ROW exceptions during scheduled task assignment processing

*Release Notes · [Task Assignment Scheduling](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AHyrKAG)*

---

Release 51.7 — Fix

# TaskAssignmentScheduleService: UNABLE_TO_LOCK_ROW Exception Fix

**Fixed:** TaskAssignmentScheduleService no longer throws UNABLE_TO_LOCK_ROW exceptions during scheduled task assignment processing. Schedule syncing now runs in a retrying Queueable that acquires a lock on the parent Project record before updating child records, eliminating the duplicate Apex exception emails previously caused by concurrent lock contention.

*Release 51.7*
