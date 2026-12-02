---
title: "Resource Planner - Fixed Duration Scheduling Fixes - Release Notes - 51.12"
type: "Release Notes"
feature: "Resource Planner"
category: "Resource Management"
published: "2026-10-09"
featurehub_url: "https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BOdJKAW"
keywords: "fixed duration, resource planner, drag and drop hours, joined blocks, planner spinner hangs, combine hour blocks, task assignment schedule, schedule end date after task due date, fixed effort, Klient PSA"
---

# Resource Planner - Fixed Duration Scheduling Fixes - Release Notes - 51.12

> Fixed Duration tasks in the Resource Planner now drag, drop and schedule without hanging or putting hours in the wrong week.

*Release Notes · [Resource Planner](../README.md) · [Open on the Feature Hub](https://krowsoftware.my.site.com/featurehub/article?id=kA0N3000000BOdJKAW)*

---

Release 51.12 — Fix

# Resource Planner: Fixed Duration Scheduling Fixes

Fixed Duration tasks in the Resource Planner now drag, drop and schedule without hanging or putting hours in the wrong week.

- **Dragging a joined block outside the task dates:** before, the spinner hung with no message; now, a message shows and the block snaps back.
- **Dropping a block onto another:** before, nothing happened or hours landed in the wrong week; now, the blocks combine.
- **Creating a schedule on the task's last day:** before, an error showed before the form opened; now, it opens.
- **Schedule dates outside the task:** before, raw technical text appeared; now, a plain message names the allowed date.
- **Reassigning a schedule:** before, it reported success even when refused; now, it gives the real reason.

*Release 51.12*
