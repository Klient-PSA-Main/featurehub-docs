---
title: "Resource Planner - Time Off & Holiday Warning on Multi-Day Assignments - Release Notes - 51.11"
type: "Release Notes"
feature: "Resource Planner"
category: "Resource Management"
published: "2026-09-08"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000FiwoKAC"
keywords: "resource planner, time off, holiday, scheduling warning, task assignment, multi-day assignment, over scheduling, approved leave, pto, work schedule"
---

# Resource Planner - Time Off & Holiday Warning on Multi-Day Assignments - Release Notes - 51.11

> The Time Off and Holiday scheduling warning now covers multi-day task assignments, warning when any working day in the span is fully blocked by leave or a holiday.

*Release Notes · [Resource Planner](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000FiwoKAC)*

---

Release 51.11 — Update

# Resource Planner: Time Off and Holiday Warning on Multi-Day Assignments

**What changed:** The Time Off and Holiday scheduling warning now covers task assignments that span several days. Previously it appeared only when an assignment started and ended on the same day, so a multi-day assignment could be scheduled straight over a resource's approved leave with no warning at all.

- Scheduling a multi-day assignment now warns if **any** working day in the span is fully taken by a Holiday or approved Time Off.
- Each day is assessed the same way as before — the resource's scheduled hours for that weekday, less holiday and approved time off hours. Weekends and other non-working days are skipped.
- The warning still lets you continue: confirm to schedule anyway, or cancel and pick different dates.

#### 🚨 Upgrade Considerations 🚨

- The warning appears only when **Warn On Over Scheduling** is disabled in Klient User Configuration. When it is enabled — the default for new installs — the planner shows the over-scheduling message about exceeding available hours instead, and this Time Off and Holiday check does not run.
- A resource with no work schedule continues to warn on every assignment, as before.

**Learn more:** [Resource Planner Feature Reference](https://krowsoftware.my.site.com/featurehub/article?id=kA0N30000008xu9KAA)

*Release 51.11 — August 20, 2026*
