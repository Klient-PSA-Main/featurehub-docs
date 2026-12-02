---
title: "PLANNY1 - Bulk Update and Hours Fixes - Release Notes - 0.14.0"
type: "Release Notes"
feature: "PLANNY1"
category: "AI Agents"
published: "2026-10-01"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cVVp0AM"
keywords: ""
---

# PLANNY1 - Bulk Update and Hours Fixes - Release Notes - 0.14.0

> Bulk updates now say exactly how many tasks they change, and Project Health's hours add up.

*Release Notes · [PLANNY1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0JR000000cVVp0AM)*

---

Release 0.14.0 — Fix

# PLANNY1: Bulk Update and Hours Fixes

Bulk updates now say exactly how many tasks they change, and Project Health's hours add up.

- **Completing phases:** before, closing a phase also closed the tasks beneath it unannounced; now PLANNY1 names them, asks first, and reports every task changed.
- **Hours:** before, logged hours were shown with the actual-hours variance, so the numbers didn't add up; now each figure has its own variance.
- **Project names:** before, bulk and project updates treated an exact name like "v1" as matching "v12" too; now the exact name wins.
- **Due soonest:** before, asking which tasks are due soonest could leave out overdue ones; now they are listed first.

#### 🚨 Upgrade Considerations 🚨

- **Admin action:** after upgrading, deactivate and reactivate the PLANNY1 agent so it uses the updated topics and actions.
- **No admin action required:** a bulk update on a named project now runs on the first request, and PLANNY1 asks only when it would also close the work beneath a phase.

*Release 0.14.0*
