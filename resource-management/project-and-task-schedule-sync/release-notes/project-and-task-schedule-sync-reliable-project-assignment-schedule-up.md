---
title: "Project & Task Schedule Sync - Reliable Project Assignment Schedule Update - Release Notes - 51.11"
type: "Release Notes"
feature: "Project & Task Schedule Sync"
category: "Resource Management"
published: "2026-08-10"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Aqq9KAC"
keywords: "schedule sync, task assignment schedule, project assignment schedule, sync project task schedules, resource capacity, resource management, Salesforce"
---

# Project & Task Schedule Sync - Reliable Project Assignment Schedule Update - Release Notes - 51.11

> Adding new Task Assignment Schedules now reliably updates Project Assignment Schedules when schedule sync is enabled.

*Release Notes · [Project & Task Schedule Sync](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000Aqq9KAC)*

---

Release 51.11 — Fix

# Project & Task Schedule Sync: Reliable Update of Project Assignment Schedules

**Fixed:** On projects with schedule sync enabled, adding new Task Assignment Schedules now reliably updates the corresponding Project Assignment Schedules. Previously the sync could be skipped silently in some sequences of edits, leaving the two out of sync until the schedule was re-saved.

#### 🚨 Upgrade Considerations 🚨

- **Applies to projects with "Sync Project/Task Schedules" enabled.** Orgs that do not use schedule sync are unaffected.
- **Existing mismatches are not repaired.** The fix prevents the silent skip going forward; Task Assignment Schedules and Project Assignment Schedules that already drifted apart before the upgrade stay as they are.
- **Action:** On affected projects, compare Task Assignment Schedules against Project Assignment Schedules and re-save any Task Assignment Schedule that is out of sync — re-saving triggers the sync and corrects the data. Because the old failure produced no error and no log entry, mismatches are only visible by comparing the two directly or by spotting downstream capacity, costing, or billing discrepancies.

*Release 51.11 — August 20, 2026*
