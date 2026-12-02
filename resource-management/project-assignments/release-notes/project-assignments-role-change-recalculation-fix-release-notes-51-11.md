---
title: "Project Assignments - Role Change Recalculation Fix - Release Notes - 51.11"
type: "Release Notes"
feature: "Project Assignments"
category: "Resource Management"
published: "2026-08-10"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AqoXKAS"
keywords: "timesheet recalculation, project assignment role change, timesheet performance, resource role, Salesforce PSA timesheets"
---

# Project Assignments - Role Change Recalculation Fix - Release Notes - 51.11

> A resource role change now recalculates only that resource's timesheet entries, so role changes complete reliably on large projects.

*Release Notes · [Project Assignments](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AqoXKAS)*

---

Release 51.11 — Fix

# Project Assignments: Role Change Recalculation Fix

**Fixed:** Changing a resource's role on a project now recalculates only that resource's timesheet entries instead of reprocessing the entire project's timesheet history, so role changes complete reliably even on large, long-running projects with years of accumulated timesheets.

#### 🚨 Upgrade Considerations 🚨

- **Behavior change:** A role change on a Project Assignment now recalculates only the timesheet entries of the resource whose role changed. Previously the recalculation covered every resource on the project.
- **What this means:** If your team relied on a role change to refresh rates or hours for the whole project, that side effect no longer occurs. Trigger a full recalculation explicitly when you need one.
- **Existing data is not reprocessed.** The narrower scope applies to role changes made after upgrading; timesheets left unrecalculated by previously failed or aborted jobs are not corrected automatically.
- **Action:** On large projects where a role-change recalculation previously failed or was manually aborted, verify the affected resource's timesheet rates and re-run the recalculation if the figures look stale.

*Release 51.11 — August 20, 2026*
