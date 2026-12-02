---
title: "STAFFY1 - Why does STAFFY1 show a lower utilization than the Resource Planner grid?"
type: "FAQ"
feature: "STAFFY1"
category: "AI Agents"
published: "2026-09-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B2hdKAC"
keywords: "STAFFY1 utilization, Resource Planner mismatch, active projects, In Progress, At Risk, capacity calculation, utilization discrepancy, target utilization"
---

# STAFFY1 - Why does STAFFY1 show a lower utilization than the Resource Planner grid?

> Because STAFFY1 counts scheduled hours on active projects only (In Progress or At Risk), while the Resource Planner grid has no project-status filter at all. This is deliberate scoping, not a calculation error.

*FAQ · [STAFFY1](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000B2hdKAC)*

---

## Question

Why does STAFFY1 show a lower utilization than the Resource Planner grid?

## Answer

Because STAFFY1 counts scheduled hours on active projects only (In Progress or At Risk), while the Resource Planner grid has no project-status filter at all. This is deliberate scoping, not a calculation error.

Because STAFFY1 counts scheduled hours on **active projects only**, and the Resource Planner grid has no project-status filter at all. Active means a project status of In Progress or At Risk. Hours booked on Pipeline, On Hold, Complete or Canceled projects appear in the grid but not in STAFFY1's figure. This is deliberate scoping, not a calculation error.

The underlying math is identical: scheduled task hours plus approved time off plus holidays, divided by the resource's work-schedule capacity. For example, a consultant with 30 hours booked on an In Progress project and 10 hours still booked on a project that finished last month shows 75 percent in STAFFY1 and 100 percent in the grid.

- **At Risk projects do count**, because at-risk work is still active delivery that consumes real capacity.
- **Archived projects** and projects excluded from the planner are always ignored, whatever their status.
- **Target utilization** is off by default: STAFFY1 uses raw work-schedule capacity unless you ask it to apply target utilization, the same toggle the planner offers.

To see which projects drive a number, ask STAFFY1 what that person is working on and it lists the projects and tasks behind the figure. If the difference is unexpected, a project status usually needs updating.
