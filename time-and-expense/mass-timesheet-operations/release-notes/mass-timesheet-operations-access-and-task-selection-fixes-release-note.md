---
title: "Mass Timesheet Operations - Access & Task Selection Fixes - Release Notes - 51.9.2"
type: "Release Notes"
feature: "Mass Timesheet Operations"
category: "Time & Expense"
published: "2026-06-30"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AZ2vKAG"
keywords: "mass timesheet operations, permission set, without sharing, disable completed tasks, move destination, bill rate validation, negative rate, timesheet console"
---

# Mass Timesheet Operations - Access & Task Selection Fixes - Release Notes - 51.9.2

> Mass Timesheet Operations refinements: authorized users can operate across all teams/resources, completed tasks follow the Disable Completed Tasks setting as move targets, and bill-rate validation is clearer.

*Release Notes · [Mass Timesheet Operations](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AZ2vKAG)*

---

Release 51.9.2 — Fix

# Mass Timesheet Operations: Access & Task-Selection Fixes

**Fixed:** Further refinements to Mass Timesheet Operations from early-adopter feedback — covering who can act on time across teams, which tasks are valid move destinations, and bill-rate validation.

- Users with the Mass Timesheet Operations permission set can now view and operate on every team and resource's time in the console, instead of being limited by their individual record-level access.
- The move-destination task list now follows your org's **Disable Completed Tasks** setting — completed tasks stay selectable unless that setting is on (matching My Timesheets).
- Entering a negative Bill Rate now shows a clearer message, and each rate shows a badge indicating whether it's the standard rate, a set rate, or invalid.

#### 🚨 Upgrade Considerations 🚨

- The **Mass Timesheet Operations** permission set was expanded and the console now reads time data in a system context. Review who holds the permission set — holders can view and act on timesheet data beyond their own record-level access.

*Release 51.9.2*
