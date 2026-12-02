---
title: "Snap Workspace - Chart Y-Axis Over-Scaling Fix - Release Notes - 51.9"
type: "Release Notes"
feature: "Snap Workspace"
category: "Reports & Analytics"
published: "2026-06-25"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AVH3KAO"
keywords: "snap workspace, chart, y-axis, scaling, fix, reports, analytics, 51.9"
---

# Snap Workspace - Chart Y-Axis Over-Scaling Fix - Release Notes - 51.9

> Release notes for Klient PSA v51.9. Fixed: the Snap Workspace chart Y-axis no longer scales to values that are not shown. The axis now scales to fit only the data series currently visible on the chart.

*Release Notes · [Snap Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000AVH3KAO)*

---

51.9 Release — Fix

# Snap Workspace: Chart Y-Axis Over-Scaling Fix

**Fixed:** The Snap Workspace chart Y-axis no longer scales to values that are not shown on the chart. It now scales to fit only the data series that are currently visible.

#### What was happening

The Y-axis could scale to an unexpectedly high value (for example, 700h) while the visible scheduled and logged lines stayed near 0h, making the chart hard to read. Hidden cumulative series — most notably estimated hours derived from Task-type Daily Snap records — were being counted in the axis-scale calculation even when their layer was toggled off.

### The fix

Each series value is now gated behind its corresponding layer toggle. When a layer is inactive it contributes nothing to the maximum used for scaling, so it has no influence on the Y-axis. With the default Scheduled + Logged view, the axis now scales tightly to the visible data, and turning on a layer expands the axis to fit it.

**No new fields, settings, or permissions. No upgrade action required.**

*Release 51.9*
