---
title: "Project Workspace — TAS Transfer on Assignee Swap Fix — Release Notes — 51.9"
type: "Release Notes"
feature: "Project Workspace"
category: "Project Management"
published: "2026-07-02"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000E065KAC"
keywords: "task assignment schedule, TAS, assignee swap, contributor swap, choose assignees, workspace assignment, undo redo, owner swap"
---

# Project Workspace — TAS Transfer on Assignee Swap Fix — Release Notes — 51.9

> Fixed: Task Assignment Schedules (TAS) now transfer correctly when swapping the task owner in the Choose Assignees modal. Contributor swaps show a warning before deleting TAS. Undo/Redo works for owner swaps.

*Release Notes · [Project Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000E065KAC)*

---

**Release 51.9 — Fix**

# Project Workspace: TAS Transfer on Assignee Swap Fix

**Fixed:** Task Assignment Schedules (TAS) are now correctly transferred when swapping the task owner in the Choose Assignees modal. Previously, swapping the owner while also changing contributors caused TAS records to be lost silently.

Swap behavior in 51.9:

- **Owner swap** — TAS always transfers to the new owner (1-for-1), even when contributors are also changing. Undo/Redo is supported.
- **Contributor swap** — TAS are deleted (contributors can change in many-to-many ratios, making transfer ambiguous). A warning dialog now appears before confirming a contributor swap that will result in TAS loss.

Additional improvements to the Choose Assignees modal: swap button order corrected to secondary (left) / primary (right), and the Save button is only enabled when a new owner or contributor has been selected.

*Release 51.9*
