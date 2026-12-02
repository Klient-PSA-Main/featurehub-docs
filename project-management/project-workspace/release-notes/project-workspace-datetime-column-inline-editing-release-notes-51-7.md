---
title: "Project Workspace — Datetime Column Inline Editing — Release Notes — 51.7"
type: "Release Notes"
feature: "Project Workspace"
category: "Project Management"
published: "2026-06-08"
featurehub_url: "https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N3000000ABJxKAO"
keywords: "edit datetime column in gantt, inline datetime picker workspace, set date and time in grid, edit custom datetime field, double click datetime cell, 24 hour time input limitation, change time on custom column, edit date without side panel"
---

# Project Workspace — Datetime Column Inline Editing — Release Notes — 51.7

> Release notes for Klient PSA v51.7. The Gantt grid now supports inline editing for custom datetime columns. Double-click a datetime cell to open a datetime picker directly in the grid. Integrated with undo/redo. 24h time input only.

*Release Notes · [Project Workspace](../README.md) · [Open on the Feature Hub](https://krowsoftware--partial.sandbox.my.site.com/featurehub/article?id=kA0N3000000ABJxKAO)*

---

# Project Workspace — Datetime Column Inline Editing — Release Notes 51.7

This article documents the addition of inline editing support for datetime columns in the Project Workspace Gantt grid in Klient PSA version 51.7.

## What's New

**Workspace: Custom datetime columns can now be edited directly in the Gantt grid**

The Gantt grid now supports inline editing for datetime column types. Double-clicking a datetime cell opens a datetime picker directly in the grid, allowing users to set both the date and time without opening the Side Task Panel.

The edit is integrated with the undo/redo stack and can be undone and redone like any other inline grid edit.

**Notes:**

- Time input uses **24-hour format** only — this is a known limitation of the embedded calendar component.
- The **time displayed in the grid** follows the user's locale (12h or 24h).
- Datetime inline editing applies to **custom datetime columns only**. Task Start Date and Task Due Date are date-only fields and are not affected. Task Constraint Date displays in date format and its time value cannot be edited.
