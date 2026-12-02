---
title: "💡 Project Closure - Close a Project and Clean Up Its Forecast - Release Notes - 51.12"
type: "Release Notes"
feature: "Project Closure"
category: "Project Management"
published: "2026-09-16"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMEvKAO"
keywords: "project closure, close project, archive project, assignment cleanup, schedule purge, resource forecast, align schedules, close time entry, completion date"
---

# 💡 Project Closure - Close a Project and Clean Up Its Forecast - Release Notes - 51.12

> New in 51.12: a Close Project action that archives a project, locks time entry, and clears its remaining assignments and future scheduled hours out of the Resource Planner forecast in one controlled operation.

*Release Notes · [Project Closure](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMEvKAO)*

---

Release 51.12 — New Feature

# Project Closure: Close a Project and Clean Up Its Forecast

New in 51.12: a Close Project action that archives a project, locks time entry, and clears its remaining assignments and future scheduled hours out of the Resource Planner forecast in one controlled operation.

- **Preview before you commit** — open project and task assignments expand to resource, role, dates, hours scheduled after the cutoff and hours logged, alongside a panel of open invoices, billing schedules, prepayments, expenses and timesheets that closing neither blocks on nor changes.
- **Choose how to close it** — pick any active Project Status value and a Close Project Date as the cutoff.
- **Choose what happens to assignments** — close them (marked Closed, scheduled hours after the cutoff removed), align schedules to logged hours across a Clear From / Clear Until range, or delete the ones not started by the close date. Close and Align combine; Delete replaces the other two.
- **Closing always** archives the project, locks time entry, stamps the Close Project Date as the Completion Date and sets the status you chose.

Logged hours are never purged, started work is never deleted, and logged time itself is never deleted in any mode.

**Where to find it:** the Close Project action on the Klient Project record, in the action overflow menu.

#### 🚨 Upgrade Considerations 🚨

- **Admin action:** only if your org uses a customized Klient Project layout, add the Close Project action in Setup → Object Manager → Klient Project → Page Layouts → Mobile & Lightning Actions.
- **Admin action:** grant the Klient All Apex Classes and VF pages permission set to the users who close projects.

***Learn more:** [Project Closure Quick Start Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMGXKA4) · [Project Closure Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMI9KAO) · [Project Closure Admin Guide](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BMJlKAO)*

*Release 51.12 — October 7, 2026*
