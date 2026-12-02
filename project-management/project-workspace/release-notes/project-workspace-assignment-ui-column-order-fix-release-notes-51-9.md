---
title: "Project Workspace — Assignment UI Column Order Fix — Release Notes — 51.9"
type: "Release Notes"
feature: "Project Workspace"
category: "Project Management"
published: "2026-07-02"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000E043KAC"
keywords: "project assignment columns, PA column order, assignment UI, workspace assignee columns, column reorder, move left, move right, column order persistence"
---

# Project Workspace — Assignment UI Column Order Fix — Release Notes — 51.9

> Fixed: PA column order in the Workspace Assignment UI now persists correctly across sessions — drag-to-reorder and Move Left/Right changes are saved and restored on reload.

*Release Notes · [Project Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0As000000E043KAC)*

---

**Release 51.9 — Fix**

# Project Workspace: Assignment UI Column Order Fix

**Fixed:** The order of Project Assignment (PA) columns in the Workspace Assignment UI is now persisted correctly. Previously, columns reverted to a random order when the workspace was reopened after being rearranged via drag-and-drop or the Move Left/Right actions.

The column order is now saved atomically across all PA records in a single operation. Projects with previously corrupted column order data are automatically repaired on the first column move after upgrading.

*Release 51.9*
